# Issue 14: File Descriptor / Open File Limit Exhaustion

## 🔴 What Is This Issue?

Every open file, socket, pipe, and network connection consumes a file descriptor (FD). Linux limits the number of FDs per process via `ulimit -n`. When an application hits this limit, it gets `EMFILE: Too many open files` errors, causing connection refusals, crashes, and cascading failures. This is extremely common in high-throughput production systems — databases, web servers, message queues.

---

## 🧪 How to Reproduce

```bash
docker compose up -d fd-leaker fd-monitor

# Watch fd-leaker exhaust its FD limit
docker compose logs -f fd-leaker

# Watch fd-monitor show healthy FD usage
docker compose logs -f fd-monitor
```

---

## 🔍 Step-by-Step Debugging

### Step 1 — Check current FD limits in container

```bash
# Check ulimits
docker exec fd_leaker bash -c "ulimit -n"          # soft limit
docker exec fd_leaker bash -c "ulimit -Hn"         # hard limit

# Check via /proc
docker exec fd_leaker cat /proc/1/limits | grep "open files"
```

### Step 2 — Count open FDs per process

```bash
# Count FDs for PID 1 in the container
docker exec fd_leaker bash -c "ls /proc/1/fd | wc -l"

# List all open FDs with types
docker exec fd_leaker bash -c "ls -la /proc/1/fd"

# Full FD info with lsof
docker exec fd_leaker bash -c "
  apt-get install -y lsof 2>/dev/null
  lsof -p 1 | wc -l
  lsof -p 1 | head -20
"
```

### Step 3 — Check system-wide FD usage

```bash
# Total open files system-wide
cat /proc/sys/fs/file-nr
# Format: current_open  unused_open  max_open

# Maximum system FDs
cat /proc/sys/fs/file-max

# Percentage used
python3 -c "
with open('/proc/sys/fs/file-nr') as f:
    parts = f.read().split()
    current = int(parts[0])
    max_fds = int(parts[2])
    print(f'System FD usage: {current}/{max_fds} ({current/max_fds*100:.1f}%)')
"
```

### Step 4 — Find which container/process has the most FDs

```bash
# Check FD count for each container's main process
for container in $(docker ps -q); do
  name=$(docker inspect $container --format='{{.Name}}')
  pid=$(docker inspect $container --format='{{.State.Pid}}')
  fds=$(ls /proc/$pid/fd 2>/dev/null | wc -l)
  echo "$name (pid=$pid): $fds open FDs"
done | sort -t: -k2 -rn

# Host-level: find top FD-using processes
sudo lsof | awk '{print $2}' | sort | uniq -c | sort -rn | head -10
```

### Step 5 — Identify FD leak pattern

```bash
# Check what types of FDs are open (sockets, files, pipes)
docker exec fd_leaker bash -c "ls -la /proc/1/fd" | \
  sed 's/.*->//' | sort | uniq -c | sort -rn | head -20

# Look for temp files being accumulated
docker exec fd_leaker bash -c "ls /tmp/ | wc -l"
docker exec fd_leaker bash -c "ls /tmp/ | head -20"
```

### Step 6 — Check Nginx/database FD usage (common examples)

```bash
# For Nginx: check worker_connections vs FD limit
docker exec nginx_container nginx -V 2>&1 | grep worker
docker exec nginx_container bash -c "ulimit -n"
# Rule: worker_connections <= (ulimit -n) / worker_processes

# For PostgreSQL: check max_connections
docker exec postgres bash -c "psql -c 'SHOW max_connections;'"
# Each connection uses ~3-5 FDs
```

---

## ✅ Resolution & Best Practices

### Fix 1 — Set adequate ulimits in docker-compose

```yaml
services:
  app:
    ulimits:
      nofile:
        soft: 65536    # Production standard minimum
        hard: 65536
```

### Fix 2 — Set Docker daemon default ulimits

```bash
sudo tee /etc/docker/daemon.json << 'EOF'
{
  "default-ulimits": {
    "nofile": {
      "Name": "nofile",
      "Hard": 65536,
      "Soft": 65536
    }
  }
}
EOF
sudo systemctl restart docker
```

### Fix 3 — Fix the FD leak in application code

```python
# BAD: File descriptor leak
f = open('/tmp/data.txt', 'r')
data = f.read()
# f never closed!

# GOOD: Always use context managers
with open('/tmp/data.txt', 'r') as f:
    data = f.read()
# f is automatically closed

# GOOD: Socket with proper cleanup
import contextlib
with contextlib.closing(socket.socket()) as s:
    s.connect(('host', port))
    # s automatically closed

# GOOD: Connection pooling for databases
from sqlalchemy import create_engine
engine = create_engine(url, pool_size=10, max_overflow=20)
# Reuses connections instead of creating new ones
```

### Fix 4 — Set system-wide FD limits on RHEL host

```bash
# Check current limits
ulimit -n
cat /proc/sys/fs/file-max

# Set system-wide limits
sudo tee /etc/security/limits.d/99-nofile.conf << 'EOF'
*    soft    nofile    65536
*    hard    nofile    65536
root soft    nofile    65536
root hard    nofile    65536
EOF

# Set kernel parameter
sudo tee /etc/sysctl.d/99-fs.conf << 'EOF'
fs.file-max = 2097152
fs.nr_open = 1048576
EOF
sudo sysctl --system
```

### Fix 5 — Monitor FD usage with alerts

```bash
# FD monitoring script
sudo tee /usr/local/bin/fd-monitor.sh << 'EOF'
#!/bin/bash
THRESHOLD=80
for container in $(docker ps -q); do
  name=$(docker inspect $container --format='{{.Name}}')
  pid=$(docker inspect $container --format='{{.State.Pid}}')
  current=$(ls /proc/$pid/fd 2>/dev/null | wc -l)
  limit=$(cat /proc/$pid/limits 2>/dev/null | grep "open files" | awk '{print $4}')
  if [ -n "$limit" ] && [ "$limit" -gt 0 ]; then
    pct=$((current * 100 / limit))
    if [ "$pct" -gt "$THRESHOLD" ]; then
      echo "WARNING: $name FD usage at ${pct}% (${current}/${limit})"
    fi
  fi
done
EOF
chmod +x /usr/local/bin/fd-monitor.sh
```

---

## 📋 Key Commands Summary

| Command | Purpose |
|---------|---------|
| `docker exec <c> ulimit -n` | Container FD limit |
| `docker exec <c> ls /proc/1/fd \| wc -l` | Current FD count |
| `cat /proc/sys/fs/file-nr` | System-wide FD usage |
| `sudo lsof \| awk '{print $2}' \| sort \| uniq -c \| sort -rn \| head` | Top FD consumers |
| `cat /proc/<pid>/limits` | Process limits |
| `sudo lsof -p <pid>` | Process FD details |

---

## 📚 RHEL 10 Specific Notes

- RHEL 10: check `/etc/security/limits.d/` for existing limit overrides
- systemd services have their own `LimitNOFILE` directive in unit files
- For Docker daemon: also check `LimitNOFILE` in `/usr/lib/systemd/system/docker.service`
- `sudo systemctl show docker | grep LimitNOFILE`
- Consider `cat /proc/sys/fs/inotify/max_user_instances` for inotify watchers
