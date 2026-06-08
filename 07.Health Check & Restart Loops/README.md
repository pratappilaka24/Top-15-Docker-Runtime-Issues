# Issue 07: Health Check Failures & Container Restart Loops

## 🔴 What Is This Issue?

Containers enter a restart loop when health checks consistently fail. This can happen due to: incorrect health check commands, endpoints not responding, insufficient `start_period` for slow-starting apps, or actual application failures. Restart loops waste resources, generate noise in logs, and can cascade into broader failures.

---

## 🧪 How to Reproduce

```bash
docker compose up -d

# Watch health status change over time
watch -n2 "docker ps --format 'table {{.Names}}\t{{.Status}}'"

# Watch restart count climb
docker inspect unhealthy_app | grep -E '"RestartCount"|"Health"'
```

---

## 🔍 Step-by-Step Debugging

### Step 1 — Check container health status

```bash
# Quick status overview
docker ps --format "table {{.Names}}\t{{.Status}}"
# Status will show: (unhealthy), (healthy), (starting), or no parenthetical

# Detailed health information
docker inspect unhealthy_app | python3 -c "
import json, sys
data = json.load(sys.stdin)
health = data[0]['State']['Health']
print('Status:', health['Status'])
print('FailingStreak:', health['FailingStreak'])
print('Last 5 checks:')
for log in health['Log'][-5:]:
    print(f'  Exit:{log[\"ExitCode\"]} Output:{log[\"Output\"][:100]}')
"
```

### Step 2 — Check restart count

```bash
docker inspect unhealthy_app --format='RestartCount: {{.RestartCount}}'
docker inspect slow_start_app --format='RestartCount: {{.RestartCount}}'
```

### Step 3 — Run the health check manually

```bash
# Execute the exact health check command inside the container
docker exec unhealthy_app python3 -c "
import urllib.request
try:
    urllib.request.urlopen('http://localhost:8080/health')
    print('Health check PASSED')
except Exception as e:
    print(f'Health check FAILED: {e}')
"

# Check if the service is actually listening
docker exec unhealthy_app ss -tlnp | grep 8080
```

### Step 4 — Check logs around crash/restart times

```bash
# All logs with timestamps
docker logs unhealthy_app --timestamps

# Last 50 lines
docker logs unhealthy_app --tail 50

# Follow logs and watch restart events
docker logs -f unhealthy_app

# Check Docker events
docker events --filter container=unhealthy_app --since 10m
```

### Step 5 — Check health check configuration

```bash
docker inspect unhealthy_app | python3 -c "
import json, sys
data = json.load(sys.stdin)
hc = data[0]['Config']['Healthcheck']
print(json.dumps(hc, indent=2))
"
```

### Step 6 — Check system events and logs

```bash
# Docker daemon events
docker events --since 30m | grep -E "health|restart|die|start"

# Host-level container management logs
sudo journalctl -u docker.service | grep -E "restart|health|OOM" | tail -20
```

### Step 7 — Identify flapping vs consistent failure

```bash
# Check health log timing — flapping = intermittent, consistent = systematic
docker inspect unhealthy_app | python3 -c "
import json, sys
data = json.load(sys.stdin)
logs = data[0]['State']['Health']['Log']
for log in logs:
    print(f'{log[\"Start\"]}: exit={log[\"ExitCode\"]} output={log[\"Output\"][:80]}')
"
```

---

## ✅ Resolution & Best Practices

### Fix 1 — Set appropriate start_period for slow apps

```yaml
services:
  app:
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
      interval: 30s          # Check every 30s
      timeout: 10s           # Give 10s to respond
      retries: 5             # 5 consecutive failures = unhealthy
      start_period: 60s      # Don't count failures in first 60s
```

### Fix 2 — Use a proper health check endpoint

```yaml
# curl-based (most common)
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost:8080/healthz"]
  
# wget-based (if curl not available)
healthcheck:
  test: ["CMD", "wget", "--no-verbose", "--tries=1", "--spider",
         "http://localhost:8080/healthz"]

# Shell script form
healthcheck:
  test: ["CMD-SHELL", "curl -f http://localhost:8080/ || exit 1"]
```

### Fix 3 — Disable health check for debug (temporary)

```yaml
healthcheck:
  disable: true
```

```bash
# Override health check at runtime
docker run --no-healthcheck ...
```

### Fix 4 — Limit restart attempts

```yaml
services:
  app:
    restart: on-failure
    deploy:
      restart_policy:
        condition: on-failure
        delay: 10s
        max_attempts: 3
        window: 120s
```

### Fix 5 — Fix the actual health check endpoint

```python
# Python: proper /health endpoint
from http.server import HTTPServer, BaseHTTPRequestHandler
import json

class HealthHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path == '/health':
            # Check actual dependencies
            status = {"status": "ok", "db": "connected"}
            self.send_response(200)
            self.send_header('Content-Type', 'application/json')
            self.end_headers()
            self.wfile.write(json.dumps(status).encode())
```

---

## 📋 Key Commands Summary

| Command | Purpose |
|---------|---------|
| `docker ps --format "{{.Status}}"` | Container health status |
| `docker inspect <c> \| grep -A20 '"Health"'` | Full health check logs |
| `docker inspect <c> --format='{{.RestartCount}}'` | Restart count |
| `docker logs <c> --timestamps` | Timestamped logs |
| `docker events --filter container=<c>` | Container lifecycle events |
| `docker exec <c> <healthcheck-cmd>` | Run health check manually |
