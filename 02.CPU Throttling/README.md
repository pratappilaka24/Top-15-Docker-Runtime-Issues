# Issue 02: CPU Throttling — Container Starved of CPU Causing Latency Spikes

## 🔴 What Is This Issue?

CPU throttling occurs when a container's CPU usage exceeds its assigned quota (set via `cpus` or `cpu_period`/`cpu_quota`). The Linux CFS (Completely Fair Scheduler) throttles the container, causing tasks to queue up. In production this appears as **sudden latency spikes**, **slow API responses**, or **timeouts** even when the host has plenty of idle CPU.

---

## 🧪 How to Reproduce

```bash
# Start both containers (throttled vs unlimited)
docker compose up -d

# Watch the difference in iteration speed
docker compose logs -f cpu-throttled-app &
docker compose logs -f cpu-unlimited-app &
```

---

## 🔍 Step-by-Step Debugging

### Step 1 — Check container CPU stats

```bash
# Real-time CPU usage
docker stats cpu_throttled_app cpu_unlimited_app

# Single snapshot
docker stats --no-stream
```

### Step 2 — Inspect CPU limits

```bash
docker inspect cpu_throttled_app | grep -A10 '"HostConfig"' | grep -i cpu
# Look for: CpuQuota, CpuPeriod, CpuShares, NanoCpus
```

### Step 3 — Check throttling via cgroup v2 (RHEL 10)

```bash
CONTAINER_ID=$(docker inspect cpu_throttled_app --format='{{.Id}}')
CGROUP_PATH="/sys/fs/cgroup/system.slice/docker-${CONTAINER_ID}.scope"

# Check CPU max (quota/period)
cat ${CGROUP_PATH}/cpu.max
# Format: quota period — e.g., "10000 100000" = 10% of 1 CPU

# Check throttle statistics
cat ${CGROUP_PATH}/cpu.stat
# Look for: throttled_usec — high values = severe throttling
# nr_throttled — number of throttle events
```

### Step 4 — Measure throttling percentage

```bash
# Read cpu.stat periodically and calculate throttle ratio
CONTAINER_ID=$(docker inspect cpu_throttled_app --format='{{.Id}}')
CGROUP=/sys/fs/cgroup/system.slice/docker-${CONTAINER_ID}.scope/cpu.stat

# Sample 1
THROTTLED_1=$(grep throttled_usec ${CGROUP} | awk '{print $2}')
USAGE_1=$(grep usage_usec ${CGROUP} | awk '{print $2}')
sleep 5
# Sample 2
THROTTLED_2=$(grep throttled_usec ${CGROUP} | awk '{print $2}')
USAGE_2=$(grep usage_usec ${CGROUP} | awk '{print $2}')

THROTTLE_DELTA=$((THROTTLED_2 - THROTTLED_1))
USAGE_DELTA=$((USAGE_2 - USAGE_1))
echo "Throttled usec in last 5s: ${THROTTLE_DELTA}"
echo "CPU usage usec in last 5s: ${USAGE_DELTA}"
```

### Step 5 — Use perf/top to identify CPU pressure

```bash
# Check host CPU usage
top -b -n1 | head -20

# Check per-process CPU within container
docker exec cpu_throttled_app top -b -n1

# Use pidstat for per-thread stats
sudo pidstat -u 1 5

# Check run queue length (load average context)
uptime
# Load > number of CPUs indicates saturation
```

### Step 6 — Check with ps aux for CPU-bound processes

```bash
docker exec cpu_throttled_app ps aux --sort=-%cpu | head -10
```

### Step 7 — Use mpstat on the RHEL host

```bash
# Install if needed
sudo dnf install -y sysstat

# CPU utilization per core
mpstat -P ALL 1 5

# Check for %iowait, %steal (if VM)
# High %steal means the hypervisor is throttling your VM
```

---

## ✅ Resolution & Best Practices

### Fix 1 — Increase CPU allocation

```yaml
services:
  app:
    cpus: "2.0"          # Allow up to 2 full CPUs
    cpu_shares: 1024     # Normal priority
```

### Fix 2 — Profile actual CPU needs first

```bash
# Run without limits and measure
docker run --rm python:3.11-slim python3 -c "
import time, math
start = time.time()
result = sum(math.sqrt(i) for i in range(100000))
print(f'Time: {time.time()-start:.3f}s')
"

# Then set limit with 20-30% headroom above observed peak
```

### Fix 3 — Use CPU pinning for latency-sensitive apps

```yaml
services:
  app:
    cpuset: "0,1"        # Pin to CPU cores 0 and 1 — reduces context switches
    cpus: "2.0"
```

### Fix 4 — Adjust cpu_period for smoother scheduling

```bash
# Longer period = less granular throttling, smoother operation
# Default period = 100ms (100000 microseconds)
# Increase period and quota proportionally

docker run --cpu-period=500000 --cpu-quota=100000 ...
# = 20% of 1 CPU over 500ms windows instead of 100ms
```

### Fix 5 — Monitor throttling in production

```bash
# Script to alert on high throttling
sudo tee /usr/local/bin/cpu-throttle-monitor.sh << 'EOF'
#!/bin/bash
for CGROUP in /sys/fs/cgroup/system.slice/docker-*.scope; do
  THROTTLED=$(grep throttled_usec ${CGROUP}/cpu.stat 2>/dev/null | awk '{print $2}')
  CONTAINER=$(basename ${CGROUP})
  if [ -n "$THROTTLED" ] && [ "$THROTTLED" -gt 1000000 ]; then
    echo "WARNING: Container ${CONTAINER} throttled ${THROTTLED} usec"
  fi
done
EOF
chmod +x /usr/local/bin/cpu-throttle-monitor.sh
```

---

## 📋 Key Commands Summary

| Command | Purpose |
|---------|---------|
| `docker stats` | Real-time CPU % per container |
| `docker inspect <c> \| grep -i cpu` | Check CPU limits |
| `cat /sys/fs/cgroup/.../cpu.stat` | Throttle statistics (cgroup v2) |
| `cat /sys/fs/cgroup/.../cpu.max` | CPU quota/period |
| `mpstat -P ALL 1` | Per-core CPU on host |
| `uptime` | Load average vs CPU count |

---

## 📚 Additional Context for RHEL 10

- RHEL 10 uses **cgroup v2** — `cpu.stat` shows `throttled_usec` directly
- Use `systemd-cgtop` to see cgroup CPU usage: `sudo systemd-cgtop -d 1`
- **Podman** on RHEL 10: `podman stats` and `--cpus` flag work identically
- Consider **tuned profiles**: `sudo tuned-adm profile throughput-performance`
