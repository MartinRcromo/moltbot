---
summary: "Deploy Moltbot on AWS EC2 with Docker, Nginx reverse proxy, and Let's Encrypt HTTPS"
read_when:
  - You want Moltbot running 24/7 on an AWS EC2 instance
  - You want HTTPS access to the Control UI via a custom domain
  - You want a production-grade Docker deployment behind Nginx
---

# Moltbot on AWS EC2 (Docker + Nginx + HTTPS)

Deploy a persistent Moltbot Gateway on an EC2 Ubuntu instance using Docker Compose,
with Nginx as a reverse proxy and Let's Encrypt for HTTPS. Port 18789 stays
internal (loopback only); all external traffic goes through Nginx on 443.

For the generic Docker flow without Nginx/HTTPS, see [Docker](/install/docker).
For Hetzner VPS (SSH-tunnel approach), see [Hetzner](/platforms/hetzner).

---

## 1) Prerequisites Checklist

Before starting, define these variables. Replace every occurrence in the commands
below with your actual values.

```bash
# -- EDIT THESE --
DOMAIN="bot.midominio.com"          # Your domain pointing to the EC2 Elastic IP
EMAIL="you@example.com"             # Email for Let's Encrypt certificate notifications
DEPLOY_PATH="/home/ubuntu/moltbot"  # Path where the repo will be cloned
SSH_ALLOWED_IP="203.0.113.50/32"    # Your public IP (CIDR) for SSH access

# -- GENERATED (do not edit) --
CLAWDBOT_GATEWAY_TOKEN="$(openssl rand -hex 32)"
```

Infrastructure requirements:

- AWS EC2 instance: Ubuntu 22.04 or 24.04 LTS (t3.small minimum, t3.medium recommended)
- Elastic IP attached to the instance
- DNS A record: `DOMAIN` pointing to the Elastic IP
- Security Group inbound rules:
  - TCP 22 from `SSH_ALLOWED_IP` only
  - TCP 80 from 0.0.0.0/0 (HTTP, needed for certbot challenge)
  - TCP 443 from 0.0.0.0/0 (HTTPS)
  - No inbound rule for 18789 (kept internal)

Verify DNS propagation before proceeding:

```bash
dig +short bot.midominio.com
# Should return your Elastic IP
```

---

## 2) Step-by-Step Deployment Plan

Summary of what we will do:

1. Connect to EC2 and install system packages
2. Install Docker Engine + Compose plugin
3. Clone the Moltbot repo and run the Docker build
4. Override Docker Compose ports to bind loopback only
5. Generate gateway token and create `.env`
6. Run onboarding and start the gateway
7. Install and configure Nginx as reverse proxy
8. Install certbot and issue the HTTPS certificate
9. Enable UFW firewall
10. Verify everything works

---

## 3) Connect and Install Base Packages

```bash
ssh ubuntu@bot.midominio.com
```

```bash
sudo apt-get update && sudo apt-get upgrade -y
sudo apt-get install -y git curl ca-certificates gnupg lsb-release ufw
```

Verification:

```bash
git --version && curl --version | head -1
# Should print git and curl versions without errors
```

---

## 4) Install Docker Engine + Compose Plugin

```bash
# Add Docker official GPG key
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# Add Docker repository
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Install Docker Engine + Compose plugin
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Allow ubuntu user to use Docker without sudo
sudo usermod -aG docker ubuntu
```

**Important**: Log out and back in for the group change to take effect:

```bash
exit
ssh ubuntu@bot.midominio.com
```

Verification:

```bash
docker --version
# Example: Docker version 27.x.x

docker compose version
# Example: Docker Compose version v2.x.x

docker run --rm hello-world
# Should print "Hello from Docker!"
```

---

## 5) Clone Repo and Build the Docker Image

```bash
git clone https://github.com/moltbot/moltbot.git /home/ubuntu/moltbot
cd /home/ubuntu/moltbot
```

Create the persistent host directories. The container runs as `node` (uid 1000),
so ownership must match:

```bash
mkdir -p /home/ubuntu/.clawdbot
mkdir -p /home/ubuntu/clawd
sudo chown -R 1000:1000 /home/ubuntu/.clawdbot
sudo chown -R 1000:1000 /home/ubuntu/clawd
```

Verification:

```bash
ls -la /home/ubuntu/moltbot/Dockerfile
# Should show the Dockerfile exists

ls -ld /home/ubuntu/.clawdbot /home/ubuntu/clawd
# Both should show owner 1000:1000
```

---

## 6) Override Docker Compose Ports (Loopback Only)

The default `docker-compose.yml` exposes port 18789 on all interfaces. We override
this so the gateway only listens on `127.0.0.1`. Nginx will proxy external
traffic to it.

Docker Compose automatically merges `docker-compose.override.yml` with the main
file. Create it:

```bash
cat > /home/ubuntu/moltbot/docker-compose.override.yml <<'EOF'
services:
  moltbot-gateway:
    ports:
      - "127.0.0.1:18789:18789"
      - "127.0.0.1:18790:18790"
EOF
```

Verification:

```bash
cd /home/ubuntu/moltbot
docker compose config | grep -A2 "ports:"
# Should show 127.0.0.1:18789:18789 and 127.0.0.1:18790:18790
```

---

## 7) Create the `.env` File

Generate a strong gateway token and write the environment file:

```bash
cd /home/ubuntu/moltbot

CLAWDBOT_GATEWAY_TOKEN="$(openssl rand -hex 32)"

cat > .env <<EOF
CLAWDBOT_CONFIG_DIR=/home/ubuntu/.clawdbot
CLAWDBOT_WORKSPACE_DIR=/home/ubuntu/clawd
CLAWDBOT_GATEWAY_PORT=18789
CLAWDBOT_BRIDGE_PORT=18790
CLAWDBOT_GATEWAY_BIND=lan
CLAWDBOT_GATEWAY_TOKEN=${CLAWDBOT_GATEWAY_TOKEN}
CLAWDBOT_IMAGE=moltbot:local
CLAWDBOT_EXTRA_MOUNTS=
CLAWDBOT_HOME_VOLUME=
CLAWDBOT_DOCKER_APT_PACKAGES=
EOF

echo ""
echo ">>> SAVE THIS TOKEN (you will need it to access the Control UI):"
echo "    ${CLAWDBOT_GATEWAY_TOKEN}"
echo ""
```

Verification:

```bash
cat /home/ubuntu/moltbot/.env
# Should show all variables with your token
```

---

## 8) Build the Image, Onboard, and Start the Gateway

### Option A: Using docker-setup.sh (recommended)

This runs the build, onboarding wizard, and starts the gateway:

```bash
cd /home/ubuntu/moltbot
./docker-setup.sh
```

During onboarding, select:
- Gateway bind: **lan**
- Gateway auth: **token**
- Gateway token: paste the token from your `.env`
- Tailscale exposure: **Off**
- Install Gateway daemon: **No**

### Option B: Manual flow

If `docker-setup.sh` is not available or you prefer manual steps:

```bash
cd /home/ubuntu/moltbot

# Build the Docker image
docker build -t moltbot:local -f Dockerfile .

# Run onboarding (interactive)
docker compose run --rm moltbot-cli onboard --no-install-daemon

# Start the gateway
docker compose up -d moltbot-gateway
```

Verification:

```bash
docker compose ps
# moltbot-gateway should show "Up" status

docker compose logs --tail=20 moltbot-gateway
# Look for: [gateway] listening on ws://0.0.0.0:18789

# Test local access
curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:18789/
# Should return 200 (or 401 if auth is required for the page)

# Health check
docker compose exec moltbot-gateway node dist/index.js health --token "$(grep CLAWDBOT_GATEWAY_TOKEN .env | cut -d= -f2)"
```

---

## 9) Nginx Reverse Proxy Configuration

### Install Nginx

```bash
sudo apt-get install -y nginx
```

### Create the server block

```bash
sudo cat > /etc/nginx/sites-available/moltbot <<'NGINXEOF'
# Moltbot Gateway — Nginx reverse proxy
# Proxies HTTPS traffic to the Docker gateway on 127.0.0.1:18789
# WebSocket upgrade is required for the Control UI and real-time events.

upstream moltbot_gateway {
    server 127.0.0.1:18789;
    keepalive 64;
}

# HTTP → HTTPS redirect
server {
    listen 80;
    listen [::]:80;
    server_name bot.midominio.com;

    # Let's Encrypt challenge (certbot will use this)
    location /.well-known/acme-challenge/ {
        root /var/www/html;
    }

    location / {
        return 301 https://$host$request_uri;
    }
}

# HTTPS server
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name bot.midominio.com;

    # -- TLS (certbot will fill these after certificate issuance) --
    # ssl_certificate     /etc/letsencrypt/live/bot.midominio.com/fullchain.pem;
    # ssl_certificate_key /etc/letsencrypt/live/bot.midominio.com/privkey.pem;
    # include             /etc/letsencrypt/options-ssl-nginx.conf;
    # ssl_dhparam         /etc/letsencrypt/ssl-dhparams.pem;

    # -- Security headers --
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header Strict-Transport-Security "max-age=63072000; includeSubDomains; preload" always;

    # -- Proxy settings --
    location / {
        proxy_pass http://moltbot_gateway;
        proxy_http_version 1.1;

        # WebSocket support (required for Control UI)
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";

        # Forward client info
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Timeouts for long-lived WebSocket connections
        proxy_read_timeout 86400s;
        proxy_send_timeout 86400s;

        # Buffering (disable for streaming responses)
        proxy_buffering off;
        proxy_cache off;

        # Max body size for media uploads
        client_max_body_size 50m;
    }
}
NGINXEOF
```

**Important**: Replace `bot.midominio.com` in the file with your actual domain
if it differs. The server block appears 4 times in the file above.

### Enable the site

```bash
# Enable site, disable default
sudo ln -sf /etc/nginx/sites-available/moltbot /etc/nginx/sites-enabled/moltbot
sudo rm -f /etc/nginx/sites-enabled/default

# Test configuration
sudo nginx -t
# Should print: syntax is ok / test is successful
```

For the initial test (before certbot), temporarily comment out the entire
HTTPS server block and test just HTTP:

```bash
sudo systemctl start nginx
sudo systemctl enable nginx
```

Verification:

```bash
sudo systemctl status nginx
# Should show active (running)

curl -s -o /dev/null -w "%{http_code}" http://bot.midominio.com/
# Should return 301 (redirect to HTTPS) or 200 if HTTPS block is commented
```

---

## 10) Let's Encrypt Certificate (certbot)

```bash
sudo apt-get install -y python3-certbot-nginx
```

Issue the certificate. Certbot will automatically modify the Nginx config to
add the SSL directives:

```bash
sudo certbot --nginx -d bot.midominio.com -m you@example.com --agree-tos --no-eff-email
```

Replace `bot.midominio.com` and `you@example.com` with your actual values.

Verification:

```bash
# Check certificate files exist
sudo ls -la /etc/letsencrypt/live/bot.midominio.com/
# Should show fullchain.pem, privkey.pem, cert.pem, chain.pem

# Test Nginx config after certbot modifications
sudo nginx -t
sudo systemctl reload nginx

# Test HTTPS access
curl -s -o /dev/null -w "%{http_code}" https://bot.midominio.com/
# Should return 200

# Verify auto-renewal timer
sudo systemctl status certbot.timer
# Should show active
```

Test renewal dry-run:

```bash
sudo certbot renew --dry-run
# Should complete without errors
```

---

## 11) Systemd Service for Docker Compose

This ensures `docker compose up -d` runs on boot and provides clean
start/stop/restart via systemctl.

```bash
sudo cat > /etc/systemd/system/moltbot.service <<'SVCEOF'
[Unit]
Description=Moltbot Gateway (Docker Compose)
Documentation=https://docs.molt.bot/install/docker
Requires=docker.service
After=docker.service network-online.target
Wants=network-online.target

[Service]
Type=oneshot
RemainAfterExit=yes
User=ubuntu
Group=docker
WorkingDirectory=/home/ubuntu/moltbot
EnvironmentFile=/home/ubuntu/moltbot/.env

ExecStartPre=/usr/bin/docker compose pull --ignore-pull-failures
ExecStart=/usr/bin/docker compose up -d moltbot-gateway
ExecStop=/usr/bin/docker compose down
ExecReload=/usr/bin/docker compose restart moltbot-gateway

# Restart behavior
TimeoutStartSec=120
TimeoutStopSec=60

[Install]
WantedBy=multi-user.target
SVCEOF
```

Enable and start:

```bash
sudo systemctl daemon-reload
sudo systemctl enable moltbot.service
sudo systemctl start moltbot.service
```

Verification:

```bash
sudo systemctl status moltbot.service
# Should show: active (exited) — this is normal for Type=oneshot with RemainAfterExit

docker compose -f /home/ubuntu/moltbot/docker-compose.yml ps
# moltbot-gateway should be Up
```

---

## 12) UFW Firewall Hardening

```bash
# Reset UFW to defaults
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Allow SSH only from your IP
sudo ufw allow from 203.0.113.50/32 to any port 22 proto tcp comment "SSH from my IP"

# Allow HTTP and HTTPS (Nginx)
sudo ufw allow 'Nginx Full' comment "HTTP + HTTPS for Nginx"

# DO NOT open 18789 — it stays internal (loopback only)

# Enable UFW
sudo ufw --force enable
```

**Important**: Replace `203.0.113.50/32` with your actual `SSH_ALLOWED_IP`.

Verification:

```bash
sudo ufw status verbose
# Should show:
#   22/tcp    ALLOW IN    203.0.113.50/32
#   80,443/tcp (Nginx Full)  ALLOW IN    Anywhere

# Confirm 18789 is NOT reachable externally (run from your laptop, NOT the server):
# curl -s --connect-timeout 5 http://bot.midominio.com:18789/
# Should timeout or refuse connection
```

---

## 13) Application-Level Security (Pairing and Allowlists)

The firewall keeps port 18789 internal, but you should also configure
Moltbot access controls:

### Gateway token

Access to the Control UI requires the gateway token. Never share it publicly.
View your current token:

```bash
grep CLAWDBOT_GATEWAY_TOKEN /home/ubuntu/moltbot/.env
```

### Channel allowlists

If you connect messaging channels (WhatsApp, Telegram, Discord), configure
allowlists so only authorized users can interact with your bot.

Via the CLI container:

```bash
cd /home/ubuntu/moltbot

# Example: set Telegram allowlist
docker compose run --rm moltbot-cli config set channels.telegram.allowFrom "+1234567890,@username"

# Example: set global DM policy to allowlist-only
docker compose run --rm moltbot-cli config set dmPolicy allowlist
```

See the full configuration reference:
- [Configuration](/configuration)
- [WhatsApp](/channels/whatsapp)
- [Telegram](/channels/telegram)
- [Discord](/channels/discord)

### Recommendations

- Set `dmPolicy: "allowlist"` to reject messages from unknown senders
- Configure `allowFrom` per channel with explicit phone numbers or usernames
- Rotate the gateway token periodically: regenerate with `openssl rand -hex 32`,
  update `.env`, and restart the gateway
- Do not expose port 18789 or 18790 in the EC2 Security Group

---

## 14) Full Verification Checklist

Run these commands on the EC2 instance after completing all steps:

```bash
echo "=== 1. Docker ==="
docker compose -f /home/ubuntu/moltbot/docker-compose.yml ps
# Expected: moltbot-gateway   Up

echo ""
echo "=== 2. Gateway Health ==="
cd /home/ubuntu/moltbot
docker compose exec moltbot-gateway node dist/index.js health --token "$(grep CLAWDBOT_GATEWAY_TOKEN .env | cut -d= -f2)"
# Expected: OK / healthy

echo ""
echo "=== 3. Nginx ==="
sudo nginx -t
# Expected: syntax is ok / test is successful
sudo systemctl is-active nginx
# Expected: active

echo ""
echo "=== 4. Systemd Service ==="
sudo systemctl is-enabled moltbot.service
# Expected: enabled

echo ""
echo "=== 5. HTTPS ==="
curl -s -o /dev/null -w "%{http_code}" https://bot.midominio.com/
# Expected: 200

echo ""
echo "=== 6. HTTP Redirect ==="
curl -s -o /dev/null -w "%{http_code}" http://bot.midominio.com/
# Expected: 301

echo ""
echo "=== 7. Firewall ==="
sudo ufw status | grep -c ALLOW
# Expected: 3 (SSH + Nginx Full IPv4 + IPv6)

echo ""
echo "=== 8. Port 18789 NOT public ==="
ss -tlnp | grep 18789
# Expected: shows 127.0.0.1:18789 (NOT 0.0.0.0:18789)

echo ""
echo "=== 9. TLS Certificate ==="
sudo certbot certificates
# Expected: shows your domain with valid expiry date
```

---

## 15) Troubleshooting

### certbot fails ("DNS problem" or "unauthorized")

The domain must resolve to the EC2 Elastic IP before certbot can issue a
certificate. Common causes:

```bash
# Check DNS resolution
dig +short bot.midominio.com
# Must return your Elastic IP

# Check HTTP is reachable (certbot uses port 80)
curl -s http://bot.midominio.com/.well-known/acme-challenge/test
# If this times out: check Security Group allows inbound 80

# Check Nginx is running and serving port 80
sudo systemctl status nginx
sudo ss -tlnp | grep ':80'
```

Fixes:
- Wait for DNS propagation (up to 48h for new records, usually minutes)
- Verify the A record in your DNS provider points to the correct Elastic IP
- Ensure Security Group allows inbound TCP 80 from 0.0.0.0/0
- Ensure UFW allows Nginx Full: `sudo ufw allow 'Nginx Full'`

### Nginx returns 502 Bad Gateway

The gateway container is not responding on 127.0.0.1:18789.

```bash
# Is the container running?
cd /home/ubuntu/moltbot
docker compose ps
# If STATUS is not "Up", check logs:
docker compose logs --tail=50 moltbot-gateway

# Is the port listening?
ss -tlnp | grep 18789
# Should show a LISTEN entry on 127.0.0.1:18789

# Can Nginx reach the backend?
curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:18789/
# Should return 200 or 401

# Check Nginx error log
sudo tail -30 /var/log/nginx/error.log
```

Fixes:
- Container not running: `docker compose up -d moltbot-gateway`
- Port conflict: `sudo lsof -i :18789` to see what is using the port
- Permissions: ensure the `node` user (uid 1000) owns `~/.clawdbot` and `~/clawd`
- Build failure: re-run `docker build -t moltbot:local -f Dockerfile .`

### Container does not start or crashes

```bash
cd /home/ubuntu/moltbot

# Check container status
docker compose ps -a
# Look for STATUS: Exited, Restarting, etc.

# View full logs
docker compose logs --tail=100 moltbot-gateway

# Common issues:
# "EACCES: permission denied" → fix ownership:
sudo chown -R 1000:1000 /home/ubuntu/.clawdbot /home/ubuntu/clawd

# "port already in use" → kill the conflicting process:
sudo lsof -i :18789
# Then: sudo kill <PID>
# Or use --force flag via docker-setup.sh

# "Cannot find module 'dist/index.js'" → image build was incomplete:
docker build -t moltbot:local -f Dockerfile .
docker compose up -d moltbot-gateway

# Validate compose configuration:
docker compose config
# Should print the merged YAML without errors
```

### Where to find logs

```bash
# Gateway container logs (most useful)
docker compose -f /home/ubuntu/moltbot/docker-compose.yml logs -f moltbot-gateway

# Nginx access and error logs
sudo tail -f /var/log/nginx/access.log
sudo tail -f /var/log/nginx/error.log

# Systemd service logs
sudo journalctl -u moltbot.service -f

# Docker daemon logs
sudo journalctl -u docker.service --since "1 hour ago"

# certbot logs
sudo cat /var/log/letsencrypt/letsencrypt.log
```

---

## 16) Maintenance

### Update Moltbot

```bash
cd /home/ubuntu/moltbot
git pull origin main
docker build -t moltbot:local -f Dockerfile .
docker compose up -d moltbot-gateway
```

Verify after update:

```bash
docker compose logs --tail=10 moltbot-gateway
# Look for the new version in the startup log
```

### Rotate gateway token

```bash
cd /home/ubuntu/moltbot
NEW_TOKEN="$(openssl rand -hex 32)"
sed -i "s/^CLAWDBOT_GATEWAY_TOKEN=.*/CLAWDBOT_GATEWAY_TOKEN=${NEW_TOKEN}/" .env
docker compose up -d moltbot-gateway
echo "New token: ${NEW_TOKEN}"
```

### Reboot recovery

After an EC2 reboot, the systemd service will automatically start Docker Compose.
Verify:

```bash
sudo systemctl status moltbot.service
docker compose -f /home/ubuntu/moltbot/docker-compose.yml ps
curl -s -o /dev/null -w "%{http_code}" https://bot.midominio.com/
```

### Add a messaging channel after deployment

```bash
cd /home/ubuntu/moltbot

# WhatsApp (QR scan)
docker compose run --rm moltbot-cli channels login

# Telegram
docker compose run --rm moltbot-cli channels add --channel telegram --token "YOUR_BOT_TOKEN"

# Discord
docker compose run --rm moltbot-cli channels add --channel discord --token "YOUR_BOT_TOKEN"
```

Channel docs: [Channels overview](/channels)

---

## Notes

- The `docker-compose.override.yml` file is automatically merged by Docker Compose.
  Do not delete it or port 18789 will be exposed publicly again.
- The Dockerfile runs the gateway as the `node` user (uid 1000) for security.
  All host-mounted directories must be owned by 1000:1000.
- The `restart: unless-stopped` policy in docker-compose.yml handles container-level
  restarts. The systemd service handles host-level reboots.
- Gateway bind mode is `lan` (not `loopback`) because inside the Docker container,
  the gateway must listen on all container interfaces for the port mapping to work.
  The loopback restriction is enforced at the Docker port binding level
  (`127.0.0.1:18789:18789` in the override).
