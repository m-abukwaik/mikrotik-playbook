# 01 · MikroTik Backup and Restore

Protect your RouterOS configuration with manual backups, readable exports, and an automatic daily backup.

## Why
A router without a backup is one mistake away from hours of rebuilding. This guide gives you three layers of protection.

| Method | File | Best for |
|---|---|---|
| Binary backup | `.backup` | Full restore on the **same** router (or same model) |
| Export | `.rsc` | Readable text, review changes, restore on **another** router |
| Scheduled backup | both | Automatic daily safety net |

Tested on: RouterOS v7 (CCR series). Works on v6 with the notes below.

---

## ⚠️ Before you start
- Log in with an **admin** account (WinBox → New Terminal).
- Choose a strong backup password and keep it in your password manager.
- Commands are **case sensitive**, so type them in lowercase as shown.

---

## Part 1: Manual binary backup
```
/system backup save name=manual-backup password=YourStrongPassword
```
The file `manual-backup.backup` appears in **Files**. Drag it to your PC.

## Part 2: Export the configuration
```
/export file=config-export
```
The file `config-export.rsc` appears in **Files**. Drag it to your PC.

> RouterOS v7 hides passwords in exports by default.
> RouterOS v6: use `/export hide-sensitive file=config-export`

## Part 3: Automatic daily backup

### 3.1 Create the backup script
```
/system script add name=auto-backup policy=ftp,read,write,policy,test,sensitive source={
/system backup save name=auto-backup password=YourStrongPassword
/export file=auto-export
}
```

### 3.2 Schedule it every day at 02:00
```
/system scheduler add name=daily-backup interval=1d start-time=02:00:00 on-event=auto-backup policy=ftp,read,write,policy,test,sensitive
```

### 3.3 Test it now
```
/system script run auto-backup
/file print
```
You should see `auto-backup.backup` and `auto-export.rsc`.

> The files are overwritten every day. Download a copy to your PC weekly.

---

## Restore

### Option A: Binary backup (same router)
1. Drag the `.backup` file into **Files**.
2. Run:
```
/system backup load name=manual-backup.backup password=YourStrongPassword
```
3. Confirm with `y`. The router reboots with the restored configuration.

### Option B: Export file (new or reset router)
1. Reset the router **without default configuration**.
2. Drag the `.rsc` file into **Files**.
3. Run:
```
/import file-name=config-export.rsc
```
4. Re-enter passwords (users, Wi-Fi, VPN), since exports don't include them.

---

## ✅ Result
- A manual backup and a readable export on your PC
- An automatic daily backup on the router
- A tested restore path for both cases

## Author
**Mohammed ABUKWAIK**: IT Infrastructure & Operations Manager
[LinkedIn](https://www.linkedin.com/in/m-abukwaik)
