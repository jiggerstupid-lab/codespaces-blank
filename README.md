# Chrome Docker - Remote Browser Environment

A Docker-based containerized Chrome browser environment with VNC and noVNC access, deployed on Fly.io. This project provides a remote, headless browser environment accessible through a web interface or VNC client.

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Local Setup & Development](#local-setup--development)
- [Usage](#usage)
- [Deployment](#deployment)
- [Production](#production)
- [Monitoring & Logs](#monitoring--logs)
- [Troubleshooting](#troubleshooting)
- [Maintenance](#maintenance)
- [Deletion & Cleanup](#deletion--cleanup)
- [Security Considerations](#security-considerations)
- [FAQ](#faq)

---

## Overview

This project containerizes Google Chrome in an Ubuntu environment with remote access capabilities:

- **X11 Virtual Display (Xvfb)**: Provides a virtual display for GUI applications
- **Fluxbox**: Lightweight window manager for X11
- **VNC Server (x11vnc)**: Remote desktop protocol access
- **noVNC**: Browser-based VNC client for web access
- **Supervisor**: Process manager to keep all services running

**Default Access Port**: 8080 (noVNC web interface)  
**Deployment Platform**: Fly.io  
**Container Runtime**: Docker

---

## Architecture

### Components

```
┌─────────────────────────────────────────────┐
│           Docker Container                  │
├─────────────────────────────────────────────┤
│  Supervisor (Process Manager)               │
│  ├─ Xvfb (Virtual Display :99)              │
│  ├─ Fluxbox (Window Manager)                │
│  ├─ x11vnc (VNC Server on :5900)            │
│  ├─ noVNC (Web Interface on :8080)          │
│  └─ Google Chrome                           │
└─────────────────────────────────────────────┘
         ↓
    ┌─────────────────┐
    │   Fly.io App    │
    │ (chrome-docker- │
    │  broken-glitter-│
    │      8271)      │
    └─────────────────┘
```

### Service Dependencies

1. **Xvfb** (Priority 100) - Started first, provides virtual display
2. **Fluxbox** (Priority 200) - Window manager for display
3. **x11vnc** (Priority 300) - VNC server for remote access
4. **noVNC** (Priority 400) - Web VNC client proxy
5. **Chrome** (Priority 500) - Browser application

---

## Prerequisites

### For Local Development

- **Docker** (version 20.10+)
- **Docker Compose** (optional, for easier management)
- A **VNC viewer** (e.g., TigerVNC, RealVNC) for VNC access
- **git** for version control

### For Fly.io Deployment

- **Fly.io account** (free tier available)
- **Flyctl CLI** installed (`brew install flyctl` on macOS, or download from fly.io)
- Authentication: `flyctl auth login`

### System Resources

- **Memory**: 1GB minimum (configured for Fly.io)
- **CPU**: Shared CPU (Fly.io shared-cpu-1x VM)
- **Disk Space**: ~2GB for Docker image and Chrome data

---

## Local Setup & Development

### 1. Clone the Repository

```bash
cd /workspaces/codespaces-blank
git clone <repository-url> .
cd chrome-docker
```

### 2. Build the Docker Image

```bash
docker build -t my-chrome-browser .
```

**Build Output**: Creates an image ~2GB in size with Ubuntu 22.04, Chrome, VNC, and noVNC.

### 3. Run the Container Locally

```bash
docker run -d \
  -p 8080:8080 \
  -p 5900:5900 \
  --name chrome-container \
  my-chrome-browser
```

**Flags Explained**:
- `-d`: Run in detached mode
- `-p 8080:8080`: Map noVNC web interface
- `-p 5900:5900`: Map VNC server port
- `--name chrome-container`: Container name for easy reference

### 4. Verify Container is Running

```bash
docker ps | grep chrome-container
```

Check logs:
```bash
docker logs chrome-container
```

### 5. Access the Browser

**Via Web (noVNC)**:
- Open browser: `http://localhost:8080`
- Click "Connect" button
- VNC password: `a` (default, set in Dockerfile)

**Via VNC Client**:
- Server: `localhost:5900`
- Password: `a`

### 6. Stop and Remove Container

```bash
docker stop chrome-container
docker rm chrome-container
```

---

## Usage

### Web Interface Access (noVNC)

1. Navigate to `http://localhost:8080` (local) or your Fly.io app URL
2. Click the **Connect** button
3. Enter password: `a` (or your configured password)
4. Use the Chrome browser interface

### VNC Client Access

**macOS**:
```bash
open vnc://localhost:5900
# Or use: Screen Sharing app → File → Connect to Server
```

**Linux**:
```bash
vncviewer localhost:5900
```

**Windows**:
- Use TigerVNC or RealVNC Viewer
- Connect to: `localhost:5900`

### Changing VNC Password

Rebuild the Docker image with a new password:

In [Dockerfile](chrome-docker/Dockerfile), change:
```dockerfile
RUN x11vnc -storepasswd a /root/.vnc/passwd
```

To:
```dockerfile
RUN x11vnc -storepasswd your_new_password /root/.vnc/passwd
```

Then rebuild:
```bash
docker build -t my-chrome-browser .
```

### Custom Display Resolution

Edit [supervisord.conf](chrome-docker/supervisord.conf):
```properties
[program:xvfb]
command=/usr/bin/Xvfb :99 -screen 0 1920x1080x24 -ac +extension GLX +render -noreset
```

Change `1920x1080x24` to desired resolution (e.g., `3840x2160x24` for 4K).

Or set environment variable when running:
```bash
docker run -e RESOLUTION=3840x2160x24 -p 8080:8080 -d my-chrome-browser
```

---

## Deployment

### Deploy to Fly.io

#### Step 1: Install Flyctl

```bash
curl -L https://fly.io/install.sh | sh
# Add to PATH if needed
export PATH="$HOME/.fly/bin:$PATH"
```

#### Step 2: Authenticate

```bash
flyctl auth login
```

#### Step 3: Create Fly.io App (First Time Only)

```bash
cd chrome-docker
flyctl launch
```

This will:
- Prompt for app name (or auto-generate)
- Create `fly.toml` configuration
- Ask to deploy immediately (choose "No" if you want to modify first)

#### Step 4: Deploy

```bash
flyctl deploy
```

**What happens**:
1. Docker image is built
2. Pushed to Fly.io registry
3. Container deployed to specified region
4. Service becomes available at `https://app-name.fly.dev`

#### Step 5: Verify Deployment

```bash
flyctl status
```

Access the browser:
```bash
flyctl open
```

This opens `https://app-name.fly.dev` in your browser.

### View Deployment Logs

```bash
flyctl logs
```

Tail logs in real-time:
```bash
flyctl logs --tail
```

---

## Production

### Production Configuration

The [fly.toml](chrome-docker/fly.toml) is pre-configured for production:

```toml
app = 'chrome-docker-broken-glitter-8271'
primary_region = 'lax'

[build]
# Uses included Dockerfile

[http_service]
  internal_port = 8080
  force_https = true              # Enforces HTTPS
  auto_stop_machines = 'stop'     # Stops when idle
  auto_start_machines = true      # Restarts on request
  min_machines_running = 0        # Can scale to zero

[[vm]]
  memory = '1gb'
  cpu_kind = 'shared'
  cpus = 1
```

### Production Best Practices

#### 1. Change Default VNC Password

**Security Risk**: Default password `a` is in the repository. Change immediately!

1. Update [Dockerfile](chrome-docker/Dockerfile):
   ```dockerfile
   RUN x11vnc -storepasswd your_secure_password /root/.vnc/passwd
   ```

2. Deploy:
   ```bash
   flyctl deploy
   ```

#### 2. Enable HTTPS Authentication

Add basic HTTP authentication to noVNC by modifying [supervisord.conf](chrome-docker/supervisord.conf):

```properties
[program:novnc]
command=/opt/novnc/utils/novnc_proxy --vnc localhost:5900 --listen 8080 --cert /path/to/cert
```

#### 3. Scale Down to Zero

The app is configured to scale to zero machines when idle (cost savings):

```bash
flyctl scale count 0
```

Resume with:
```bash
flyctl scale count 1
```

Or manually via `flyctl open` - it will auto-start.

#### 4. Custom Domain

Add a custom domain:
```bash
flyctl certs create yourdomain.com
```

#### 5. Monitoring

Set up monitoring alerts in Fly.io dashboard:
- Navigate to your app → Monitoring
- Configure health checks and alerts

#### 6. Backups

Chrome user data is stored in the container's ephemeral filesystem. To persist data:

1. Modify [Dockerfile](chrome-docker/Dockerfile) to use volumes
2. Configure volume in [fly.toml](chrome-docker/fly.toml):
   ```toml
   [[mounts]]
     source = "chrome_data"
     destination = "/root/.config/google-chrome"
   ```

3. Create volume:
   ```bash
   flyctl volumes create chrome_data
   ```

---

## Monitoring & Logs

### View Container Logs

**Local**:
```bash
docker logs chrome-container
# Follow logs
docker logs -f chrome-container
```

**Production (Fly.io)**:
```bash
# Recent logs
flyctl logs

# Stream logs
flyctl logs --tail

# Filter by process
flyctl logs | grep chrome
```

### Check Process Status

**Inside container**:
```bash
docker exec chrome-container supervisorctl status
```

**Output example**:
```
xvfb              RUNNING   pid 10, uptime 0:05:23
fluxbox           RUNNING   pid 11, uptime 0:05:22
x11vnc            RUNNING   pid 12, uptime 0:05:21
novnc             RUNNING   pid 13, uptime 0:05:20
chrome            RUNNING   pid 14, uptime 0:05:19
```

### Restart Individual Services

```bash
# From host
docker exec chrome-container supervisorctl restart chrome

# Or restart all
docker exec chrome-container supervisorctl restart all
```

### Memory and CPU Usage

**Local**:
```bash
docker stats chrome-container
```

**Production**:
```bash
flyctl ssh console
# Then inside:
top
```

---

## Troubleshooting

### Issue: Cannot Connect to noVNC

**Symptoms**: Browser page loads but won't connect to VNC.

**Solutions**:
1. Check container is running:
   ```bash
   docker ps | grep chrome-container
   ```

2. Check logs for errors:
   ```bash
   docker logs chrome-container | grep -i error
   ```

3. Verify port mapping:
   ```bash
   docker port chrome-container
   ```

4. Restart noVNC service:
   ```bash
   docker exec chrome-container supervisorctl restart novnc
   ```

### Issue: "Connection Refused" on Port 8080

**Cause**: Port already in use or container not running.

**Solution**:
```bash
# Find process using port 8080
lsof -i :8080

# Kill process or use different port
docker run -p 8081:8080 -d my-chrome-browser
```

### Issue: Chrome Crashes or Won't Start

**Symptoms**: Chrome process keeps restarting or exits immediately.

**Solutions**:
1. Check Chrome logs:
   ```bash
   docker exec chrome-container tail -f /var/log/supervisor/chrome_err.log
   ```

2. Verify Xvfb (display) is running:
   ```bash
   docker exec chrome-container supervisorctl status xvfb
   ```

3. Increase memory (if running locally):
   ```bash
   docker run -m 2g -p 8080:8080 -d my-chrome-browser
   ```

4. For Fly.io, increase VM memory in [fly.toml](chrome-docker/fly.toml):
   ```toml
   [[vm]]
     memory = '2gb'  # Increased from 1gb
   ```

### Issue: VNC Password Not Working

**Solution**:
1. Verify password in Dockerfile matches what you set
2. Rebuild image:
   ```bash
   docker build --no-cache -t my-chrome-browser .
   ```

3. Remove old container:
   ```bash
   docker rm chrome-container
   ```

4. Run new container

### Issue: Slow Performance

**Causes & Solutions**:

| Issue | Solution |
|-------|----------|
| Low memory | Increase VM memory in `fly.toml` or local docker `-m` flag |
| Network latency | Choose closer Fly.io region in `fly.toml` |
| High CPU | Reduce display resolution in `supervisord.conf` |
| Disk full | Check container disk usage: `docker exec chrome-container df -h` |

---

## Maintenance

### Regular Updates

#### Update Chrome

```bash
# Rebuild image (pulls latest Chrome)
docker build -t my-chrome-browser .

# Deploy to Fly.io
flyctl deploy
```

#### Update Ubuntu Base

Edit [Dockerfile](chrome-docker/Dockerfile):
```dockerfile
FROM ubuntu:24.04  # Change from ubuntu:22.04
```

Then rebuild and deploy.

### Clean Up Unused Docker Resources

```bash
# Remove unused images
docker image prune

# Remove unused containers
docker container prune

# Remove unused volumes
docker volume prune

# Full cleanup
docker system prune -a
```

### Monitor Disk Space

```bash
# Local
docker exec chrome-container df -h

# Fly.io
flyctl ssh console
# Then: df -h
```

### Backup Chrome User Data

```bash
# Copy from container
docker cp chrome-container:/root/.config/google-chrome ./backup/

# Restore to new container
docker run -v $(pwd)/backup/.config/google-chrome:/root/.config/google-chrome -p 8080:8080 -d my-chrome-browser
```

---

## Deletion & Cleanup

### Delete Local Development Setup

```bash
# Stop container
docker stop chrome-container

# Remove container
docker rm chrome-container

# Remove image
docker rmi my-chrome-browser

# Remove related volumes (if any)
docker volume ls
docker volume rm <volume-name>
```

### Delete from Fly.io

#### Option 1: Destroy App (Recommended)

```bash
flyctl apps destroy chrome-docker-broken-glitter-8271
```

**Confirmation prompt** will appear. Type app name to confirm.

#### Option 2: Scale to Zero (Pause)

To pause without deleting:
```bash
flyctl scale count 0
```

Resume later:
```bash
flyctl scale count 1
```

#### Option 3: Remove from CLI

```bash
# Remove app from local CLI
flyctl apps remove chrome-docker-broken-glitter-8271
```

### Clean Up SSH Keys

Remove SSH key files if present (for security):

```bash
# In project directory
rm -f fly_key fly_key-cert.pub

# Or from Fly.io dashboard
flyctl ssh issue
```

### Remove Volumes

If volumes were created in Fly.io:

```bash
flyctl volumes list
flyctl volumes destroy <volume-id>
```

---

## Security Considerations

### ⚠️ Critical Security Issues

1. **Default VNC Password**
   - Current: `a` (in Dockerfile)
   - Action: **Change immediately in production**

2. **No Authentication on noVNC**
   - Anyone with access to port 8080 can connect
   - Action: Implement reverse proxy authentication or IP whitelist

3. **Exposed SSH Keys**
   - `fly_key` and `fly_key-cert.pub` are in repository
   - Action: Remove, regenerate, and rotate immediately
   - Action: Add to `.gitignore`

### Recommended Security Hardening

#### 1. Create `.gitignore`

```gitignore
# Security
fly_key
fly_key-cert.pub

# Build artifacts
*.log
.DS_Store

# Development
node_modules/
__pycache__/
```

#### 2. Use SSH Keys Securely

Never commit SSH keys. Use:
```bash
flyctl secrets set FLY_SSH_KEY=$(cat fly_key)
```

#### 3. Implement IP Whitelist

Use Fly.io's network policies or reverse proxy (nginx/Caddy).

#### 4. HTTPS Enforcement

Already enabled in [fly.toml](chrome-docker/fly.toml):
```toml
force_https = true
```

#### 5. Regular Updates

```bash
# Update base image and dependencies
docker build --no-cache -t my-chrome-browser .
flyctl deploy
```

---

## FAQ

### Q: Can I run multiple Chrome instances?

**A**: The current configuration runs one Chrome instance. To scale:

1. Modify supervisor config to run multiple Chrome processes
2. Modify noVNC to support multiple VNC sessions
3. Deploy with `flyctl scale count N` for multiple machines

### Q: Can I automate browser tasks?

**A**: Yes! You can:
- Use **Puppeteer** or **Playwright** in a separate container
- Connect via Chrome DevTools Protocol
- Run scripts in the container

### Q: How much does Fly.io cost?

**A**: 
- Free tier: $5/month credit
- Shared CPU VM (current config): ~$0.13/hour when running
- Scales to zero when idle (no cost)

### Q: Can I use a different browser?

**A**: Yes! Modify [Dockerfile](chrome-docker/Dockerfile):
- Firefox: Replace `google-chrome-stable` with `firefox`
- Chromium: Use `chromium-browser` package
- Others: Similar package installation process

### Q: How do I keep data between sessions?

**A**: Enable persistent volumes:

In [fly.toml](chrome-docker/fly.toml):
```toml
[[mounts]]
  source = "chrome_data"
  destination = "/root/.config/google-chrome"
```

Create volume:
```bash
flyctl volumes create chrome_data
```

### Q: Can I access this from mobile?

**A**: Yes! via noVNC web interface. Open `https://app-name.fly.dev` on mobile browser.

### Q: How do I increase available memory?

**A**: Edit [fly.toml](chrome-docker/fly.toml):
```toml
[[vm]]
  memory = '2gb'  # or '4gb'
```

Then deploy:
```bash
flyctl deploy
```

### Q: Can I run this on other platforms?

**A**: Yes! This runs on any Docker-compatible platform:
- Heroku (with modifications)
- AWS (ECS, AppRunner)
- Google Cloud Run
- DigitalOcean App Platform
- Self-hosted Kubernetes

---

## Support & Resources

- **Fly.io Documentation**: https://fly.io/docs/
- **Docker Documentation**: https://docs.docker.com/
- **noVNC**: https://github.com/novnc/noVNC
- **Supervisor**: http://supervisord.org/
- **Chrome Headless**: https://chromium.googlesource.com/chromium/src/+/lkgm/headless/README.md

---

## License

[Add your license here]

## Contributing

[Add contribution guidelines here]

---

**Last Updated**: January 2026  
**Version**: 1.0.0  
**Status**: Production Ready
