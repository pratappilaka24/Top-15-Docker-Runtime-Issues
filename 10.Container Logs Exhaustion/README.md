# Issue 10: Log Flooding — Container Logs Exhausting Host Disk Space

## 🔴 What Is This Issue?

By default, Docker stores container logs in JSON files at `/var/lib/docker/containers/<id>/<id>-json.log` with **no size limit**. A single verbose container can fill the entire host disk, causing all containers to fail, the host to become unresponsive, and data corruption. This is a silent killer in production — systems run fine for weeks then suddenly all fail simultaneously.

---

## 🧪 How to Reproduce

```bash
# WARNING: This will flood logs quickly. Monitor disk!
docker compose up -d log-flooder

# Watch disk fill up in real time
watch -n2 "du -sh /var/lib/docker/containers/ && df -h /var/lib/docker"

# After a minute, check how big the log is
docker inspect log_flooder --format='{{.LogPath}}'
ls -lh $(docker inspect log_flooder --format='{{.LogPath}}')
```

---

## 🔍 Step-by-Step Debugging

### Step 1 — Find disk usage by Docker

```bash
# Overall Docker disk usage
docker system df
docker system df -v   # Verbose: per-container

# Find the biggest log files
sudo du -sh /var/lib/docker/containers/*/
sudo find /var/lib/docker/containers -name "*.log" -exec ls -lh {} \; | sort -k5 -rh | head -10
```

### Step 2 — Identify which container has large logs

```bash
# Map log file sizes to container names
for dir in /var/lib/docker/containers/*/; do
  id=$(basename $dir)
  size=$(du -sh $dir/*.log 2>/dev/null | cut -f1)
  name=$(docker inspect $id --format='{{.Name}}' 2>/dev/null)
  echo "$size : $name ($id)"
done | sort -rh
```

### Step 3 — Check disk usage on the filesystem

```bash
# Disk usage
df -h /var/lib/docker
df -h /    # Check root filesystem

# inode usage (can also run out)
df -ih /var/lib/docker

# Find all large files on the filesystem
sudo find /var/lib/docker -size +100M -type f 2>/dev/null
```

### Step 4 — Check log rotation configuration

```bash
# Check per-container logging config
docker inspect log_flooder | python3 -c "
import json, sys
data = json.load(sys.stdin)
lc = data[0]['HostConfig']['LogConfig']
print('Driver:', lc['Type'])
print('Options:', json.dumps(lc.get('Config', {}), indent=2))
"

# Check global Docker daemon log config
sudo cat /etc/docker/daemon.json | python3 -c "import json,sys; d=json.load(sys.stdin); print(json.dumps(d.get('log-opts',{}), indent=2))"
```

### Step 5 — Check system journal space

```bash
# Systemd journal size (separate from Docker logs)
sudo journalctl --disk-usage

# Container logs also appear in journal if using journald driver
sudo journalctl -u docker | tail -20
```

### Step 6 — Emergency disk recovery

```bash
# EMERGENCY: If disk is full and containers are failing

# Step 1: Find and truncate the biggest log file (immediate relief)
LOG=$(sudo find /var/lib/docker/containers -name "*.log" -exec ls -s {} \; | sort -rn | head -1 | awk '{print $2}')
echo "Truncating: $LOG"
sudo truncate -s 0 $LOG

# Step 2: Clean up stopped containers, unused images, build cache
docker system prune -f          # Removes stopped containers, dangling images, build cache
docker system prune -af         # Also removes unused images (be careful!)
docker volume prune -f          # Remove unused volumes

# Step 3: Clear systemd journal
sudo journalctl --vacuum-size=100M
```

---

## ✅ Resolution & Best Practices

### Fix 1 — Set log limits per container (compose)

```yaml
services:
  app:
    logging:
      driver: "json-file"
      options:
        max-size: "50m"    # Max per log file
        max-file: "5"      # Keep 5 rotated files
        # Total max: 250MB per container
```

### Fix 2 — Set global Docker daemon defaults

```bash
sudo tee /etc/docker/daemon.json << 'EOF'
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "50m",
    "max-file": "5"
  }
}
EOF
sudo systemctl restart docker
# Note: applies only to NEW containers, not existing ones
```

### Fix 3 — Use local log driver (more efficient)

```yaml
services:
  app:
    logging:
      driver: "local"      # More efficient than json-file
      options:
        max-size: "50m"
        max-file: "5"
        compress: "true"   # Compress rotated files
```

### Fix 4 — Forward to centralized logging

```yaml
services:
  app:
    logging:
      driver: "fluentd"    # Or: gelf, splunk, awslogs
      options:
        fluentd-address: "localhost:24224"
        tag: "myapp.{{.Name}}"
```

### Fix 5 — Set up disk usage monitoring

```bash
# Alert script for Docker disk usage
sudo tee /usr/local/bin/docker-disk-monitor.sh << 'EOF'
#!/bin/bash
THRESHOLD=80
USAGE=$(df /var/lib/docker | tail -1 | awk '{print $5}' | tr -d '%')
if [ "$USAGE" -gt "$THRESHOLD" ]; then
  echo "ALERT: Docker disk usage at ${USAGE}%"
  docker system df
  find /var/lib/docker/containers -name "*.log" -exec ls -lh {} \; | sort -k5 -rh | head -5
fi
EOF
chmod +x /usr/local/bin/docker-disk-monitor.sh

# Add to cron
echo "*/5 * * * * /usr/local/bin/docker-disk-monitor.sh >> /var/log/docker-disk.log 2>&1" | sudo crontab -
```

### Fix 6 — Configure logrotate for Docker (RHEL)

```bash
sudo tee /etc/logrotate.d/docker-containers << 'EOF'
/var/lib/docker/containers/*/*.log {
  rotate 7
  daily
  compress
  missingok
  delaycompress
  copytruncate
}
EOF
```

---

## 📋 Key Commands Summary

| Command | Purpose |
|---------|---------|
| `docker system df` | Docker disk usage summary |
| `docker system df -v` | Per-container disk usage |
| `docker system prune -f` | Clean unused resources |
| `df -h /var/lib/docker` | Filesystem disk usage |
| `sudo find /var/lib/docker/containers -name "*.log" -exec ls -lh {} \;` | Find log files |
| `sudo truncate -s 0 <logfile>` | Emergency log truncation |
| `sudo journalctl --vacuum-size=100M` | Trim systemd journal |

---

## 📚 RHEL 10 Specific Notes

- RHEL 10 uses `/var/lib/docker` for Docker or `/var/lib/containers` for Podman
- Use `sudo lvextend` if the volume group has free space: `sudo lvextend -L +10G /dev/mapper/rhel-root`
- Podman: `podman system prune` and `podman system df` work identically
- Consider a dedicated LVM volume for `/var/lib/docker` in production
