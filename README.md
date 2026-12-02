# 🛡️ PVE backup to PBS through API Token

## 📦 Objective

Automatically back up the root `/` of the Proxmox VE host to a Proxmox Backup Server using a **dedicated user with an API token**, in a secure way, with **Telegram notification**.

---

## ✅ Features

- 🔐 Authentication through API Token (`backup@pbs!pveclient`)
- 💾 Backup of `/` in `pxar` format
- 📦 Stored under the custom ID `backup`
- 📩 Sending of the complete log on Telegram
- 🧹 Display of the retention strategy applied

---

## ⚙️ Configuration

### 🔐 Authentication
- PBS: `192.168.10.101`
- Datastore: `marechal-pve`
- User: `backup@pbs`
- Token ID: `pveclient`
- Rights: `DatastoreBackup` on `/datastore/marechal-pve`

### 📂 Location of the script
`/home/scripts/backup_pve2pbs.sh`

---

## 🕒 Recommended cron jobs

### 🔁 Backup on **Mondays and Thursdays** at **01:50**
50 1 * * 1,4 bash /home/scripts/backup_pve2pbs.sh
---

## 📩 Example of Telegram notification
[Thu Apr 24 05:45:37 PM CEST 2025]
🔄 Starting backup of / to backup@pbs!pveclient@192.168.10.101:marechal-pve as root.pxar (ID: backup)

processed 22.9 GiB in 1m, uploaded 19.9 MiB
root.pxar: reused 32.0 GiB (99.7%)
Duration: 81.3s

[Thu Apr 24 05:46:58 PM CEST 2025]
✅ Backup completed successfully.
📌 Retention policy: keep-last=2,keep-weekly=2,keep-monthly=1,keep-yearly=12

---

## 🧠 Tips

- The backups are visible in PBS under: `host/backup`
- The API token is more secure than root@pam and does not require a PAM password
- The identifier `backup` avoids the "owner mismatch" error with root@pam

---

## 🛠️ Dependencies

- `proxmox-backup-client` installed on PVE
- Working PBS
- API token configured in PBS
- Working Telegram script
