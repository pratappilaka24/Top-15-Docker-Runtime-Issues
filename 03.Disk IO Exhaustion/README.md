# Issue 03: Disk I/O Exhaustion — Container Saturating Storage

## 🔴 What Is This Issue?

A container performing unbounded disk writes (log flooding, bulk data processing, database dumps) can saturate the storage subsystem, causing **I/O wait to spike across the entire host**. Other containers and host processes become slow or unresponsive. This is a classic "noisy neighbor" problem in shared production environments.

---

## 🧪 How to Reproduce

```bash
# Start both containers
docker compose up -d

# Watch normal-app latency increase as io-hog saturates disk
docker compose logs -f normal-app

# Watch disk I/O on host
iostat -x 1
```

---

## 🔍 Step-by-Step Debugging

### Step 1 — Identify which container is causing I/O

```bash
# Check I/O per container in real time
docker stats

# Check blkio stats per container (cgroup v2)
for CGROUP in /sys/fs/cgroup/system.slice/docker-*.scope; do
  NAME=$(basename $CGROUP)
  IO=$(cat ${CGROUP}/io.stat 2>/dev/null | head -1)
  echo "${NAME}: ${IO}"
done
```

### Step 2 — Host-level I/O analysis with iostat

```bash
# Install sysstat if needed
sudo dnf install -y sysstat

# Extended I/O stats every second
iostat -x 1 10

# Key fields to watch:
# %util — disk utilization (>80% = saturated)
# await — average wait time for I/O (ms)
# r/s, w/s — reads/writes per second
# rkB/s, wkB/s — throughput
```

### Step 3 — Find the I/O offending process with iotop

```bash
# Install iotop
sudo dnf install -y iotop

# Real-time I/O per process
sudo iotop -o -d 1

# Or use pidstat for I/O
sudo pidstat -d 1 5
```

### Step 4 — Check cgroup v2 I/O stats

```bash
CONTAINER_ID=$(docker inspect io_hog --format='{{.Id}}')
CGROUP=/sys/fs/cgroup/system.slice/docker-${CONTAINER_ID}.scope

# I/O bytes read/written per device
cat ${CGROUP}/io.stat
# Format: MAJ:MIN rbytes=X wbytes=Y rios=X wios=Y ...

# I/O pressure
cat ${CGROUP}/io.pressure
# Look for: full avg10, avg60, avg300 > 0 = I/O stall
```

### Step 5 — Check system-wide I/O pressure (PSI)

```bash
# PSI (Pressure Stall Information) — RHEL 10
cat /proc/pressure/io
# avg10, avg60, avg300 > 10% indicates I/O bottleneck

# Full pressure = ALL tasks waiting for I/O (critical!)
```

### Step 6 — Check disk queue depth

```bash
# For device sda or nvme0n1
cat /sys/block/sda/queue/nr_requests     # queue depth
cat /sys/block/sda/stat                  # full device stats

# Using dstat (comprehensive view)
sudo dnf install -y dstat
dstat -d --disk-util 1
```

### Step 7 — Identify large writes in container

```bash
docker exec io_hog bash -c "ls -lh /data/"
docker exec io_hog bash -c "df -h"

# Find large files
docker exec io_hog find / -size +100M 2>/dev/null
```

---

## ✅ Resolution & Best Practices

### Fix 1 — Apply blkio throttle limits

```yaml
services:
  io-hog:
    blkio_config:
      weight: 300                           # Low priority (default 500)
      device_read_bps:
        - path: /dev/sda
          rate: '10mb'                      # Max 10 MB/s reads
      device_write_bps:
        - path: /dev/sda
          rate: '10mb'                      # Max 10 MB/s writes
      device_read_iops:
        - path: /dev/sda
          rate: 100                         # Max 100 IOPS reads
      device_write_iops:
        - path: /dev/sda
          rate: 100                         # Max 100 IOPS writes
```

### Fix 2 — Use tmpfs for ephemeral writes

```yaml
services:
  app:
    tmpfs:
      - /tmp:size=512m,mode=1777
      - /var/log/app:size=100m
```

### Fix 3 — Enable log rotation to prevent log flooding

```yaml
services:
  app:
    logging:
      driver: "json-file"
      options:
        max-size: "50m"
        max-file: "5"
```

### Fix 4 — Use async writes where possible

```bash
# In app config, use write buffers
# For databases: set sync_commit=off (Postgres) or innodb_flush_log_at_trx_commit=2
# For logging: use buffered async logging frameworks
```

### Fix 5 — Separate storage volumes for different workloads

```yaml
volumes:
  app-data:
    driver: local
    driver_opts:
      type: 'none'
      device: '/mnt/fast-ssd'   # Put hot data on fast storage
      o: 'bind'
  log-data:
    driver: local
    driver_opts:
      type: 'none'
      device: '/mnt/slow-hdd'   # Logs can go to slow storage
      o: 'bind'
```

---

## 📋 Key Commands Summary

| Command | Purpose |
|---------|---------|
| `iostat -x 1` | Disk I/O saturation monitoring |
| `sudo iotop -o` | Per-process I/O usage |
| `sudo pidstat -d 1` | I/O stats per process |
| `cat /proc/pressure/io` | System-wide I/O pressure (PSI) |
| `cat /sys/fs/cgroup/.../io.stat` | Per-container I/O bytes |
| `docker stats` | Container I/O overview |
| `dstat -d 1` | Combined disk stats |

---

## 📚 RHEL 10 Specific Notes

- Use `systemd-cgtop -d 1` to see cgroup I/O usage tree
- **Podman** uses same cgroup v2 I/O controls
- Consider **LVM thin provisioning** for container volumes for better I/O isolation
- `tuned-adm profile latency-performance` reduces I/O latency on RHEL hosts
