# Issue 13: Time/Clock Drift & Timezone Mismatch Inside Containers

## 🔴 What Is This Issue?

Containers share the host kernel's clock but can have different timezone configurations. Clock drift occurs when the host's hardware clock drifts from real time (especially in VMs). These issues cause:

- **JWT/OAuth token validation failures** (exp/nbf checks)
- **SSL certificate errors** (notBefore/notAfter validation)
- **Log timestamp confusion** (hard to correlate events)
- **Cron jobs firing at wrong times**
- **Database replication issues** (timestamp ordering)
- **Distributed systems failures** (Kafka, Elasticsearch, etc.)

---

## 🧪 How to Reproduce

```bash
docker compose up -d

# Compare timestamps across containers
docker exec app_no_tz date
docker exec app_with_tz date
docker exec app_host_tz date
docker exec clock_checker date

# Watch time output
docker compose logs -f
```

---

## 🔍 Step-by-Step Debugging

### Step 1 — Check time inside containers

```bash
# Check time in each container
for container in $(docker ps -q); do
  name=$(docker inspect $container --format='{{.Name}}')
  time=$(docker exec $container date 2>/dev/null)
  tz=$(docker exec $container bash -c 'echo $TZ' 2>/dev/null)
  echo "$name: $time (TZ=$tz)"
done

# Compare with host time
date
date -u    # UTC time
```

### Step 2 — Check timezone configuration

```bash
# Inside container
docker exec app_no_tz bash -c "
  echo 'TZ env: '\$TZ
  cat /etc/timezone 2>/dev/null || echo '/etc/timezone not found'
  ls -la /etc/localtime 2>/dev/null || echo '/etc/localtime not found'
  date
  date -u
"
```

### Step 3 — Check host NTP synchronization

```bash
# Check if host clock is synchronized
timedatectl status
# Look for: "System clock synchronized: yes"
# NTP service active: yes

# Check NTP daemon status on RHEL 10
sudo systemctl status chronyd
sudo chronyc tracking
sudo chronyc sources -v

# Check time offset
sudo chronyc tracking | grep "System time"
# Acceptable offset: < 0.1s (100ms)
# > 1s is a problem for distributed systems
```

### Step 4 — Measure clock drift

```bash
# Compare container time to NTP reference
docker exec clock_checker bash -c "
  # Container time
  CONTAINER=$(date -u +%s)
  # Get NTP time via HTTP (worldtimeapi.org)
  NTP_TIME=$(curl -s http://worldtimeapi.org/api/timezone/UTC 2>/dev/null | python3 -c 'import sys,json; d=json.load(sys.stdin); print(int(d[\"unixtime\"]))')
  echo 'Container epoch: '$CONTAINER
  echo 'NTP epoch:       '$NTP_TIME
  DIFF=$((CONTAINER - NTP_TIME))
  echo 'Drift seconds:   '$DIFF
"
```

### Step 5 — Check timezone database

```bash
# Is tzdata installed?
docker exec app_no_tz ls /usr/share/zoneinfo/ 2>/dev/null | head -5

# If missing, timezone handling will fail
docker exec app_no_tz python3 -c "
import datetime
try:
    import zoneinfo
    tz = zoneinfo.ZoneInfo('America/New_York')
    print('zoneinfo works:', datetime.datetime.now(tz))
except Exception as e:
    print('zoneinfo FAILED:', e)
"
```

### Step 6 — Check host clock sync on RHEL

```bash
# Detailed chrony info
sudo chronyc tracking
sudo chronyc sourcestats

# Check NTP servers being used
sudo chronyc sources
cat /etc/chrony.conf | grep -v "^#" | grep server

# Check hardware clock
sudo hwclock --show
# Compare with system clock
date
```

---

## ✅ Resolution & Best Practices

### Fix 1 — Always set TZ environment variable

```yaml
services:
  app:
    environment:
      TZ: "UTC"    # Use UTC in production containers (best practice)
      # Or match your region: America/New_York, Europe/London, Asia/Tokyo
```

### Fix 2 — Mount host timezone files

```yaml
services:
  app:
    environment:
      TZ: "America/New_York"
    volumes:
      - /etc/localtime:/etc/localtime:ro
      - /usr/share/zoneinfo:/usr/share/zoneinfo:ro
```

### Fix 3 — Install tzdata in Dockerfile

```dockerfile
FROM python:3.11-slim

# Install timezone data
RUN apt-get update && apt-get install -y tzdata && \
    rm -rf /var/lib/apt/lists/*

ENV TZ=UTC
```

### Fix 4 — Always use UTC internally, format for display

```python
# Python best practice: always work in UTC
from datetime import datetime, timezone

# Store/compare/calculate in UTC
now_utc = datetime.now(timezone.utc)
timestamp = now_utc.isoformat()

# Format for display based on user's timezone
from zoneinfo import ZoneInfo
user_tz = ZoneInfo("America/New_York")
display_time = now_utc.astimezone(user_tz)
```

### Fix 5 — Fix NTP on RHEL 10 host

```bash
# Enable and configure chrony
sudo systemctl enable --now chronyd

# Configure NTP servers
sudo tee /etc/chrony.conf << 'EOF'
pool 2.rhel.pool.ntp.org iburst
driftfile /var/lib/chrony/drift
makestep 1.0 3
rtcsync
EOF

sudo systemctl restart chronyd
sudo chronyc makestep   # Force immediate sync

# Verify
sudo chronyc tracking
timedatectl show | grep NTPSynchronized
```

### Fix 6 — Sync VM hardware clock

```bash
# For VMs: ensure VMware/VirtualBox time sync is enabled
# VMware: VMware Tools time sync
sudo vmware-toolsd --cmd "vmx.set_option synctime 1 0"

# Hyper-V: time sync service
ls /dev/ptp* 2>/dev/null    # PTP hardware clock

# Force hardware clock sync
sudo hwclock --systohc
```

---

## 📋 Key Commands Summary

| Command | Purpose |
|---------|---------|
| `timedatectl status` | Host time sync status |
| `sudo chronyc tracking` | NTP sync details |
| `sudo chronyc sources` | NTP servers being used |
| `docker exec <c> date` | Container time |
| `docker exec <c> bash -c 'echo $TZ'` | Container timezone |
| `sudo hwclock --show` | Hardware clock time |
| `sudo chronyc makestep` | Force NTP sync |

---

## 📚 RHEL 10 Specific Notes

- RHEL 10 uses **chronyd** (not ntpd) for time synchronization
- Check `/etc/chrony.conf` for NTP server configuration
- For VMware/cloud VMs: enable hypervisor clock sync as primary source
- `timedatectl set-timezone UTC` to set host timezone
- Podman containers: same timezone inheritance from host — same fixes apply
