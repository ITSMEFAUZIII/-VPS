# 9Router VPS Setup Notes

## Server Info
- **VPS IP**: 139.180.221.124
- **Provider**: Vultr
- **OS**: Ubuntu with CyberPanel
- **CyberPanel Dashboard**: https://139.180.221.124:8443

## 9Router Setup

### Docker Command (Current)
```bash
docker run -d \
  --name 9router \
  --privileged \
  --cap-add=NET_ADMIN \
  -p 20128:20128 \
  -p 9443:443 \
  -v /home/bun_data:/home/bun/.9router \
  9router/9router:latest
```

### Ports
- **20128** → 9Router dashboard & API
- **9443** → MITM proxy (mapped to 443 inside container)
- Port 443 on host is used by **nginx** (CyberPanel)
- Port 8443 on host is used by **apache2** (CyberPanel)

### Config Location
- Inside container: `/home/bun/.9router/db.json`
- On host (volume): `/home/bun_data/db.json`

### Firewall (UFW)
```
Status: active
Ports allowed: 22, 80, 443, 8443, 9443, 20128
```

## Current Problem: MITM "Missing apiKey or sudoPassword"

### What We Tried
1. Added `mitmSudoPassword`, `sudoPassword` to db.json settings - didn't work
2. Set `requireApiKey: false` - didn't work
3. Tried updating Docker image - image was already "latest" (v0.4.8)
4. Updated via web dashboard - container crashed (Exited 0)

### Status Before Crash
- 9Router was accessible at http://139.180.221.124:20128
- Dashboard was working
- MITM Start Server button still showed "Missing apiKey or sudoPassword"
- Version shown: v0.4.8 (latest available: v0.4.46 shown in UI)

## Goal: Setup Antigravity IDE via MITM

### Architecture
```
Laptop (Antigravity IDE)
  → DNS resolve to 139.180.221.124 (from hosts file)
  → nginx reverse proxy (port 443) → 9Router MITM (port 9443)
  → 9Router routes to AI model (Gemini/Kiro/OpenAI)
  → Response back to Antigravity
```

### Hosts File (Windows Laptop)
Location: `C:\Windows\System32\drivers\etc\hosts`
```
139.180.221.124 daily-cloudcode-pa.googleapis.com
139.180.221.124 cloudcode-pa.googleapis.com
```

### Provider Connections (were configured before reset)
1. **Kiro** (OAuth) - Account 1 & Account 2
2. **Codex/OpenAI** (OAuth) - ChatGPT Go plan

## Next Steps (TODO)

1. **Fix container crash** - restart 9router:
   ```bash
   docker start 9router
   # or if that doesn't work:
   docker rm 9router
   docker run -d \
     --name 9router \
     --privileged \
     --cap-add=NET_ADMIN \
     -p 20128:20128 \
     -p 9443:443 \
     -v /home/bun_data:/home/bun/.9router \
     9router/9router:latest
   ```

2. **Solve MITM "Missing apiKey or sudoPassword"** - possible solutions:
   - Try npm install method instead of Docker (npm i -g 9router) to get v0.4.46
   - Check if newer Docker image tag exists
   - Look for correct config field name in source code

3. **Setup nginx reverse proxy (Opsi A)** for port 443 → 9443:
   ```nginx
   # /etc/nginx/conf.d/9router-mitm.conf
   server {
       listen 443 ssl;
       server_name daily-cloudcode-pa.googleapis.com cloudcode-pa.googleapis.com;
       
       # Use 9Router's self-signed cert
       ssl_certificate /path/to/9router/cert.pem;
       ssl_certificate_key /path/to/9router/key.pem;
       
       location / {
           proxy_pass https://127.0.0.1:9443;
           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
       }
   }
   ```

4. **Re-login providers** (Kiro, OpenAI/Codex) from dashboard

5. **Install SSL cert on laptop** for MITM to work

## Alternative Approach: Install 9Router directly (not Docker)

If Docker keeps causing issues, try installing directly on VPS:
```bash
# Install Node.js if not present
curl -fsSL https://deb.nodesource.com/setup_20.x | bash -
apt install -y nodejs

# Install 9Router globally
npm i -g 9router

# Run 9Router
9router
```
This would give v0.4.46 and native sudo access (no Docker permission issues).
