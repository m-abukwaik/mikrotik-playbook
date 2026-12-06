# 06 · Guaranteed Bandwidth for Priority Devices on MikroTik

Reserve a fixed amount of bandwidth for important devices (servers, exam PCs, VoIP, cameras). That bandwidth is always theirs, no matter how busy the rest of the network is.

## How it works
- Priority devices are listed in `PRIORITY-DEVICES`.
- Their traffic gets a **guaranteed** speed (`limit-at`) and the **highest priority**.
- When they don't need it, everyone else can use the free bandwidth.
- When they do need it, they get it first, instantly.

## Example used in this guide
| Item | Value |
|---|---|
| Internet speed (ISP) | 100 Mbps down / 20 Mbps up |
| Queue limit (≈90%) | 90M down / 18M up |
| Reserved for priority devices | 20M down / 8M up |
| Priority devices | `10.10.50.20` (server), `10.10.50.21` (exam PC) |

Replace the values with your own.

Tested on: RouterOS v7 (CCR series).

---

## ⚠️ Before you start
- Take a backup first (see [01 · Backup and Restore](01-backup-and-restore.md)).
- FastTrack must be **disabled**, or queues won't see the traffic:
```
/ip firewall filter disable [find action=fasttrack-connection]
```
- Give priority devices a **fixed IP** (static or a DHCP reservation).
- Commands are **case sensitive**, so use lowercase.

---

## Steps

### 1. List the priority devices
```
/ip firewall address-list add list=PRIORITY-DEVICES address=10.10.50.20 comment="Server"
/ip firewall address-list add list=PRIORITY-DEVICES address=10.10.50.21 comment="Exam PC"
```

### 2. List the local networks
Skip if `LOCAL-NETS` already exists.
```
/ip firewall address-list add list=LOCAL-NETS address=10.0.0.0/8
/ip firewall address-list add list=LOCAL-NETS address=172.16.0.0/12
/ip firewall address-list add list=LOCAL-NETS address=192.168.0.0/16
```

### 3. Mark priority traffic
```
/ip firewall mangle add chain=forward dst-address-list=PRIORITY-DEVICES src-address-list=!LOCAL-NETS action=mark-packet new-packet-mark=prio-down passthrough=no comment="Priority download"
/ip firewall mangle add chain=forward src-address-list=PRIORITY-DEVICES dst-address-list=!LOCAL-NETS action=mark-packet new-packet-mark=prio-up passthrough=no comment="Priority upload"
```
> If you already use packet marks, move these two rules to the **top** of the mangle list.

### 4. Create the queue tree
```
/queue tree
add name=TOTAL-DOWN parent=global max-limit=90M comment="Total download"
add name=TOTAL-UP parent=global max-limit=18M comment="Total upload"
add name=PRIO-DOWN parent=TOTAL-DOWN packet-mark=prio-down limit-at=20M max-limit=90M priority=1 comment="Priority devices download"
add name=PRIO-UP parent=TOTAL-UP packet-mark=prio-up limit-at=8M max-limit=18M priority=1 comment="Priority devices upload"
add name=OTHERS-DOWN parent=TOTAL-DOWN packet-mark=no-mark limit-at=70M max-limit=90M priority=8 comment="Everyone else download"
add name=OTHERS-UP parent=TOTAL-UP packet-mark=no-mark limit-at=10M max-limit=18M priority=8 comment="Everyone else upload"
```
- `limit-at`: the guaranteed speed
- `max-limit`: the most it can borrow when the network is free
- `priority=1`: served first (8 = lowest)

> Already using guide 04 (fair sharing)? Skip the `TOTAL-` and `OTHERS-` lines, and add `PRIO-DOWN` / `PRIO-UP` under your existing `TOTAL-DOWN` / `TOTAL-UP`.

### 5. Exclude them from throttling (optional)
If you use guide 05 (torrent throttling), make sure priority devices are never throttled:
```
/ip firewall address-list add list=TORRENT-EXEMPT address=10.10.50.20 comment="Server"
/ip firewall address-list add list=TORRENT-EXEMPT address=10.10.50.21 comment="Exam PC"
```

---

## Test
1. Load the network: run large downloads from several normal PCs.
2. At the same time, run a speed test on a priority device. It should get **at least** the reserved 20M.
3. Watch it live:
```
/queue tree print stats
```
`PRIO-DOWN` holds its speed while `OTHERS-DOWN` slows down.

---

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| Priority device not faster | FastTrack enabled | See "Before you start" |
| `PRIO-DOWN` shows 0 traffic | Another mark rule runs first | Move the priority marks to the top of mangle |
| Device lost priority after reboot | IP changed | Use a fixed IP / DHCP reservation |
| Others feel slow all the time | Reserved amount too high | Lower `limit-at` on `PRIO-DOWN` |

---

## ✅ Result
- Important devices always get their reserved bandwidth
- They're served first, even when the network is full
- Unused reserved bandwidth isn't wasted

## Author
**Mohammed ABUKWAIK**: IT Infrastructure & Operations Manager
[LinkedIn](https://www.linkedin.com/in/m-abukwaik)
