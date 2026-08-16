# Linux NAT Middlebox Setup

This tutorial walks through routing traffic for a specific set of destination IPs from one Linux server through a second Linux server acting as a NAT middlebox — without touching the first server's default route.

## Network Topology

```
Server 1 (Source)
-----------------
ens3: 2.144.27.99
ens7: 172.24.2.49

        |
        | 172.24.2.0/24
        |
        v

Server 2 (NAT Middlebox)
------------------------
ens3: 2.144.26.29
ens7: 172.24.2.121

        |
        | Internet
        v

Destination IPs
---------------
216.239.38.120
104.26.12.238
104.26.13.238
172.67.69.95
```

**Goal:** Only traffic from Server 1 destined for the four IPs above should route through Server 2 and get NATed to Server 2's public IP. All other traffic on Server 1 keeps using its normal default route.

---

## 1. Server 1 — Add Routes

Add static host routes so only these four destinations go via Server 2 (`172.24.2.121`) over the private link (`ens7`):

```bash
sudo ip route add 216.239.38.120/32 via 172.24.2.121 dev ens7
sudo ip route add 104.26.12.238/32 via 172.24.2.121 dev ens7
sudo ip route add 104.26.13.238/32 via 172.24.2.121 dev ens7
sudo ip route add 172.67.69.95/32 via 172.24.2.121 dev ens7
```

**Verify:**

```bash
ip route get 216.239.38.120
ip route get 104.26.12.238
ip route get 104.26.13.238
ip route get 172.67.69.95
```

Expected output should contain:

```
via 172.24.2.121 dev ens7
```

---

## 2. Server 2 — Enable IP Forwarding

Enable IPv4 forwarding so Server 2 will route packets between interfaces:

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

**Verify:**

```bash
cat /proc/sys/net/ipv4/ip_forward
```

Expected:

```
1
```

### Make it persistent across reboots

```bash
sudo nano /etc/sysctl.d/99-nat-router.conf
```

Add this line:

```
net.ipv4.ip_forward=1
```

Apply:

```bash
sudo sysctl --system
```

---

## 3. Server 2 — Allow Forwarding

Allow traffic from Server 1 (`ens7`) out to the Internet (`ens3`), restricted to the four destination IPs:

```bash
sudo iptables -A FORWARD -i ens7 -o ens3 -d 216.239.38.120 -j ACCEPT
sudo iptables -A FORWARD -i ens7 -o ens3 -d 104.26.12.238 -j ACCEPT
sudo iptables -A FORWARD -i ens7 -o ens3 -d 104.26.13.238 -j ACCEPT
sudo iptables -A FORWARD -i ens7 -o ens3 -d 172.67.69.95 -j ACCEPT
```

Allow established/related return traffic back to Server 1:

```bash
sudo iptables -A FORWARD -i ens3 -o ens7 \
    -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
```

---

## 4. Server 2 — Configure NAT

Traffic leaving via `ens3` toward the four destinations needs its source address translated. You have two options — **use only one**.

### Option A: MASQUERADE

Good for dynamic public IPs:

```bash
sudo iptables -t nat -A POSTROUTING -o ens3 \
    -d 216.239.38.120 -j MASQUERADE

sudo iptables -t nat -A POSTROUTING -o ens3 \
    -d 104.26.12.238 -j MASQUERADE

sudo iptables -t nat -A POSTROUTING -o ens3 \
    -d 104.26.13.238 -j MASQUERADE

sudo iptables -t nat -A POSTROUTING -o ens3 \
    -d 172.67.69.95 -j MASQUERADE
```

### Option B: SNAT (recommended here)

Since Server 2 has a static public IP (`2.144.26.29`), SNAT is the better fit — it's more efficient than MASQUERADE because it doesn't need to look up the interface IP on every packet:

```bash
sudo iptables -t nat -A POSTROUTING -o ens3 \
    -d 216.239.38.120 -j SNAT --to-source 2.144.26.29

sudo iptables -t nat -A POSTROUTING -o ens3 \
    -d 104.26.12.238 -j SNAT --to-source 2.144.26.29

sudo iptables -t nat -A POSTROUTING -o ens3 \
    -d 104.26.13.238 -j SNAT --to-source 2.144.26.29

sudo iptables -t nat -A POSTROUTING -o ens3 \
    -d 172.67.69.95 -j SNAT --to-source 2.144.26.29
```

> **Note:** Use either MASQUERADE or SNAT, not both, for the same destination.

---

## 5. Resulting Traffic Flow

When Server 1 connects to `216.239.38.120`, the packet follows this path:

```
Server 1
172.24.2.49
     |
     | ens7
     | destination: 216.239.38.120
     v
Server 2
172.24.2.121
     |
     | NAT
     | source becomes 2.144.26.29
     |
     | ens3
     v
216.239.38.120
```

The destination sees:

```
2.144.26.29 -> 216.239.38.120
```

rather than:

```
172.24.2.49 -> 216.239.38.120
```

The response is automatically translated back by connection tracking and delivered to `172.24.2.49`.

---

## 6. Testing

### Test routing on Server 1

```bash
ip route get 216.239.38.120
```

Expected:

```
216.239.38.120 via 172.24.2.121 dev ens7
```

### Test connectivity

```bash
ping -c 4 216.239.38.120
```

For TCP/HTTPS:

```bash
curl -v https://216.239.38.120/
```

Test the other destinations similarly:

```bash
curl -v https://104.26.12.238/
curl -v https://104.26.13.238/
curl -v https://172.67.69.95/
```

---

## 7. Check iptables Rules

On Server 2, check the FORWARD chain:

```bash
sudo iptables -L FORWARD -n -v
```

Check NAT:

```bash
sudo iptables -t nat -L POSTROUTING -n -v
```

The packet/byte counters should increase as Server 1 generates traffic, for example:

```
pkts bytes target     prot opt in   out  source       destination
   5   300 ACCEPT     all  --  ens7 ens3  0.0.0.0/0  216.239.38.120
```

---

## 8. Monitor Traffic

On Server 2, watch traffic entering from Server 1:

```bash
sudo tcpdump -ni ens7 host 216.239.38.120
```

And simultaneously watch the NATed traffic leaving toward the Internet:

```bash
sudo tcpdump -ni ens3 host 216.239.38.120
```

- On `ens7` you should see the original source: `172.24.2.49 -> 216.239.38.120`
- On `ens3` you should see the NATed source: `2.144.26.29 -> 216.239.38.120`

---

## 9. Persist iptables Rules

`iptables` commands normally don't survive a reboot. On Debian/Ubuntu, install `iptables-persistent`:

```bash
sudo apt install iptables-persistent
```

Then save the current rules:

```bash
sudo netfilter-persistent save
```

Check the saved rules:

```bash
sudo iptables-save
```

---

## Final Configuration Summary

### Server 1

```bash
sudo ip route add 216.239.38.120/32 via 172.24.2.121 dev ens7
sudo ip route add 104.26.12.238/32 via 172.24.2.121 dev ens7
sudo ip route add 104.26.13.238/32 via 172.24.2.121 dev ens7
sudo ip route add 172.67.69.95/32 via 172.24.2.121 dev ens7
```

### Server 2

```bash
sudo sysctl -w net.ipv4.ip_forward=1

sudo iptables -A FORWARD -i ens7 -o ens3 -d 216.239.38.120 -j ACCEPT
sudo iptables -A FORWARD -i ens7 -o ens3 -d 104.26.12.238 -j ACCEPT
sudo iptables -A FORWARD -i ens7 -o ens3 -d 104.26.13.238 -j ACCEPT
sudo iptables -A FORWARD -i ens7 -o ens3 -d 172.67.69.95 -j ACCEPT

sudo iptables -A FORWARD -i ens3 -o ens7 \
    -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

sudo iptables -t nat -A POSTROUTING -o ens3 \
    -d 216.239.38.120 -j SNAT --to-source 2.144.26.29

sudo iptables -t nat -A POSTROUTING -o ens3 \
    -d 104.26.12.238 -j SNAT --to-source 2.144.26.29

sudo iptables -t nat -A POSTROUTING -o ens3 \
    -d 104.26.13.238 -j SNAT --to-source 2.144.26.29

sudo iptables -t nat -A POSTROUTING -o ens3 \
    -d 172.67.69.95 -j SNAT --to-source 2.144.26.29
```

This keeps Server 1's normal default route untouched and sends only those four destination IPs through Server 2.
