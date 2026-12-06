# 04 · Fair Bandwidth Sharing on MikroTik (Queue Tree + PCQ)

Share the total internet speed fairly: between network lines, and between users inside each line. No single user or line can take all the bandwidth.

## How it works
- **Queue tree** caps the total speed and splits it between lines.
- **PCQ** gives every active user inside a line an equal share, automatically.
- If a line is idle, the others can borrow its unused bandwidth.

## Example used in this guide
| Item | Value |
|---|---|
| Internet speed (ISP) | 100 Mbps down / 20 Mbps up |
| Queue limit (≈90%) | 90M down / 18M up |
| Lines | `LINE-A`, `LINE-B` |
| Guaranteed per line | 45M down / 9M up (equal split) |

Add more lines the same way. Replace values with your own.

Tested on: RouterOS v7 (CCR series).

---

## ⚠️ Before you start
- Take a backup first (see [01 · Backup and Restore](01-backup-and-restore.md)).
- Set the limit to about **90% of the real ISP speed**, so the router controls the queue, not the ISP.
- Commands are **case sensitive**, so use lowercase.

---

## Steps

### 1. Disable FastTrack (required)
FastTrack skips queues, so they won't work while it's on.
```
/ip firewall filter disable [find action=fasttrack-connection]
```
> This uses more CPU. CCR routers handle it well; on small routers, check CPU load after.

### 2. List the local networks (so traffic between lines isn't limited)
Skip if `LOCAL-NETS` already exists.
```
/ip firewall address-list add list=LOCAL-NETS address=10.0.0.0/8
/ip firewall address-list add list=LOCAL-NETS address=172.16.0.0/12
/ip firewall address-list add list=LOCAL-NETS address=192.168.0.0/16
```

### 3. Mark the traffic of each line
```
/ip firewall mangle
add chain=forward out-interface=LINE-A src-address-list=!LOCAL-NETS action=mark-packet new-packet-mark=A-down passthrough=no comment="LINE-A download"
add chain=forward in-interface=LINE-A dst-address-list=!LOCAL-NETS action=mark-packet new-packet-mark=A-up passthrough=no comment="LINE-A upload"
add chain=forward out-interface=LINE-B src-address-list=!LOCAL-NETS action=mark-packet new-packet-mark=B-down passthrough=no comment="LINE-B download"
add chain=forward in-interface=LINE-B dst-address-list=!LOCAL-NETS action=mark-packet new-packet-mark=B-up passthrough=no comment="LINE-B upload"
```

### 4. Create the PCQ types (equal share per user)
```
/queue type add name=pcq-down kind=pcq pcq-classifier=dst-address pcq-rate=0
/queue type add name=pcq-up kind=pcq pcq-classifier=src-address pcq-rate=0
```
> `pcq-rate=0` means no fixed per-user limit. Active users split the line equally.

### 5. Create the queue tree
```
/queue tree
add name=TOTAL-DOWN parent=global max-limit=90M comment="Total download"
add name=TOTAL-UP parent=global max-limit=18M comment="Total upload"
add name=A-DOWN parent=TOTAL-DOWN packet-mark=A-down queue=pcq-down limit-at=45M max-limit=90M
add name=A-UP parent=TOTAL-UP packet-mark=A-up queue=pcq-up limit-at=9M max-limit=18M
add name=B-DOWN parent=TOTAL-DOWN packet-mark=B-down queue=pcq-down limit-at=45M max-limit=90M
add name=B-UP parent=TOTAL-UP packet-mark=B-up queue=pcq-up limit-at=9M max-limit=18M
```
- `limit-at`: speed guaranteed to the line when everyone is busy
- `max-limit`: the most a line can use when the others are idle

---

## Test
1. Run a speed test from one PC on LINE-A only. It should reach close to the full 90M.
2. Run speed tests on LINE-A and LINE-B at the same time. Each should get about 45M.
3. Run two PCs on the same line. They should split that line equally.
4. Watch it live:
```
/queue tree print stats
```

---

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| Queues show 0 traffic | FastTrack still enabled | Step 1 |
| One user still takes everything | Wrong PCQ classifier | Download = `dst-address`, upload = `src-address` |
| Speed never reaches the limit | Limit set above the real ISP speed | Set it to ~90% of the ISP speed |
| Transfers between lines are slow | Local traffic marked | Check the `LOCAL-NETS` conditions in step 3 |

---

## ✅ Result
- Total bandwidth shared fairly between lines
- Every user inside a line gets an equal share
- Idle bandwidth isn't wasted, since busy lines borrow it

## Author
**Mohammed ABUKWAIK**: IT Infrastructure & Operations Manager
[LinkedIn](https://www.linkedin.com/in/m-abukwaik)
