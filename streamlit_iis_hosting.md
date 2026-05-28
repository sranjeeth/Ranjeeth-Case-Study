# Hosting Streamlit on IIS with WebSocket Support
## A Real-World Case Study: `streamlit.example.com`

> **Author:** Opal ERP Team  
> **Date:** May 2026  
> **Scenario:** Hosting a Streamlit Python app on Windows Server via IIS as a reverse proxy, accessible publicly at `https://streamlit.example.com`

---

## Table of Contents

1. [Overview](#overview)
2. [Architecture](#architecture)
3. [Prerequisites](#prerequisites)
4. [Step-by-Step Setup](#step-by-step-setup)
   - [Step 1: Install IIS Modules](#step-1-install-iis-modules)
   - [Step 2: Configure ARR Proxy](#step-2-configure-arr-proxy)
   - [Step 3: Create the Streamlit Service (NSSM)](#step-3-create-the-streamlit-service-nssm)
   - [Step 4: Configure Streamlit](#step-4-configure-streamlit)
   - [Step 5: Create IIS Site and web.config](#step-5-create-iis-site-and-webconfig)
   - [Step 6: DNS Configuration](#step-6-dns-configuration)
   - [Step 7: SSL Certificate](#step-7-ssl-certificate)
5. [Difficulties Faced & Solutions](#difficulties-faced--solutions)
   - [Problem 1: Running the Wrong Entry Point](#problem-1-running-the-wrong-entry-point)
   - [Problem 2: WebSocket Not Working After Basic Setup](#problem-2-websocket-not-working-after-basic-setup)
   - [Problem 3: CDN Layer Blocking WebSocket](#problem-3-cdn-layer-blocking-websocket-namecheap-cdn)
   - [Problem 4: DNS Still Showing Old IP After Change](#problem-4-dns-still-showing-old-ip-after-change)
   - [Problem 5: iisreset Breaking WebSocket](#problem-5-iisreset-breaking-websocket)
6. [Final Configurations (Copy-Paste Ready)](#final-configurations-copy-paste-ready)
7. [Verification Checklist](#verification-checklist)
8. [Best Practices](#best-practices)
9. [Quick Reference Commands](#quick-reference-commands)

---

## Overview

Streamlit is a Python web framework that uses **WebSocket connections** for real-time data streaming between the browser and the backend. Unlike regular HTTP apps, Streamlit **cannot function without WebSocket**. This makes hosting it behind a reverse proxy (like IIS) more complex than a typical web app.

This document captures the complete journey — every step, every problem, and every fix — from a fresh Windows Server to a fully working public HTTPS deployment.

**Tech Stack:**
- Windows Server (IIS 10)
- Streamlit (Python)
- IIS with ARR (Application Request Routing) + URL Rewrite
- NSSM (Non-Sucking Service Manager) for keeping Streamlit alive as a Windows Service
- Namecheap DNS
- Let's Encrypt / SSL certificate on IIS

---

## Architecture

```
Browser (User)
     │
     │  HTTPS (443) + WSS (WebSocket Secure)
     ▼
┌─────────────────────────────┐
│   IIS (Port 443)            │
│   streamlit.example.com          │
│                             │
│   URL Rewrite + ARR         │
│   ┌─────────────────────┐   │
│   │ WSS → WS proxy      │   │
│   │ HTTPS → HTTP proxy  │   │
│   └─────────────────────┘   │
└─────────────┬───────────────┘
              │  HTTP + WS (localhost)
              ▼
┌─────────────────────────────┐
│   Streamlit (Port 8501)     │
│   127.0.0.1:8501            │
│   Running as NSSM Service   │
└─────────────────────────────┘
```

**Key insight:** The browser connects via `wss://` (WebSocket Secure) but IIS forwards to Streamlit via plain `ws://` on localhost. IIS handles the SSL termination.

---

## Prerequisites

Before starting, ensure you have:

- [ ] Windows Server with IIS installed
- [ ] Python installed (3.9+ recommended)
- [ ] Streamlit app ready (`app.py` in your project folder)
- [ ] A domain name with DNS access (e.g., Namecheap)
- [ ] SSL certificate for your domain
- [ ] Adstreamlitstrator access on the server
- [ ] NSSM downloaded: https://nssm.cc/download

### Required IIS Modules
- **URL Rewrite Module** — https://www.iis.net/downloads/microsoft/url-rewrite
- **Application Request Routing (ARR)** — https://www.iis.net/downloads/microsoft/application-request-routing

---

## Step-by-Step Setup

### Step 1: Install IIS Modules

1. Download and install **URL Rewrite** from Microsoft's site
2. Download and install **ARR (Application Request Routing)** from Microsoft's site
3. Restart IIS after both installs:
   ```powershell
   iisreset
   ```

Verify installation:
- Open **IIS Manager** → click on server name → you should see **URL Rewrite** and **Application Request Routing Cache** icons

---

### Step 2: Configure ARR Proxy

ARR must have proxy mode enabled globally:

1. Open **IIS Manager** → click server root node
2. Double-click **Application Request Routing Cache**
3. In the right panel, click **Server Proxy Settings**
4. Check **Enable proxy**
5. Check **Enable WebSocket support**
6. Click **Apply**

---

### Step 3: Create the Streamlit Service (NSSM)

Running Streamlit as a Windows Service ensures it starts automatically and keeps running in the background.

```powershell
# Navigate to NSSM folder
cd C:\nssm\win64

# Install the service (replace paths with your actual paths)
.\nssm.exe install pystreamlitapp "C:\Python312\python.exe" "-m streamlit run C:\sites\streamlit\app.py"

# Set working directory
.\nssm.exe set pystreamlitapp AppDirectory "C:\sites\streamlit"

# Set stdout/stderr logging (optional but recommended)
.\nssm.exe set pystreamlitapp AppStdout "C:\sites\streamlit\logs\streamlit.log"
.\nssm.exe set pystreamlitapp AppStderr "C:\sites\streamlit\logs\streamlit_error.log"

# Start the service
net start pystreamlitapp
```

Verify it's running:
```powershell
sc query pystreamlitapp
# Should show: STATE: 4  RUNNING

# Also verify port is listening
netstat -an | findstr 8501
# Should show: 0.0.0.0:8501  LISTENING
```

> ⚠️ **Critical:** The NSSM service must point to your **Streamlit app file** (`app.py`), NOT to a FastAPI or other backend entry point. If you have both Streamlit and FastAPI in the same project, they are separate processes on separate ports.

---

### Step 4: Configure Streamlit

Create `.streamlit/config.toml` in your app's folder:

```toml
[server]
headless = true
port = 8501
enableCORS = false
enableXsrfProtection = false

[browser]
gatherUsageStats = false
```

**Why these settings matter behind a proxy:**

| Setting | Value | Reason |
|---------|-------|--------|
| `headless` | `true` | Prevents Streamlit from trying to open a browser on the server |
| `port` | `8501` | Explicit port so NSSM and IIS configs agree |
| `enableCORS` | `false` | IIS handles CORS; Streamlit's built-in CORS check would block proxy requests |
| `enableXsrfProtection` | `false` | XSRF tokens break when accessed through a proxy domain |

---

### Step 5: Create IIS Site and web.config

1. Open **IIS Manager** → right-click **Sites** → **Add Website**
2. Set:
   - **Site name:** `streamlit.example.com`
   - **Physical path:** folder where your `web.config` will live (e.g., `C:\sites\streamlit`)
   - **Binding:** HTTPS, port 443, hostname `streamlit.example.com`
   - **SSL certificate:** select your certificate

3. Create `web.config` in that physical path folder:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
  <system.webServer>

    <!-- REQUIRED: Enable WebSocket protocol at IIS level -->
    <webSocket enabled="true" />

    <rewrite>
      <rules>

        <!-- Rule 1: WebSocket upgrade requests → Streamlit WS -->
        <!-- Must come BEFORE the HTTP rule and have stopProcessing="true" -->
        <rule name="StreamlitWebSocket" stopProcessing="true">
          <match url="(.*)" />
          <conditions logicalGrouping="MatchAll">
            <add input="{HTTP_CONNECTION}" pattern="Upgrade" ignoreCase="true" />
            <add input="{HTTP_UPGRADE}" pattern="websocket" ignoreCase="true" />
          </conditions>
          <action type="Rewrite" url="ws://127.0.0.1:8501/{R:1}" />
        </rule>

        <!-- Rule 2: All other HTTP requests → Streamlit HTTP -->
        <rule name="StreamlitHTTP" stopProcessing="true">
          <match url="(.*)" />
          <action type="Rewrite" url="http://127.0.0.1:8501/{R:1}" />
        </rule>

      </rules>
    </rewrite>

  </system.webServer>
</configuration>
```

> ⚠️ **Rule order matters.** The WebSocket rule MUST come before the HTTP rule. URL Rewrite processes rules top to bottom and stops at the first match with `stopProcessing="true"`.

---

### Step 6: DNS Configuration

Point your subdomain's DNS A record directly to your server's public IP.

**In Namecheap (or any DNS provider):**

| Type | Host | Value | TTL |
|------|------|-------|-----|
| A Record | `streamlit` | `YOUR_SERVER_IP` | Automatic |

> ⚠️ **Critical — Disable CDN/Proxy.** If your DNS provider offers a CDN or proxy toggle (Namecheap, Cloudflare, etc.), **turn it OFF** for subdomains hosting Streamlit. CDN layers intercept WebSocket upgrade headers and block them, causing `wss://` to fail.

Verify DNS propagation:
```powershell
# Using Google DNS
nslookup streamlit.example.com 8.8.8.8

# Using Cloudflare DNS (usually faster propagation)
nslookup streamlit.example.com 1.1.1.1

# Using your DNS provider's own nameserver (instant)
nslookup streamlit.example.com ns1.namecheaphosting.com
```

---

### Step 7: SSL Certificate

Streamlit requires `wss://` (WebSocket Secure) when accessed via HTTPS. IIS must have a valid SSL certificate bound to the site.

Options:
- **Let's Encrypt** via win-acme: https://www.win-acme.com/
- **Namecheap SSL** (purchased): install via IIS Certificate Wizard
- **Self-signed** (not recommended for production)

Bind the certificate in IIS:
1. IIS Manager → Sites → `streamlit.example.com` → **Bindings**
2. Add/Edit HTTPS binding on port 443
3. Select your SSL certificate

---

## Difficulties Faced & Solutions

### Problem 1: Running the Wrong Entry Point

**Symptom:** Running `streamlit run main.py` throws errors about FastAPI routes or fails to start properly.

**Root Cause:** In projects that have both a FastAPI backend (`main.py`) and a Streamlit frontend (`app.py`), the entry points are different processes.

**Solution:**
```powershell
# ❌ Wrong — main.py is FastAPI
streamlit run main.py

# ✅ Correct — app.py is Streamlit
streamlit run app.py

# Run them separately:
# Terminal 1 (Backend):
cd opal-ocr-backend
python run_server.py        # Starts FastAPI on port 8000

# Terminal 2 (Frontend):
cd opal-ocr-frontend
streamlit run app.py        # Starts Streamlit on port 8501
```

---

### Problem 2: WebSocket Not Working After Basic Setup

**Symptom:** Streamlit page loads but freezes. Browser console shows:
```
WebSocket connection to 'wss://streamlit.example.com/_stcore/stream' failed
```

**Root Cause:** The initial `web.config` only had an HTTP rewrite rule. WebSocket upgrade requests (which use `Connection: Upgrade` and `Upgrade: websocket` headers) were not being handled separately and were being proxied as regular HTTP, causing the upgrade to fail.

**Solution:** Add a dedicated WebSocket rule that checks BOTH `{HTTP_CONNECTION}` and `{HTTP_UPGRADE}` headers, placed BEFORE the HTTP rule:

```xml
<rule name="StreamlitWebSocket" stopProcessing="true">
  <match url="(.*)" />
  <conditions logicalGrouping="MatchAll">
    <add input="{HTTP_CONNECTION}" pattern="Upgrade" ignoreCase="true" />
    <add input="{HTTP_UPGRADE}" pattern="websocket" ignoreCase="true" />
  </conditions>
  <action type="Rewrite" url="ws://127.0.0.1:8501/{R:1}" />
</rule>
```

> Checking only `{HTTP_UPGRADE}` is not sufficient. You must check **both** conditions together.

---

### Problem 3: CDN Layer Blocking WebSocket (Namecheap CDN)

**Symptom:** `web.config` looks correct. Streamlit service is running. But `wss://` still fails. Browser console repeats the WebSocket error.

**Discovery:**
```powershell
# Server's actual public IP
(Invoke-WebRequest -Uri 'https://api.ipify.org').Content
# Returns: YOUR_SERVER_IP

# What DNS resolves to
nslookup streamlit.example.com
# Returns: CDN_IP  ← DIFFERENT! This is the CDN
```

**Root Cause:** The DNS record for `streamlit` had Namecheap's CDN/HTTPS proxy toggle **enabled**. This caused all traffic to route through Namecheap's CDN server (`s64.cdn.namecheap.com` / `CDN_IP`) before reaching the real server. CDN/proxy layers intercept WebSocket upgrade headers and typically do not forward them, so the `wss://` handshake never reached IIS.

**Solution:**
1. Log in to Namecheap → Domain List → Manage → Advanced DNS
2. Find the `A Record` for the `streamlit` host
3. Turn **OFF** the CDN/HTTPS toggle (it should go from teal/enabled to grey/disabled)
4. The record should now be a plain `A Record` pointing directly to `YOUR_SERVER_IP`

**Verify the fix:**
```powershell
# Check via your DNS provider's nameserver (instant)
nslookup streamlit.example.com ns1.namecheaphosting.com
# Should return: YOUR_SERVER_IP  ✅

# After propagation (5–30 min), Google DNS will also be correct
nslookup streamlit.example.com 8.8.8.8
# Should return: YOUR_SERVER_IP  ✅
```

**Flush local DNS cache after the change:**
```powershell
# Must run in Adstreamlitstrator PowerShell
ipconfig /flushdns
```

> ⚠️ **This is the most common hidden cause** of WebSocket failures for Streamlit hosted behind IIS. Always verify that DNS resolves to YOUR server IP, not a CDN/proxy IP.

---

### Problem 4: DNS Still Showing Old IP After Change

**Symptom:** Changed the DNS record but `nslookup streamlit.example.com 8.8.8.8` still returns the old CDN IP.

**Root Cause:** DNS propagation delay. Public DNS resolvers (Google `8.8.8.8`, etc.) cache records based on TTL (Time to Live). Changes take 5–30 minutes to propagate.

**Solution:** Use multiple DNS resolvers to check propagation status:

```powershell
# Your DNS provider's nameserver — shows the change immediately
nslookup streamlit.example.com ns1.namecheaphosting.com

# Cloudflare — usually propagates faster than Google
nslookup streamlit.example.com 1.1.1.1

# Google — sometimes slower
nslookup streamlit.example.com 8.8.8.8
```

As long as `ns1.namecheaphosting.com` returns the correct IP, the change is saved. Just wait.

After Google DNS propagates, flush your local machine's cache:
```powershell
ipconfig /flushdns  # Run as Adstreamlitstrator
```

---

### Problem 5: iisreset Breaking WebSocket

**Symptom:** After running `iisreset`, the Streamlit WebSocket connection breaks and the app stops working until something is restarted.

**Root Cause:** `iisreset` restarts ALL IIS services, including the ARR proxy connection pool. The existing WebSocket connection between IIS and Streamlit (`127.0.0.1:8501`) is dropped. A browser refresh re-establishes it, but if the ARR proxy doesn't cleanly reconnect, errors can persist.

**Solutions:**

**Option A — Avoid `iisreset` for routine tasks. Use targeted commands:**
```powershell
# Restart only one site's app pool (doesn't affect other sites)
Restart-WebAppPool "streamlit.example.com"

# Stop/Start just one site
Stop-Website "streamlit.example.com"
Start-Website "streamlit.example.com"
```

**Option B — If `iisreset` is unavoidable, restart Streamlit service after:**
```powershell
iisreset
Start-Sleep -Seconds 5
net stop pystreamlitapp
Start-Sleep -Seconds 2
net start pystreamlitapp
```

**Option C — Create a combined reset script:**

Save as `restart-streamlit.ps1`:
```powershell
Write-Host "Restarting streamlit.example.com..."
Restart-WebAppPool "streamlit.example.com"
Start-Sleep -Seconds 3
net stop pystreamlitapp
Start-Sleep -Seconds 2
net start pystreamlitapp
Write-Host "Done. Check https://streamlit.example.com"
```

Run it as Adstreamlitstrator whenever you need to restart:
```powershell
powershell -ExecutionPolicy Bypass -File C:\scripts\restart-streamlit.ps1
```

---

## Final Configurations (Copy-Paste Ready)

### `.streamlit/config.toml`
```toml
[server]
headless = true
port = 8501
enableCORS = false
enableXsrfProtection = false

[browser]
gatherUsageStats = false
```

### `web.config` (IIS Site Root)
```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
  <system.webServer>
    <webSocket enabled="true" />
    <rewrite>
      <rules>
        <rule name="StreamlitWebSocket" stopProcessing="true">
          <match url="(.*)" />
          <conditions logicalGrouping="MatchAll">
            <add input="{HTTP_CONNECTION}" pattern="Upgrade" ignoreCase="true" />
            <add input="{HTTP_UPGRADE}" pattern="websocket" ignoreCase="true" />
          </conditions>
          <action type="Rewrite" url="ws://127.0.0.1:8501/{R:1}" />
        </rule>
        <rule name="StreamlitHTTP" stopProcessing="true">
          <match url="(.*)" />
          <action type="Rewrite" url="http://127.0.0.1:8501/{R:1}" />
        </rule>
      </rules>
    </rewrite>
  </system.webServer>
</configuration>
```

### NSSM Service Installation
```powershell
cd C:\nssm\win64
.\nssm.exe install pystreamlitapp "C:\Python312\python.exe" "-m streamlit run C:\sites\streamlit\app.py"
.\nssm.exe set pystreamlitapp AppDirectory "C:\sites\streamlit"
net start pystreamlitapp
```

---

## Verification Checklist

Run through this checklist after setup or after any changes:

```powershell
# 1. Streamlit service is running
sc query pystreamlitapp
# Expected: STATE: 4  RUNNING

# 2. Streamlit is listening on port 8501
netstat -an | findstr 8501
# Expected: 0.0.0.0:8501  LISTENING

# 3. Streamlit responds locally
Invoke-WebRequest -Uri "http://127.0.0.1:8501" -UseBasicParsing
# Expected: StatusCode 200

# 4. DNS resolves to your server IP (not a CDN)
nslookup streamlit.example.com 8.8.8.8
# Expected: YOUR_SERVER_IP  (your actual server IP)

# 5. HTTPS site responds
Invoke-WebRequest -Uri "https://streamlit.example.com" -UseBasicParsing
# Expected: StatusCode 200

# 6. Open browser → F12 Console
# Navigate to https://streamlit.example.com
# Expected: NO "WebSocket connection failed" errors
# Expected: wss://streamlit.example.com/_stcore/stream connects successfully
```

---

## Best Practices

### 1. Never use `iisreset` for routine operations
Use `Restart-WebAppPool "SiteName"` instead. It restarts only the relevant app pool without disrupting other sites or WebSocket connections.

### 2. Always disable CDN/proxy for Streamlit subdomains
Streamlit requires WebSocket. CDN layers (Namecheap, Cloudflare, etc.) either block or don't forward WebSocket upgrade headers by default. Use plain DNS A records pointing directly to your server.

### 3. Keep Streamlit as a Windows Service (NSSM)
Never run `streamlit run app.py` in a terminal for production. Use NSSM to register it as a Windows Service so it:
- Starts automatically on server reboot
- Restarts automatically if it crashes
- Runs in the background without a logged-in user

### 4. Separate services for separate apps
If you have both FastAPI and Streamlit, run them as separate NSSM services on separate ports:
- FastAPI → port 8000 (e.g., `pybackendapp` service)
- Streamlit → port 8501 (e.g., `pystreamlitapp` service)

### 5. Monitor logs
```powershell
# View Streamlit service logs
Get-Content "C:\sites\streamlit\logs\streamlit.log" -Tail 50 -Wait
```

### 6. Check `ipconfig /flushdns` after DNS changes
Always run as Adstreamlitstrator. Without this, your machine keeps using the cached (old) DNS entry even after you update the record.

---

## Quick Reference Commands

```powershell
# --- Service Management ---
sc query pystreamlitapp                        # Check status
net start pystreamlitapp                       # Start
net stop pystreamlitapp                        # Stop
net stop pystreamlitapp && net start pystreamlitapp # Restart

# --- IIS Management ---
iisreset                                  # Full IIS restart (avoid if possible)
Restart-WebAppPool "streamlit.example.com"    # Restart one app pool only
Stop-Website "streamlit.example.com"          # Stop one site
Start-Website "streamlit.example.com"         # Start one site

# --- DNS Debugging ---
nslookup streamlit.example.com 8.8.8.8        # Check via Google DNS
nslookup streamlit.example.com 1.1.1.1        # Check via Cloudflare DNS
nslookup streamlit.example.com ns1.namecheaphosting.com  # Check via Namecheap (instant)

# --- Network ---
ipconfig /flushdns                        # Clear DNS cache (run as Admin)
netstat -an | findstr 8501               # Verify Streamlit is listening
(Invoke-WebRequest -Uri 'https://api.ipify.org').Content  # Get server public IP

# --- Test Streamlit locally ---
Invoke-WebRequest -Uri "http://127.0.0.1:8501" -UseBasicParsing
```

---

## Summary

| Step | Action | Common Mistake |
|------|--------|----------------|
| 1 | Install URL Rewrite + ARR | Forgetting to enable proxy in ARR settings |
| 2 | Enable WebSocket in ARR | Skipping this step entirely |
| 3 | Run Streamlit as NSSM service | Running wrong file (`main.py` instead of `app.py`) |
| 4 | Set `config.toml` | Leaving CORS/XSRF protection enabled |
| 5 | Write `web.config` with WebSocket rule | Missing WebSocket rule or wrong rule order |
| 6 | Set DNS A record directly to server IP | Leaving CDN/proxy toggle ON |
| 7 | Bind SSL certificate in IIS | Using HTTP instead of HTTPS binding |

**The #1 hidden gotcha:** CDN/proxy toggles in DNS providers silently intercept WebSocket connections. Always verify with `nslookup` that your domain resolves to your actual server IP.

---

*This document was written based on a real deployment of the Opal OCR Frontend (Streamlit) at `streamlit.example.com` on Windows Server with IIS 10. Every problem documented here was encountered and resolved in production.*
