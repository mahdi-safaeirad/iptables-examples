---
marp: true
theme: default
paginate: true
---

<!-- _class: lead -->

# Linux Firewalls for SRE / DevOps

## iptables, nftables & ufw

*"It works locally but times out from the other server" — a firewall story, every time.*

---

# Why firewalls matter to you

- A huge share of "service unreachable" tickets are **filtering**, not the app:
  security group, host firewall, or both
- You will operate firewalls at several layers at once:
  cloud **security groups** → host firewall (**iptables/nftables**) → Kubernetes **NetworkPolicy**
- Default-deny is your friend *and* your 3am incident: one missing rule = silent timeout
- Docker, Kubernetes and VPNs **rewrite your firewall behind your back** — you need to be able to read what's actually loaded
- **Goal:** read any ruleset, write safe rules, and tell "firewall problem" from "app problem" in one curl

---

# The Linux firewall stack: one kernel, many front-ends

<style scoped>section { font-size: 25px; }</style>

```
   ufw        firewalld     iptables      nft          ← userspace tools
    │             │            │           │
    └── writes ───┴── rules ───┴───────────┘
                       │
                  nftables / x_tables                  ← kernel rule engine
                       │
                   netfilter hooks                     ← where packets are grabbed
```

- **netfilter**: kernel hook points every packet passes through
- **iptables**: the classic CLI (since 2001) — on modern distros it's a **shim over nftables**:

```bash
$ iptables -V
iptables v1.8.10 (nf_tables)     ← same rules, new engine underneath
```

- **nftables** (`nft`): the modern replacement · **ufw / firewalld**: friendly wrappers

---

# Where rules grab packets: the five hooks

```
                            routing
inbound ──► PREROUTING ──► decision ──► FORWARD ──► POSTROUTING ──► outbound
              (DNAT)          │        (routers,        (SNAT,
                              ▼         docker)        MASQUERADE)
                            INPUT
                              │
                        local process
                              │
                            OUTPUT ──────────────► POSTROUTING ──► outbound
```

- Traffic **to this machine** → `INPUT` — where 90% of your rules live
- Traffic **through this machine** (router, docker bridge, k8s node) → `FORWARD`
- NAT happens at the edges: `PREROUTING` (change destination) / `POSTROUTING` (change source)

---

# Tables × chains: how iptables organizes rules

| Table | Purpose | Typical chains |
|---|---|---|
| **filter** | allow/deny (the default table) | INPUT, FORWARD, OUTPUT |
| **nat** | rewrite addresses/ports | PREROUTING, POSTROUTING, OUTPUT |
| mangle | alter packet metadata (TOS, marks) | all five |
| raw | skip conntrack | PREROUTING, OUTPUT |

- Each chain has a **policy** — the fate of packets no rule matched:

```bash
iptables -P INPUT DROP        # default-deny: the secure baseline
iptables -P FORWARD DROP
iptables -P OUTPUT ACCEPT     # most hosts trust their own outbound
```

- Rules are checked **top to bottom — first match wins**. Order is everything.

---

# Stateful filtering: conntrack

<style scoped>section { font-size: 25px; }</style>

The kernel tracks every connection (`NEW`, `ESTABLISHED`, `RELATED`, `INVALID`), so you can write **one rule** instead of mirroring every port both ways:

```bash
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
```

*"If we initiated it or already accepted it, let the replies in."*
Every real ruleset starts with this line — without it, default-deny kills the return traffic of your own outbound connections.

**The SRE angle** — conntrack is a table with a size limit:

```
kernel: nf_conntrack: table full, dropping packet     ← a classic real outage
```

High-traffic LBs/NAT boxes hit this. Check `sysctl net.netfilter.nf_conntrack_max` and current count in `/proc/sys/net/netfilter/nf_conntrack_count`.

---

# DROP vs REJECT — learn to read the symptom

| Target | The packet | What the client sees | curl exit |
|---|---|---|---|
| **DROP** | silently discarded | **hangs, then timeout** | 28 |
| **REJECT** | ICMP/TCP-RST sent back | **instant "connection refused"** | 7 |

Measured live (rules on ports 9999/3306, nothing listening):

```
DROP:    curl -m 3 http://host:9999/   → exit 28   after 3.010s
REJECT:  curl      http://host:3306/   → exit 7    after 0.005s
```

**Debugging translation:** *timeout* = DROP somewhere on the path (or blackhole); *refused* = REJECT **or** simply nothing listening. Same signal you read in the HTTP class — now you know which device made it.

---

<!-- _class: lead -->

# Part 2 — iptables in practice

---

# Anatomy of a rule

```
iptables -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW -j ACCEPT
         │  │     │      │          │                          │
         │  │     │      │          │                          └ jump target:
         │  │     │      │          │                            ACCEPT/DROP/REJECT/LOG
         │  │     │      │          └ extra match module + its options
         │  │     │      └ destination port
         │  │     └ protocol
         │  └ chain to add to
         └ Append (or -I Insert, -D Delete, -R Replace)
```

Reading what's loaded — your daily commands:

```bash
iptables -L -n -v --line-numbers   # rules + packet/byte COUNTERS (-n: no DNS!)
iptables -S                        # rules as the commands that created them
iptables -t nat -L -n -v           # don't forget the other tables
```

---

# Example 1: a minimal secure server

```bash
iptables -P INPUT DROP                                            # default-deny
iptables -A INPUT -i lo -j ACCEPT                                 # loopback always
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A INPUT -p tcp --dport 22 -j ACCEPT                     # SSH
iptables -A INPUT -p tcp --dport 80 -j ACCEPT                     # HTTP
iptables -A INPUT -p tcp --dport 443 -j ACCEPT                    # HTTPS
iptables -A INPUT -p icmp --icmp-type echo-request -j ACCEPT      # allow ping
```

- This 7-line pattern (deny + loopback + conntrack + service ports) covers most single hosts
- Shorthand for port lists: `-m multiport --dports 80,443`
- **Order of operations matters when applying remotely:** set the ACCEPT rules **before** switching the policy to DROP — or the SSH session you're typing in dies mid-ruleset

---

# Example 2: order matters — managing rules by position

```bash
$ iptables -I INPUT 2 -s 203.0.113.66 -j DROP     # -I = Insert at position 2
$ iptables -L INPUT -n --line-numbers
num  target  prot  source            destination
1    ACCEPT  0     0.0.0.0/0         0.0.0.0/0
2    DROP    0     203.0.113.66      0.0.0.0/0     ← blocks BEFORE later accepts
3    ACCEPT  0     0.0.0.0/0         0.0.0.0/0     ctstate RELATED,ESTABLISHED
...
$ iptables -D INPUT 2                             # delete by number
$ iptables -D INPUT -s 203.0.113.66 -j DROP       # ...or by re-typing the rule
```

- First match wins: an `-A`ppended DROP **after** a broad ACCEPT does nothing —
  the #1 rookie mistake when "blocking an IP" doesn't work
- `-F` flushes a chain — **with policy DROP that locks you out** (see Example 5)

---

# Example 3: restrict a service to a subnet (+ log the rest)

Goal: PostgreSQL reachable **only** from the app subnet, and *see* who else knocks:

```bash
iptables -A INPUT -p tcp --dport 5432 -s 10.0.0.0/24 -j ACCEPT
iptables -A INPUT -p tcp --dport 5432 -j LOG --log-prefix "PG-DROP: " --log-level 4
iptables -A INPUT -p tcp --dport 5432 -j DROP
```

```
# dmesg / journalctl -k
PG-DROP: IN=eth0 SRC=192.0.2.55 DST=10.0.0.10 PROTO=TCP DPT=5432 ...
```

- The **LOG-then-DROP sandwich** is the standard "who is hitting this port?" tool
- LOG doesn't stop the packet — evaluation continues to the next rule
- Rate-limit noisy logs: add `-m limit --limit 5/min` to the LOG rule

---

# What is NAT? — rewriting addresses in flight

<style scoped>section { font-size: 25px; }</style>

- The problem: IPv4 has ~4.3 billion addresses — not enough. So your laptop, container, and pod get **private IPs** (RFC 1918: `10/8`, `172.16/12`, `192.168/16`) that **the internet cannot route**
- **NAT** (Network Address Translation): a middlebox **rewrites the IP/port fields** of packets passing through, and remembers each mapping in a **translation table** — on Linux that table *is* conntrack

```
laptop 192.168.1.23 ──► home router (NAT) ──► internet sees only 203.0.113.9
```

- You are behind several NATs right now: home router → maybe carrier NAT (CGNAT) → and your containers NAT again on the way out of the host
- NAT is **not** a security feature — it just *behaves* like one (unsolicited inbound has no table entry to match)
- Two directions, two flavors: **SNAT** rewrites the *source* (outbound), **DNAT** rewrites the *destination* (inbound) →

---

# SNAT — many private clients, one public IP

<style scoped>section { font-size: 25px; }</style>

```
outbound:  src 192.168.1.23:51434 → dst 93.184.216.34:443
rewritten: src 203.0.113.9:61001  → dst 93.184.216.34:443     ← source changed
reply:     dst 203.0.113.9:61001  → table lookup → back to 192.168.1.23:51434
```

- The **source port** is rewritten too (PAT / masquerading) — that's how *thousands* of clients share one public IP: each gets a unique `(IP, port)` slot in the table
- Replies only find their way home via the state table → NAT is inherently **stateful**, and unsolicited inbound simply has nowhere to go
- Where you'll meet it: every home/office router, **AWS NAT Gateway** (private subnets reaching the internet), iptables `MASQUERADE`, pod/container egress
- Ops consequences you *will* debug:
  - the remote side logs **one IP for your whole office/VPC** → shared rate limits, bans
  - **port exhaustion** on busy NAT boxes (only ~64k ports per IP per destination)
  - NAT **idle timeouts** killing quiet DB/websocket connections → keepalives

---

# DNAT — one public address, service actually elsewhere

<style scoped>section { font-size: 25px; }</style>

```
inbound:   src 198.51.100.7:52000 → dst 203.0.113.9:80        (the public VIP)
rewritten: src 198.51.100.7:52000 → dst 10.0.0.5:8080         ← destination changed
reply out: src rewritten back to 203.0.113.9:80  (same table, reverse direction)
```

- aka **port forwarding**: traffic arrives at one address:port, is delivered to another
- Note what's preserved: the **client's source IP survives DNAT** — the backend can see who really called (unlike what SNAT does to servers)
- Where you'll meet it:
  - router port-forwards; `docker -p 8080:80` (Docker's `DOCKER` chain is DNAT rules)
  - **L4 load balancers in NAT mode**: VIP → chosen backend (the LB class!)
  - Kubernetes `Service` NodePorts (kube-proxy programs exactly these rules)
- Common combo — **DNAT in + SNAT out ("full NAT")**: the middlebox also rewrites the source so return traffic is forced back through it — that's when backends stop seeing real client IPs and you're back to PROXY protocol / `X-Forwarded-For`

---

# Example 4: NAT — the other half of iptables

```bash
# 1. Masquerade: let a private subnet reach the internet through this box (SNAT)
iptables -t nat -A POSTROUTING -o eth0 -s 10.0.0.0/24 -j MASQUERADE

# 2. Port-forward: expose an internal server on this box's port 80 (DNAT)
iptables -t nat -A PREROUTING -p tcp --dport 80 -j DNAT --to-destination 10.0.0.5:8080

# 3. Local redirect: run the app as non-root on 8080, serve on 80
iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 8080
```

- Forwarded traffic also needs `FORWARD` rules + `sysctl net.ipv4.ip_forward=1`
- **This is exactly what Docker does** for `-p 8080:80` — look at its work:

```bash
iptables -t nat -L DOCKER -n -v       # your containers' port mappings live here
```

---

# Example 5: slow down SSH brute force + don't lock yourself out

```bash
# Track NEW ssh connections per source; drop a source with >3 in 60s
iptables -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW \
  -m recent --set --name ssh
iptables -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW \
  -m recent --update --seconds 60 --hitcount 4 --name ssh -j DROP
```

**Editing firewalls over SSH is sawing the branch you sit on.** Safety nets:

```bash
iptables-apply /etc/iptables/rules.v4   # auto-rollback unless you confirm in 10s
# ...or the manual version before risky changes:
echo 'iptables -P INPUT ACCEPT; iptables -F' | at now + 5 minutes   # then cancel if fine
```

Cloud escape hatch: serial console / instance connect ignores your iptables.

---

# Persistence & debugging

**Rules vanish on reboot** unless you save them:

```bash
iptables-save  > /etc/iptables/rules.v4      # dump current rules as text
iptables-restore < /etc/iptables/rules.v4    # atomic reload
apt install iptables-persistent              # auto load/save on boot (Debian/Ubuntu)
```

**"Is the firewall eating my packets?"** — the counters answer:

```bash
watch -n1 'iptables -L INPUT -n -v'   # send test traffic, watch pkts/bytes climb
```

- A DROP rule whose counter increases while you curl = your culprit
- Counter stuck at 0 = packets never reach this rule (earlier match? wrong chain? different host?)
- Zero them to start clean: `iptables -Z`

---

<!-- _class: lead -->

# Part 3 — nftables

---

# Why nftables replaced iptables

<style scoped>section { font-size: 24px; }</style>

| Pain in iptables | Fixed in nftables |
|---|---|
| 4 separate tools (iptables, ip6tables, arptables, ebtables) | one `nft`, one `inet` family covers v4+v6 |
| big rulesets = long linear lists | **sets & maps**: `{ 22, 80, 443 }` in one rule |
| rule-by-rule updates (racy) | **atomic** ruleset replace with `nft -f` |
| fixed built-in chains/tables | you declare only what you need |

- Since ~2021 (Debian 10+/Ubuntu 20.10+/RHEL 8+), the `iptables` command **already writes nftables rules** — the `(nf_tables)` in `iptables -V`
- Both rule "languages" coexist; the kernel engine is nftables either way
- Translate old habits: `iptables-translate -A INPUT -p tcp --dport 22 -j ACCEPT`

---

# The same secure server, in nft

```bash
nft add table inet filter
nft add chain inet filter input '{ type filter hook input priority 0; policy drop; }'
nft add rule  inet filter input iif lo accept
nft add rule  inet filter input ct state established,related accept
nft add rule  inet filter input tcp dport { 22, 80, 443 } accept    # a set!
nft add rule  inet filter input icmp type echo-request accept
```

```bash
$ nft list ruleset                # THE command: shows everything, all families
table inet filter {
    chain input {
        type filter hook input priority filter; policy drop;
        iif "lo" accept
        ct state established,related accept
        tcp dport { 22, 80, 443 } accept
        icmp type echo-request accept
    }
}
```

---

# nftables as config: atomic & versionable

`/etc/nftables.conf` — the whole firewall as one declarative file:

```
#!/usr/sbin/nft -f
flush ruleset

table inet filter {
    chain input {
        type filter hook input priority 0; policy drop;
        iif lo accept
        ct state established,related accept
        tcp dport { 22, 80, 443 } accept
    }
}
```

```bash
nft -c -f /etc/nftables.conf     # -c = syntax check without loading (like nginx -t!)
nft -f /etc/nftables.conf        # atomic: old ruleset swaps out in one step
systemctl enable nftables        # load at boot
```

Check-then-apply + a file in git = firewall change management, solved.

---

<!-- _class: lead -->

# Part 4 — ufw

---

# ufw: the 90% use-case in five commands

**U**ncomplicated **F**ire**w**all — Ubuntu's wrapper that writes iptables/nftables for you:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow ssh                 # by service name (/etc/services) …
sudo ufw allow 443/tcp             # …or port/proto
sudo ufw enable                    # warns you about SSH before applying
```

```bash
$ sudo ufw status verbose
Status: active
Default: deny (incoming), allow (outgoing)
To         Action      From
--         ------      ----
22/tcp     ALLOW IN    Anywhere
443/tcp    ALLOW IN    Anywhere
```

Same building blocks underneath — defaults = policies, `allow` = ACCEPT rules.

---

# ufw: the rules you'll actually write

```bash
# Restrict a service to a subnet (the Example-3 pattern, one line)
sudo ufw allow from 10.0.0.0/24 to any port 5432 proto tcp

# Rate-limit SSH (the Example-5 pattern, one word)
sudo ufw limit ssh                 # 6+ connections in 30s → temporary block

# App profiles shipped by packages
sudo ufw app list                  # e.g. "Nginx Full"
sudo ufw allow 'Nginx Full'

# Manage & remove
sudo ufw status numbered
sudo ufw delete 2
sudo ufw disable                   # panic button: back to no firewall
```

Everything ufw does is inspectable: `iptables -L ufw-user-input -n -v`

---

# The Docker ⚔ firewall gotcha

You block a port with ufw… and the container is **still reachable from the internet**:

```bash
sudo ufw deny 8080          # looks safe…
docker run -p 8080:80 nginx # …but this is reachable anyway!
```

- Docker inserts its own **DNAT rules in `PREROUTING`** and uses the **FORWARD** chain — published ports **bypass `INPUT`**, which is where ufw's rules live
- Fixes:
  - publish on loopback only: `-p 127.0.0.1:8080:80` (then reverse-proxy it)
  - or set `"iptables": false` / use `DOCKER-USER` chain for your restrictions
- Lesson for every abstraction: **wrappers only control the chains they own.**
  When in doubt: `iptables-save | less` — the loaded truth, all tools combined

---

# Which tool, when?

<style scoped>section { font-size: 22px; }</style>

| | **iptables** | **nftables** | **ufw** | **firewalld** | **cloud SG** |
|---|---|---|---|---|---|
| Is | classic CLI (now a shim) | modern engine + CLI | Ubuntu wrapper | RHEL/SUSE wrapper | filter outside the VM |
| Best for | old docs, muscle memory, reading Docker/k8s rules | new rulesets, atomic configs | single hosts, fast | RHEL shops, zones | first line, always on |
| Granularity | full | full + sets/maps | ports/sources | zones/services | ports/sources/SG-refs |

- **Reality:** you'll *read* iptables (Docker and kube-proxy still speak it), *write* nftables or ufw, and *debug* through cloud security groups first
- They stack: cloud SG **and** host firewall must **both** allow the traffic

---

# Debug playbook: "it times out from server B"

<style scoped>section { font-size: 24px; }</style>

1. **Symptom first** (HTTP class): *refused* = REJECT or nothing listening; *timeout* = DROP or SG
2. **Is anything listening?** `ss -tlnp | grep :5432` on the target
3. **Cloud layer:** security group / NACL allows the source? (most common culprit)
4. **Host layer, loaded truth:** `sudo iptables-save | less` or `sudo nft list ruleset`
   — don't trust what ufw/ansible *should* have written
5. **Prove it with counters:** `watch -n1 'iptables -L INPUT -n -v'` while `curl` from B
   — a climbing DROP counter is your smoking gun
6. **Test around the firewall:** `curl` from the target host itself (`127.0.0.1` skips most of it)
7. Still lost? conntrack full? `dmesg | grep -i conntrack`

---

# Lab exercises

<style scoped>section { font-size: 24px; }</style>

1. In a VM (or `ip netns` sandbox — **not** your SSH box), build Example 1's ruleset. Verify with `curl` that 80 works and 8080 times out.
2. Reproduce the DROP vs REJECT measurement: one port each, then compare `curl -m 3` exit codes and timing. Which would you rather debug?
3. Add the LOG-then-DROP sandwich on port 5432, knock on it with `nc -zv`, and find your log line with `journalctl -k | grep PG-DROP`.
4. Break it on purpose: append (`-A`) a DROP for your IP *after* the conntrack ACCEPT, and explain why you can still connect.
5. Rewrite Example 1 as an `/etc/nftables.conf` file; validate with `nft -c -f`, load, and confirm with `nft list ruleset`.
6. On a machine with Docker: `ufw deny 8080`, then `docker run -p 8080:80 nginx`. Is it reachable from outside? Find Docker's rules with `iptables -t nat -L -n` and fix it with `-p 127.0.0.1:8080:80`.

---

# Recap / cheat sheet

<style scoped>section { font-size: 24px; }</style>

- **netfilter** is the kernel engine; iptables/nftables/ufw are front-ends — `iptables -V` shows you're on the `nf_tables` shim
- Five hooks; your rules mostly live in **INPUT** (this host) and **FORWARD** (routed/containers)
- Every ruleset: **default-deny + loopback + conntrack ESTABLISHED,RELATED + service ports**
- First match wins → order matters → `-I` vs `-A`, `--line-numbers`
- **DROP = timeout (curl 28), REJECT = instant refusal (curl 7)** — read the symptom
- LOG-then-DROP to see who's knocking; **counters** (`-L -n -v`) to prove a rule fires
- Persist or perish: `iptables-save`/`iptables-persistent`, or nft's config file + `nft -c -f` (atomic, git-able)
- ufw for quick single hosts — but **Docker bypasses it**; `iptables-save` never lies
- Cloud security groups stack **in front of** all of this — check them first

*Builds on: HTTP (curl symptoms), load balancing (conntrack, NAT). Next: DNS.*

----

# iptables-examples
Some usual iptables rules


## Usuall rules

```
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
# ssh port
sudo iptables -A INPUT -p tcp --dport ssh -j ACCEPT
# When a machine is DNS server
sudo iptables -A INPUT -p tcp --dport 53 -j ACCEPT
sudo iptables -A INPUT -p udp --dport 53 -j ACCEPT

# Add loopback rules
sudo iptables -I INPUT 1 -i lo -j ACCEPT
```

## Block Invalid packets

* Block invalid packet in filter table
```
sudo iptables -A INPUT -m conntrack --ctstate INVALID -j DROP
```
* Block invalid packets in Mangle table before Input table to increase performance
```
sudo iptables -t mangle -A PREROUTING -m conntrack --ctstate INVALID -j DROP
sudo iptables -t mangle -A PREROUTING -p tcp -m tcp ! --tcp-flags FIN,SYN,RST,ACK SYN -m conntrack --ctstate NEW -j DROP
# Test : Should block these scans
# Window scan (Send ack packets)
sudo nmap -sW <serverIP>
# Xmas scan
sudo nmap -sX <serverIP>
```

## Delete rule
* Delete by line number
```
iptables -t mangle -L -nv --line-numbers
iptables -t mangle -D PREROUTING <linenumber>
```
## Drop policy
To drop packets as default policy, You have two ways:
1. Add DROP rule at the end of the table
```
sudo iptables -A INPUT -j DROP
```
2. Set default DROP policy
```
sudo iptables -P INPUT DROP
```

## Block ICMP
ICMP types:
* type-3: Desitination unreachable(Used to say large packets should be fragmented)
* type-11: Time excceeded messages
* type-12: Bad IP header
* type-0 and type-8: Infamous ping packets (echo and it reply)
* type-5: Redirect messages, which a hacker may use to redirect to someplace
```
-A INPUT -m conntrack -p icmp --icmp-type 3 --ctstate NEW,ESTABLISHED,RELATED -j ACCEPT
-A INPUT -m conntrack -p icmp --icmp-type 11 --ctstate NEW,ESTABLISHED,RELATED -j ACCEPT
-A INPUT -m conntrack -p icmp --icmp-type 12 --ctstate NEW,ESTABLISHED,RELATED -j ACCEPT
```

## IPV6
In iptables you need to set IPV6 rules separately with **ip6tables** command.
You must set this rule even if you don't use ipv6 facing Internet, they are ways to tunnel ipv6 over ipv4.
```
sudo ip6tables -A INPUT -i lo -j ACCEPT
sudo ip6tables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
sudo ip6tables -A INPUT -p tcp --dport ssh -j ACCEPT
sudo ip6tables -A INPUT -p tcp --dport 53 -j ACCEPT
sudo ip6tables -A INPUT -p udp --dport 53 -j ACCEPT
sudo ip6tables -A INPUT -i lo -j ACCEPT
```
ICMPv6 messages have more usage than ipv4 version because ipv6 use icmp for ARP, DHCP, tunneling and etc.
```
##
# Destination unreachable
sudo ip6tables -A INPUT -p icmpv6 --icmpv6-type 1 -j ACCEPT
# Packet too big
sudo ip6tables -A INPUT -p icmpv6 --icmpv6-type 2 -j ACCEPT
# Time exceeded
sudo ip6tables -A INPUT -p icmpv6 --icmpv6-type 3 -j ACCEPT
# Packet header issue
sudo ip6tables -A INPUT -p icmpv6 --icmpv6-type 4 -j ACCEPT
# echo request and reply for tunneling
sudo ip6tables -A INPUT -p icmpv6 --icmpv6-type 128 -j ACCEPT
sudo ip6tables -A INPUT -p icmpv6 --icmpv6-type 129 -j ACCEPT

# Multicast messages
sudo ip6tables -A INPUT -p icmpv6 --icmpv6-type 130 -j ACCEPT
sudo ip6tables -A INPUT -p icmpv6 --icmpv6-type 131 -j ACCEPT
sudo ip6tables -A INPUT -p icmpv6 --icmpv6-type 132 -j ACCEPT
sudo ip6tables -A INPUT -p icmpv6 --icmpv6-type 143 -j ACCEPT

sudo ip6tables -A INPUT -p icmpv6 --icmpv6-type 151 -j ACCEPT
sudo ip6tables -A INPUT -p icmpv6 --icmpv6-type 152 -j ACCEPT
sudo ip6tables -A INPUT -p icmpv6 --icmpv6-type 153 -j ACCEPT

# Neighbor and Reouter discovery messages
sudo ip6tables -A INPUT -p icmpv6 --icmpv6-type 134 -j ACCEPT
sudo ip6tables -A INPUT -p icmpv6 --icmpv6-type 135 -j ACCEPT
sudo ip6tables -A INPUT -p icmpv6 --icmpv6-type 136 -j ACCEPT
sudo ip6tables -A INPUT -p icmpv6 --icmpv6-type 141 -j ACCEPT
sudo ip6tables -A INPUT -p icmpv6 --icmpv6-type 142 -j ACCEPT

# Authentication with routers
sudo ip6tables -A INPUT -p icmpv6 --icmpv6-type 148 -j ACCEPT
sudo ip6tables -A INPUT -p icmpv6 --icmpv6-type 149 -j ACCEPT

```

Drop policy or Default rule
```
sudo ip6tables -A INPUT -j DROP
```

## Logging
Logging to syslog
```
sudo iptables -I INPUT 5 -m limit --limit 5/min -j LOG --log-prefix "iptables denied: " --log-level 7
```

## Allow All
Sometimes for TShooting you need to allow all traffic
```
echo "Stopping firewall and allowing everyone..."
# Delete rules
iptables -F
# Delete user-defined chains
iptables -X
iptables -t nat -F
iptables -t nat -X
iptables -t mangle -F
iptables -t mangle -X
iptables -P INPUT ACCEPT
iptables -P FORWARD ACCEPT
iptables -P OUTPUT ACCEPT
```
Run it as a bash script

## User-Defined chains
```
# Create Chain and its rules
sudo iptables -N MYCHAIN
sudo iptables -A MYCHAIN -s <ip> -j ACCEPT
# Return tracking jump back the callee chain
sudo iptables -A MYCHAIN -j RETURN

# Add chain to iptables main chains
sudo iptables -A INPUT -j MYCHAIN
```

## Useful Commands

* Show All tables rules:
```
for t in filter nat mangle raw security; do
   echo "table $t:"
   sudo iptables -t $t -L -nv
done
```
* Show number of pkts and bytes a (Filter rule) rule passed/dropped:
```
sudo iptables -L -nv
```
To reset counters:
```
sudo iptables -Z
```



# Examples
## Example 1: Some filter rules compatible with the DOCKER-USER chain
```
-A OUTPUT -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
-A OUTPUT -o lo -j ACCEPT
-A OUTPUT -p icmp -m conntrack --ctstate NEW -m limit --limit 1/sec --limit-burst 1 -m icmp --icmp-type 8 -j ACCEPT
-A OUTPUT -d <ip> -j ACCEPT
-A OUTPUT -d <ip1>,<ip2> -j ACCEPT
-A OUTPUT -p udp -m multiport --dport 53,123 -j ACCEPT
-A OUTPUT -p tcp -m multiport -d <mail_server_ip> --dport 25,26,465,587,993 -j ACCEPT -m comment --comment "output main server"
-A OUTPUT -j DROP
-A INPUT -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
-A INPUT -i lo -j ACCEPT
-A INPUT -m conntrack --ctstate INVALID -j DROP
-A INPUT -p icmp -m conntrack --ctstate NEW -m limit --limit 3/sec --limit-burst 1 -m icmp --icmp-type 8 -j ACCEPT
-A INPUT -s <ip/cidr> -j ACCEPT
-A INPUT -s <ip1>,<ip2> -j ACCEPT
-A INPUT -p udp -m multiport --sport 53,123 -j ACCEPT
-A INPUT -j DROP
-A DOCKER-USER -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
-A DOCKER-USER -s 10.0.0.0/8,172.16.0.0/12,192.168.0.0/16 -j ACCEPT
# It is needed because some packets related to docker containers go to DOCKER-USER chain while some others go through INPUT chains. So you should add same rule for DOCKER-USER and INPUT chains
-A DOCKER-USER -s <ip1>,<ip2> -j ACCEPT
-A DOCKER-USER -j DROP
-A DOCKER-USER -j RETURN

```

# Notes
* If you don't set `-t` in iptables commands, *filter* tables is used as default.
* You can use *UFW* instead of pure iptables. It defined some usuall protection rules in advance. For example in `/etc/ufw/before.rules` you can find some predefined icmp filters.
```
# ok icmp codes for INPUT
-A ufw-before-input -p icmp --icmp-type destination-unreachable -j ACCEPT
-A ufw-before-input -p icmp --icmp-type time-exceeded -j ACCEPT
-A ufw-before-input -p icmp --icmp-type parameter-problem -j ACCEPT
-A ufw-before-input -p icmp --icmp-type echo-request -j ACCEPT

# ok icmp code for FORWARD
-A ufw-before-forward -p icmp --icmp-type destination-unreachable -j ACCEPT
-A ufw-before-forward -p icmp --icmp-type time-exceeded -j ACCEPT
-A ufw-before-forward -p icmp --icmp-type parameter-problem -j ACCEPT
-A ufw-before-forward -p icmp --icmp-type echo-request -j ACCEPT
```
Thus, it seems a good idea to use ufw and add custom iptables rules to **.rules* in `/etc/ufw` directory.

# Referece:
* My main reference is [Masting Linux Security and Hardening](https://www.packtpub.com/product/mastering-linux-security-and-hardening-second-edition/) book by Donald A.Tevault.
* [Ubuntu basic tutorial](https://help.ubuntu.com/community/IptablesHowTo)
* [A Deep Dive into Iptablse and Netfilter Architecture](https://www.digitalocean.com/community/tutorials/a-deep-dive-into-iptables-and-netfilter-architecture)
* [Iptables targets and jumps](https://www.frozentux.net/iptables-tutorial/chunkyhtml/c3965.html)
* [NAT iptables tutorial](https://www.karlrupp.net/en/computer/nat_tutorial)
