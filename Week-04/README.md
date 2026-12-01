# Week 4 — Network Service Enumeration & Misconfiguration

This was the most hands-on week so far: six practical labs, each targeting a different network service. In every case the service was left **misconfigured** (anonymous access, no password, or a weak/default password), which is exactly how real attackers get in.

## 🎯 The Common Workflow

Every lab followed the same pentesting rhythm:
1. **Scan** the target with Nmap to find the open port and service version.
2. **Connect** with a service-specific client.
3. **Enumerate** — list what the service exposes.
4. **Read the data** that was left unprotected.

> Key habit: always run a **full port scan** (`nmap -sV -p-`), because some services run on non-standard high ports (like 5901 or 6379) that the default top-1000 scan misses.

## 📖 The Six Services I Learned

### 1. FTP (port 21)
- **File Transfer Protocol** — an old, unencrypted protocol for transferring files.
- Often left open to **anonymous** login (no password), letting anyone list and download shared files.
- Client commands: `ls`, `pwd`, `get` (download), `mget`, `put`, `help`.

### 2. Redis (port 6379)
- An in-memory **key-value** data store.
- Without authentication, anyone on the network can read everything.
- Client (`redis-cli`): `ping` → `PONG`, `info`, `keys *`, `dbsize`, `get <key>`.

### 3. SSH (port 22)
- **Secure Shell** — the encrypted, modern replacement for Telnet.
- Logged in as a normal user, then performed **privilege escalation** to root using the `su` (switch user) command with a weak password.
- Found **hidden files** (names starting with `.`) using `ls -a`.

### 4. MySQL (port 3306)
- A relational database queried with **SQL**.
- A passwordless `root` account (a serious misconfiguration) exposed all data.
- SQL learned: `SHOW DATABASES;`, `USE <db>;`, `SHOW TABLES;`, `SELECT * FROM <table>;`, `DESCRIBE <table>;`, `WHERE` filters. Every statement ends with `;`.

### 5. VNC (port 5901)
- **Virtual Network Computing** — graphical remote desktop access (RFB protocol).
- Connected with a VNC client (Remmina) to a **passwordless** desktop.
- Gathered system info on the remote machine (`whoami`, `uname -r`, `ps aux | grep vnc`) and did light **log forensics** to find a past connection's IP.

### 6. NFS (port 2049)
- **Network File Sharing** — shares directories over the network.
- A misconfigured export let me **mount** a sensitive remote directory locally and read its files.
- Tools: `showmount -e <ip>` (list exports), `mount -t nfs <ip>:/path /mnt/point` (attach it). Note: `mkdir` only creates the mount point; `mount` does the actual attaching.

## 💡 Key Takeaways
- The biggest vulnerability this week wasn't a fancy exploit — it was **misconfiguration**: default/empty passwords and anonymous access.
- Services on **non-standard ports** hide from quick scans; `-p-` finds them.
- Run commands on the **right machine** — I learned this when a kernel version differed between my attacking box and the target.
- Defensive lesson: always require authentication, use strong passwords, and never expose sensitive directories (like `/root`) or admin accounts to the network.

## ✅ Status
Week 4 completed — all 6 exercises done. Four weeks of the program finished. 🎉
