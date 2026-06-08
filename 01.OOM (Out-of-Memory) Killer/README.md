# Issue 01: OOM (Out-of-Memory) Killer — Container Killed by Kernel

## 🔴 What Is This Issue?

The Linux OOM (Out-of-Memory) Killer terminates processes (or containers) when the system or cgroup memory limit is exhausted. In production, this manifests as containers suddenly disappearing with exit code **137** (SIGKILL). This is one of the most common and impactful production incidents.

---

## 🧪 How to Reproduce

```bash
# Start the container
docker compose up

# The container will allocate memory until killed. Watch it die:
docker stats oom_victim

# In a second terminal, observe the exit:
docker compose logs -f
```

---

## 🔍 Step-by-Step Debugging

### Step 1 — Check if the container was OOM killed

```bash
docker inspect oom_victim | grep -A5 '"State"'
# Look for: "OOMKilled": true
```

### Step 2 — Check exit code

```bash
docker inspect oom_victim --format='{{.State.ExitCode}}'
# Exit code 137 = killed by signal (SIGKILL from OOM killer)
```

### Step 3 — Check kernel OOM logs on the RHEL host

```bash
# OOM kill events are logged by the kernel
sudo journalctl -k | grep -i "oom\|killed process\|out of memory"

# Or check dmesg
sudo dmesg | grep -i oom | tail -20

# Check systemd journal for container service
sudo journalctl -u docker.service | grep -i oom
```

### Step 4 — Check cgroup memory stats before/during

```bash
# Find the container's cgroup
CONTAINER_ID=$(docker inspect oom_victim --format='{{.Id}}')

# On RHEL 10 (cgroup v2)
cat /sys/fs/cgroup/system.slice/docker-${CONTAINER_ID}.scope/memory.events
# Look for: oom_kill count > 0

cat /sys/fs/cgroup/system.slice/docker-${CONTAINER_ID}.scope/memory.current
cat /sys/fs/cgroup/system.slice/docker-${CONTAINER_ID}.scope/memory.max
```

### Step 5 — Monitor memory in real time

```bash
# Watch container stats
docker stats --no-stream oom_victim

# Real-time with interval
watch -n1 "docker stats --no-stream oom_victim"

# Check system-wide memory pressure
free -h
vmstat 1 5
```

### Step 6 — Check /proc for system memory events

```bash
# Check system OOM score adjustments
cat /proc/$(pgrep -f "python3")/oom_score
cat /proc/$(pgrep -f "python3")/oom_score_adj

# Pressure stall information (PSI) — available on RHEL 10
cat /proc/pressure/memory
```

---

## ✅ Resolution & Best Practices

### Fix 1 — Set appropriate memory limits with headroom

```yaml
# In docker-compose.yml
services:
  app:
    mem_limit: 512m          # Set realistic limit
    memswap_limit: 1g        # Allow some swap as buffer
    mem_reservation: 256m   # Soft limit for scheduling
```

### Fix 2 — Profile actual memory usage first

```bash
# Run without limits and profile
docker run --rm -it python:3.11-slim python3 -c "
import tracemalloc
tracemalloc.start()
# ... your app code ...
snapshot = tracemalloc.take_snapshot()
for stat in snapshot.statistics('lineno')[:10]:
    print(stat)
"
```

### Fix 3 — Configure restart policy with backoff

```yaml
services:
  app:
    restart: on-failure
    deploy:
      restart_policy:
        condition: on-failure
        delay: 5s
        max_attempts: 3
```

### Fix 4 — Add memory monitoring and alerting

```bash
# Set up a monitoring script on RHEL
sudo tee /usr/local/bin/oom-monitor.sh << 'EOF'
#!/bin/bash
journalctl -k -f | grep -i "oom\|killed process" | while read line; do
  echo "$(date): OOM EVENT: $line" >> /var/log/oom-events.log
  # Add alerting: send email, slack webhook, etc.
done
EOF
sudo chmod +x /usr/local/bin/oom-monitor.sh
```

### Fix 5 — Tune vm.overcommit settings on RHEL host

```bash
# Check current settings
sysctl vm.overcommit_memory
sysctl vm.overcommit_ratio

# For containers with predictable memory: disable overcommit
sudo sysctl -w vm.overcommit_memory=2
sudo sysctl -w vm.overcommit_ratio=80
# Persist in /etc/sysctl.d/99-memory.conf
```

---

## 📋 Key Commands Summary

| Command | Purpose |
|---------|---------|
| `docker inspect <name> \| grep OOMKilled` | Confirm OOM kill |
| `docker inspect <name> --format='{{.State.ExitCode}}'` | Check exit code (137=OOM) |
| `sudo dmesg \| grep -i oom` | Kernel OOM log |
| `sudo journalctl -k \| grep oom` | Systemd OOM journal |
| `docker stats` | Real-time memory usage |
| `cat /sys/fs/cgroup/.../memory.events` | cgroup OOM events (cgroup v2) |
| `cat /proc/pressure/memory` | Memory pressure (PSI) |

---

## 📚 Additional Context for RHEL 10

- RHEL 10 uses **cgroup v2** by default — memory accounting is more accurate
- Use `systemctl status memory.pressure` to see memory pressure events
- Consider using **Podman** instead of Docker on RHEL 10 (Red Hat's preferred runtime)
- With Podman: `podman stats`, `podman inspect` work identically
