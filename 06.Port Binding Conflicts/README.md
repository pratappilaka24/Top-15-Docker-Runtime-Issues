# Issue 06: Port Binding Conflicts — Container Fails to Start (Address Already in Use)

## 🔴 What Is This Issue?

A container fails to start because another process or container is already listening on the same host port. This produces the error: `bind: address already in use`. Extremely common in production when deploying multiple versions, after a failed deploy leaves a zombie container, or when system services use the same port.

---

## 🧪 How to Reproduce

```bash
# This will fail for app-instance-2 (duplicate port 8080)
docker compose up

# Expected error:
# Error response from daemon: driver failed programming external connectivity:
# Bind for 0.0.0.0:8080 failed: port is already allocated
```

---

## 🔍 Step-by-Step Debugging

### Step 1 — Identify what is using the port

```bash
# Check what's on port 8080 (host level)
sudo ss -tlnp | grep :8080
sudo ss -tulnp | grep 8080

# Or using netstat (older systems)
sudo netstat -tlnp | grep :8080

# Or lsof
sudo lsof -i :8080
sudo lsof -i TCP:8080

# Quick check on all listening ports
sudo ss -tlnp
```

### Step 2 — Check which container has the port

```bash
# List all containers with their port mappings
docker ps --format "table {{.Names}}\t{{.Ports}}"

# Find container using specific port
docker ps | grep "8080"

# Inspect all port bindings
docker inspect $(docker ps -q) --format='{{.Name}}: {{.HostConfig.PortBindings}}'
```

### Step 3 — Check if a system service is using the port

```bash
# Which service is listening on a port?
sudo ss -tlnp | grep 8080
# The "users" column shows the process name and PID

# Get more info about the process
PID=$(sudo ss -tlnp | grep 8080 | grep -oP '(?<=pid=)\d+')
sudo ps -p $PID -o pid,ppid,cmd
sudo cat /proc/$PID/cmdline | tr '\0' ' '

# Check if it's a systemd service
sudo systemctl status $(sudo ps -p $PID -o comm=)
```

### Step 4 — Check Docker's port allocation

```bash
# List Docker-managed port allocations
docker port app_instance_1
docker port app_instance_2 2>/dev/null || echo "Container not running"

# Check via network inspect
docker network inspect bridge | grep -A10 "Ports"
```

### Step 5 — Find zombie / stopped containers holding ports

```bash
# List ALL containers including stopped ones
docker ps -a --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"

# Stopped containers sometimes still hold ports until removed
docker ps -a | grep -i "exited"

# Remove all stopped containers
docker container prune -f
```

### Step 6 — Check if firewall is interfering

```bash
# List all firewall rules
sudo firewall-cmd --list-all

# Check iptables rules Docker created
sudo iptables -t nat -L -n | grep 8080
sudo iptables -L -n | grep 8080
```

---

## ✅ Resolution & Best Practices

### Fix 1 — Kill the conflicting process

```bash
# Find and kill process using port 8080
PID=$(sudo lsof -ti :8080)
sudo kill -9 $PID

# Or stop the conflicting container
docker stop app_instance_1
```

### Fix 2 — Use different ports in compose

```yaml
services:
  app-instance-2:
    ports:
      - "8082:80"    # Use unique host port
```

### Fix 3 — Use dynamic port assignment

```yaml
# Let Docker choose a free port automatically
services:
  app:
    ports:
      - "80"    # No host port specified — Docker assigns random port
```

```bash
# Find the assigned port
docker port app_instance_2
```

### Fix 4 — Use environment-based port configuration

```yaml
services:
  app:
    ports:
      - "${APP_PORT:-8080}:80"    # Override with env var
```

```bash
APP_PORT=8082 docker compose up
```

### Fix 5 — Use a reverse proxy (best practice for production)

```yaml
# Use Nginx/Traefik as reverse proxy — all services on port 80/443
services:
  traefik:
    image: traefik:v3.0
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock

  app-1:
    image: nginx:alpine
    labels:
      - "traefik.http.routers.app1.rule=Host(`app1.example.com`)"
    # No direct port mapping needed!

  app-2:
    image: nginx:alpine
    labels:
      - "traefik.http.routers.app2.rule=Host(`app2.example.com`)"
    # No direct port mapping needed!
```

### Fix 6 — Script to find a free port

```bash
#!/bin/bash
find_free_port() {
  local port=$1
  while sudo ss -tlnp | grep -q ":${port} "; do
    port=$((port + 1))
  done
  echo $port
}
FREE_PORT=$(find_free_port 8080)
echo "Using port: $FREE_PORT"
```

---

## 📋 Key Commands Summary

| Command | Purpose |
|---------|---------|
| `sudo ss -tlnp \| grep :PORT` | Find process on specific port |
| `sudo lsof -i :PORT` | Detailed port usage info |
| `docker ps --format "table ..."` | Container port mappings |
| `docker port <container>` | Container port mapping |
| `docker container prune -f` | Remove stopped containers |
| `sudo iptables -t nat -L -n \| grep PORT` | Docker NAT rules |

---

## 📚 RHEL 10 Specific Notes

- `firewalld` on RHEL may block ports even if no process listens — check `firewall-cmd --list-ports`
- Podman on RHEL 10: rootless Podman can't bind ports <1024 without `net.ipv4.ip_unprivileged_port_start` sysctl
- `sudo sysctl -w net.ipv4.ip_unprivileged_port_start=80` to allow low port binding for rootless containers
