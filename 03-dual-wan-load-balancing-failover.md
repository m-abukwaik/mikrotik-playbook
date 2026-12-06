# 03 · Dual WAN on MikroTik: Load Balancing + Automatic Failover

Use two internet lines at the same time, and keep internet working if one line goes down.

## How it works
- **Load balancing (PCC):** new connections are split between ISP-A and ISP-B.
- **Failover:** if one line goes down, its traffic moves to the other line automatically.
- **Return traffic:** replies always leave through the same line they came in on.

## Example used in this guide
| Item | ISP-A | ISP-B |
|---|---|---|
| Port | `ether1` → `ISP-A` | `ether2` → `ISP-B` |
| Router IP | `203.0.113.10/24` | `198.51.100.10/24` |
| ISP gateway | `203.0.113.1` | `198.51.100.1` |

LAN ports are grouped in an interface list called `LAN`.
Replace all values with your own.

Tested on: RouterOS v7 (CCR series). RouterOS v7 is required for the `/routing table` step.

---

## ⚠️ Before you start
- Take a backup first (see [01 · Backup and Restore](01-backup-and-restore.md)).
- Do this from the **LAN side**, not remotely. You may lose access during the change.
- Remove or disable any old default route before step 6:
```
/ip route print
```
- Commands are **case sensitive**, so use lowercase.

---

## Steps

### 1. Name the WAN ports
```
/interface ethernet set [find default-name=ether1] name=ISP-A
/interface ethernet set [find default-name=ether2] name=ISP-B
```

### 2. Add the WAN IP addresses
```
/ip address add address=203.0.113.10/24 interface=ISP-A comment="ISP-A"
/ip address add address=198.51.100.10/24 interface=ISP-B comment="ISP-B"
```

### 3. Group the LAN ports
Add every LAN port or bridge to the `LAN` list:
```
/interface list add name=LAN
/interface list member add list=LAN interface=LAN-NEW
```
Repeat the second line for each LAN interface.

### 4. List the local networks (so local traffic is never sent to the internet)
```
/ip firewall address-list add list=LOCAL-NETS address=10.0.0.0/8
/ip firewall address-list add list=LOCAL-NETS address=172.16.0.0/12
/ip firewall address-list add list=LOCAL-NETS address=192.168.0.0/16
```

### 5. Create the routing tables
```
/routing table add name=to-ISP-A fib
/routing table add name=to-ISP-B fib
```

### 6. Mark connections and routes (mangle)
Paste as one block:
```
/ip firewall mangle
add chain=prerouting dst-address-list=LOCAL-NETS action=accept comment="Local traffic: no balancing"
add chain=prerouting in-interface=ISP-A connection-mark=no-mark action=mark-connection new-connection-mark=ISP-A-conn passthrough=yes comment="Inbound on ISP-A"
add chain=prerouting in-interface=ISP-B connection-mark=no-mark action=mark-connection new-connection-mark=ISP-B-conn passthrough=yes comment="Inbound on ISP-B"
add chain=prerouting in-interface-list=LAN dst-address-type=!local connection-mark=no-mark per-connection-classifier=both-addresses:2/0 action=mark-connection new-connection-mark=ISP-A-conn passthrough=yes comment="PCC to ISP-A"
add chain=prerouting in-interface-list=LAN dst-address-type=!local connection-mark=no-mark per-connection-classifier=both-addresses:2/1 action=mark-connection new-connection-mark=ISP-B-conn passthrough=yes comment="PCC to ISP-B"
add chain=prerouting in-interface-list=LAN connection-mark=ISP-A-conn action=mark-routing new-routing-mark=to-ISP-A passthrough=no
add chain=prerouting in-interface-list=LAN connection-mark=ISP-B-conn action=mark-routing new-routing-mark=to-ISP-B passthrough=no
add chain=output connection-mark=ISP-A-conn action=mark-routing new-routing-mark=to-ISP-A passthrough=no
add chain=output connection-mark=ISP-B-conn action=mark-routing new-routing-mark=to-ISP-B passthrough=no
```

> `both-addresses` keeps each user on one line per destination. This avoids logouts on banking and login sites.

### 7. Add routes with failover
Each table has a main line (distance 1) and a backup line (distance 2):
```
/ip route
add dst-address=0.0.0.0/0 gateway=203.0.113.1 routing-table=to-ISP-A distance=1 check-gateway=ping comment="ISP-A table: main"
add dst-address=0.0.0.0/0 gateway=198.51.100.1 routing-table=to-ISP-A distance=2 check-gateway=ping comment="ISP-A table: backup"
add dst-address=0.0.0.0/0 gateway=198.51.100.1 routing-table=to-ISP-B distance=1 check-gateway=ping comment="ISP-B table: main"
add dst-address=0.0.0.0/0 gateway=203.0.113.1 routing-table=to-ISP-B distance=2 check-gateway=ping comment="ISP-B table: backup"
add dst-address=0.0.0.0/0 gateway=203.0.113.1 distance=1 check-gateway=ping comment="Main table: ISP-A"
add dst-address=0.0.0.0/0 gateway=198.51.100.1 distance=2 check-gateway=ping comment="Main table: ISP-B backup"
```

### 8. NAT on both lines
```
/ip firewall nat add chain=srcnat out-interface=ISP-A action=masquerade comment="NAT ISP-A"
/ip firewall nat add chain=srcnat out-interface=ISP-B action=masquerade comment="NAT ISP-B"
```

---

## Test

### Load balancing
1. Open several websites from different PCs.
2. On the router, check that both lines carry traffic:
```
/interface monitor-traffic ISP-A,ISP-B
```

### Failover
1. Unplug the ISP-A cable.
2. Within about 10–20 seconds, internet keeps working through ISP-B.
3. Check the routes: ISP-A routes show as inactive.
```
/ip route print
```
4. Plug ISP-A back in. Balancing returns automatically.

---

## Limitations
- `check-gateway=ping` only detects when the **ISP gateway** stops answering. If the gateway is up but the internet behind it is down, failover won't trigger. For that case, use recursive routes that check a public IP (an advanced topic).
- When a line fails, open connections on it drop and reconnect through the other line. Downloads or calls may restart once.

---

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| Local servers unreachable | Local traffic being balanced | Make sure the `LOCAL-NETS` accept rule is **first** in mangle |
| Only one line used | LAN interface not in the `LAN` list | Step 3 |
| No internet after change | Old default route still active | Disable it; check `/ip route print` |
| Port forward not working | Reply leaving the wrong line | Check the "Inbound on ISP-A/B" mangle rules |

---

## ✅ Result
- Both internet lines used at the same time
- Automatic failover when either line goes down
- Local traffic is never affected

## Author
**Mohammed ABUKWAIK**: IT Infrastructure & Operations Manager
[LinkedIn](https://www.linkedin.com/in/m-abukwaik)
