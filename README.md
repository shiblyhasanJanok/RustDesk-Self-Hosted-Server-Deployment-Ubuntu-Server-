# RustDesk Self-Hosted Server Deployment (Ubuntu Server)

## Environment

| Item                      | Value                       |
| ------------------------- | ---------------------------- |
| Operating System           | Ubuntu Server                |
| Purpose                    | Local VM Test Environment    |
| Architecture                | AMD64 (x86_64)               |
| RustDesk Server Version     | 1.1.16                       |

---

## Step 1: Update Ubuntu

```bash
sudo apt update && sudo apt upgrade -y
```

**Purpose**
- Update package repositories.
- Install the latest security updates.

---

## Step 2: Install Required Packages

```bash
sudo apt install wget unzip -y
```

- **wget** — Download files from GitHub.
- **unzip** — Extract the downloaded package.

---

## Step 3: Create the RustDesk Directory

```bash
sudo mkdir -p /opt/rustdesk
sudo chown -R $USER:$USER /opt/rustdesk
cd /opt/rustdesk
```

---

## Step 4: Download RustDesk Server

```bash
sudo wget https://github.com/rustdesk/rustdesk-server/releases/latest/download/rustdesk-server-linux-amd64.zip
```

Verify:

```bash
ls -lh
```

Expected:

```text
rustdesk-server-linux-amd64.zip
```

---

## Step 5: Extract the Package

```bash
sudo unzip rustdesk-server-linux-amd64.zip
cd amd64
```

Verify:

```bash
ls -lh
```

Expected:

```text
hbbs
hbbr
rustdesk-utils
```

---

## Step 6: Generate a Key Pair (Optional)

```bash
./rustdesk-utils genkeypair
```

> This only displays a key pair. It does **not** save it, and it is **not** the key used by `hbbs`. The real key is generated automatically when `hbbs` starts (see Step 9).

---

## Step 7: Save the Keys (Optional)

```bash
nano rustdesk-key.txt
```

Save with:
- `CTRL + O`
- `Enter`
- `CTRL + X`

---

## Step 8: Fix Permissions

```bash
sudo chown -R $USER:$USER /opt/rustdesk
```

---

## Step 9: Start HBBS

```bash
./hbbs -r YOUR_SERVER_HOSTNAME:21117
```

First run automatically creates:

```text
db_v2.sqlite3
id_ed25519
id_ed25519.pub
```

Expected logs:

```text
Listening on tcp/udp :21116
Listening on tcp :21115
Listening on websocket :21118
Start
```

---

## Step 10: Start HBBR

Open a new terminal:

```bash
cd /opt/rustdesk/amd64
./hbbr
```

Expected logs:

```text
Listening on tcp :21117
Listening on websocket :21119
Start
```

---

## Step 11: Verify Files

```bash
ls -lh
```

Expected:

```text
hbbs
hbbr
rustdesk-utils
db_v2.sqlite3
id_ed25519
id_ed25519.pub
```

---

## Step 12: Display the Public Key

```bash
cat id_ed25519.pub
```

Use this public key in every RustDesk client.

---

## Step 13: Configure RustDesk Client

**Settings → Network → ID/Relay Server**

| Field          | Value                          |
| -------------- | ------------------------------- |
| ID Server      | Your Server Hostname / IP       |
| Relay Server   | Your Server Hostname / IP       |
| API Server     | Leave Blank                     |
| Key            | Contents of `id_ed25519.pub`    |

Click **OK**.

---

## Step 14: Verify Connection

Status should display:

```text
Ready
```

---

## Step 15: Run as Systemd Services (Production)

Running `hbbs`/`hbbr` directly in a terminal stops as soon as the terminal closes or `Ctrl+C` is pressed. For a persistent, auto-restarting setup, create systemd services.

**Create `/etc/systemd/system/hbbs.service`:**

```ini
[Unit]
Description=RustDesk ID Server
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=/opt/rustdesk/amd64
ExecStart=/opt/rustdesk/amd64/hbbs -r YOUR_SERVER_HOSTNAME:21117
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

**Create `/etc/systemd/system/hbbr.service`:**

```ini
[Unit]
Description=RustDesk Relay Server
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=/opt/rustdesk/amd64
ExecStart=/opt/rustdesk/amd64/hbbr
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

**Enable and start both services:**

```bash
sudo systemctl daemon-reload
sudo systemctl enable hbbs hbbr
sudo systemctl start hbbs hbbr
sudo systemctl status hbbs hbbr
```

Both should show `active (running)`.

---

## Step 16: Open Required Ports

**On the server (UFW):**

```bash
sudo ufw allow 21115:21119/tcp
sudo ufw allow 21116/udp
sudo ufw enable
sudo ufw status
```

**On the Cloud Provider / VPS Firewall / Security Group** (DigitalOcean, Vultr, AWS, OVH, etc.), open the same ports inbound — UFW rules alone are not enough if the provider has its own network-level firewall in front of the server:

| Port  | Protocol   |
| ----- | ---------- |
| 21115 | TCP        |
| 21116 | TCP + UDP  |
| 21117 | TCP        |
| 21118 | TCP        |
| 21119 | TCP        |

**Verify ports are reachable from outside:**

```bash
nc -zv YOUR_SERVER_IP 21116
```

Or test via [yougetsignal.com/tools/open-ports](https://www.yougetsignal.com/tools/open-ports/).

---

## Generated Files

| File                              | Purpose               |
| ---------------------------------- | ---------------------- |
| rustdesk-server-linux-amd64.zip    | Downloaded package     |
| hbbs                                | ID/Rendezvous Server   |
| hbbr                                | Relay Server            |
| rustdesk-utils                      | Utility Tool             |
| db_v2.sqlite3                       | Client database          |
| id_ed25519                          | Private Key               |
| id_ed25519.pub                      | Public Key                |
| rustdesk-key.txt                    | Optional backup           |

---

## Important Notes

- `rustdesk-utils genkeypair` only displays a key pair for reference — it is **not** saved and **not** used by the running server.
- `hbbs` automatically generates the real `id_ed25519` / `id_ed25519.pub` pair on its first startup. **This is the key/pair that clients must use.**
- Never share `id_ed25519` (Private Key).
- Only distribute `id_ed25519.pub` (Public Key) to clients.
- In production, always configure `hbbs` and `hbbr` as `systemd` services (see Step 15) so they survive reboots and terminal disconnects.
- Confirm both cloud firewall and `ufw` allow the required ports (Step 16) — most "can't connect" issues trace back to a blocked port at the provider level.
