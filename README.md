# RustDesk Self-Hosted Server Setup (Ubuntu)

A step-by-step guide to installing and running a self-hosted [RustDesk](https://github.com/rustdesk/rustdesk-server) server (`hbbs` + `hbbr`) on Ubuntu.

## Requirements

- Ubuntu server (amd64)
- A user with `sudo` access
- A public IP address or hostname for the server

## Step 1: Update Ubuntu

```bash
sudo apt update && sudo apt upgrade -y
```

- Updates package repositories.
- Installs the latest security updates.

## Step 2: Install Required Packages

```bash
sudo apt install wget unzip -y
```

- `wget` — downloads files from GitHub.
- `unzip` — extracts the downloaded package.

## Step 3: Create the RustDesk Directory

```bash
sudo mkdir -p /opt/rustdesk
sudo chown -R $USER:$USER /opt/rustdesk
cd /opt/rustdesk
```

## Step 4: Download RustDesk Server

```bash
sudo wget https://github.com/rustdesk/rustdesk-server/releases/latest/download/rustdesk-server-linux-amd64.zip
```

Verify:

```bash
ls -lh
```

Expected:

```
rustdesk-server-linux-amd64.zip
```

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

```
hbbs
hbbr
rustdesk-utils
```

## Step 6: Generate a Key Pair (Optional)

```bash
./rustdesk-utils genkeypair
```

> This only **displays** a key pair. It does not save it, and it is **not** the key used by `hbbs`. The real key is generated automatically when `hbbs` starts (see Step 9).

## Step 7: Save the Keys (Optional)

```bash
nano rustdesk-key.txt
```

Save with:

- `CTRL + O`
- `Enter`
- `CTRL + X`

## Step 8: Fix Permissions

```bash
sudo chown -R $USER:$USER /opt/rustdesk
```

## Step 9: Start HBBS

```bash
./hbbs -r YOUR_SERVER_HOSTNAME:21117
```

The first run automatically creates:

```
db_v2.sqlite3
id_ed25519
id_ed25519.pub
```

Expected logs:

```
Listening on tcp/udp :21116
Listening on tcp :21115
Listening on websocket :21118
Start
```

## Step 10: Start HBBR

Open a new terminal:

```bash
cd /opt/rustdesk/amd64
./hbbr
```

Expected logs:

```
Listening on tcp :21117
Listening on websocket :21119
Start
```

## Ports

Make sure these ports are open in your firewall / router:

| Port  | Protocol | Used by |
|-------|----------|---------|
| 21115 | TCP      | hbbs    |
| 21116 | TCP + UDP | hbbs   |
| 21117 | TCP      | hbbr    |
| 21118 | TCP      | hbbs (websocket) |
| 21119 | TCP      | hbbr (websocket) |

## Client Configuration

In the RustDesk client, set:

- **ID Server:** `YOUR_SERVER_HOSTNAME`
- **Relay Server:** `YOUR_SERVER_HOSTNAME`
- **Key:** the contents of `id_ed25519.pub`

## Security Notice

**Never commit `id_ed25519` (the private key), `rustdesk-key.txt`, or `db_v2.sqlite3` to a public repository.** The included `.gitignore` already excludes them.

## License

MIT
