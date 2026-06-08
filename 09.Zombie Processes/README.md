# Issue 09: Zombie Processes — PID 1 Not Reaping Child Processes

## 🔴 What Is This Issue?

Every Unix process that exits becomes a zombie (defunct) until its parent calls `wait()` to collect its exit status. In containers, PID 1 must act as an init system and reap orphaned child processes. If PID 1 is a shell script or application that doesn't handle `SIGCHLD` and call `wait()`, zombies accumulate. Eventually the PID table fills up, and the container (and possibly the host) can no longer create new processes.

---

## 🧪 How to Reproduce

```bash
# Start the zombie-factory container
docker compose up -d zombie-factory

# Wait 30 seconds then check for zombies
sleep 30

# Count zombie processes inside the container
docker exec zombie_factory ps aux | grep -c 'Z '
docker exec zombie_factory ps aux | grep '<defunct>'
```

---

## 🔍 Step-by-Step Debugging

### Step 1 — Check for zombie processes inside container

```bash
# List all processes including zombies (Z state)
docker exec zombie_factory ps aux
# Look for: Z in STAT column, "<defunct>" in COMMAND

# Count zombies
docker exec zombie_factory ps aux | awk '$8 == "Z"' | wc -l

# Alternative: /proc based check
docker exec zombie_factory bash -c "
  count=0
  for pid in /proc/[0-9]*/stat; do
    state=\$(awk '{print \$3}' \$pid 2>/dev/null)
    if [ \"\$state\" = 'Z' ]; then
      count=\$((count+1))
    fi
  done
  echo \"Zombie count: \$count\"
"
```

### Step 2 — Identify PID 1

```bash
# Check what PID 1 is
docker exec zombie_factory cat /proc/1/cmdline | tr '\0' ' '
docker exec zombie_factory ps -p 1 -o pid,ppid,cmd

# vs the fixed version
docker exec zombie_free cat /proc/1/cmdline | tr '\0' ' '
# tini or docker-init should appear here
```

### Step 3 — Check process tree

```bash
# Full process tree inside container
docker exec zombie_factory ps auxf

# Check parent-child relationships
docker exec zombie_factory pstree -p
```

### Step 4 — Monitor PID growth over time

```bash
# Watch PID count grow
watch -n2 "docker exec zombie_factory ps aux | wc -l"

# Check /proc PID entries
watch -n2 "ls /proc/$(docker inspect zombie_factory --format='{{.State.Pid}}')/fd | wc -l"
```

### Step 5 — Host-level zombie check

```bash
# Check for zombies across all containers on the host
ps aux | grep '<defunct>' | grep -v grep

# Check total zombies
ps aux | awk '$8 == "Z"' | wc -l

# PID table usage
cat /proc/sys/kernel/pid_max
ls /proc | grep -c '^[0-9]'
```

### Step 6 — Signal handling check

```bash
# Check if PID 1 handles SIGTERM properly
docker stop zombie_factory
# If container takes >10s to stop, PID 1 isn't handling SIGTERM
# Docker will send SIGKILL after 10s timeout
```

---

## ✅ Resolution & Best Practices

### Fix 1 — Use `init: true` in docker-compose (simplest)

```yaml
services:
  app:
    init: true    # Uses Docker's built-in tini
    command: ["python3", "app.py"]
```

### Fix 2 — Use tini explicitly in Dockerfile

```dockerfile
FROM python:3.11-slim

# Install tini
RUN apt-get update && apt-get install -y tini && rm -rf /var/lib/apt/lists/*

ENTRYPOINT ["/usr/bin/tini", "--"]
CMD ["python3", "app.py"]
```

### Fix 3 — Use dumb-init (Yelp's alternative)

```dockerfile
FROM python:3.11-slim
RUN pip install dumb-init
ENTRYPOINT ["dumb-init", "--"]
CMD ["python3", "app.py"]
```

### Fix 4 — Handle SIGCHLD in your application

```python
# Python: properly handle child reaping if your app spawns children
import signal
import os

def reap_children(signum, frame):
    while True:
        try:
            pid, status = os.waitpid(-1, os.WNOHANG)
            if pid == 0:
                break
        except ChildProcessError:
            break

signal.signal(signal.SIGCHLD, reap_children)
```

### Fix 5 — Use multiprocessing with proper cleanup

```python
# Python: use subprocess with proper cleanup
import subprocess

proc = subprocess.Popen(['command'])
proc.wait()   # Always wait for children!

# Or use context manager
with subprocess.Popen(['command']) as proc:
    proc.wait()
```

### Fix 6 — Increase PID limit as temporary workaround

```bash
# Container-level PID limit (not a fix, just buys time)
docker run --pids-limit 200 myapp

# In compose:
# pids_limit: 200
```

---

## 📋 Key Commands Summary

| Command | Purpose |
|---------|---------|
| `docker exec <c> ps aux \| grep '<defunct>'` | Find zombie processes |
| `docker exec <c> ps aux \| awk '$8=="Z"'` | List processes in Z state |
| `docker exec <c> cat /proc/1/cmdline` | Check PID 1 process |
| `docker exec <c> pstree -p` | Process tree view |
| `ps aux \| awk '$8=="Z"'` | Host-level zombie check |
| `docker stop --time 5 <c>` | Test SIGTERM handling |

---

## 📚 RHEL 10 Specific Notes

- On RHEL 10 with **systemd as PID 1** (in systemd-enabled containers), zombie reaping is handled automatically
- `podman run --init` works identically to `docker run --init`
- Podman can use `--pid=host` to share PID namespace — useful for debugging but insecure
- Red Hat Universal Base Image (UBI) containers often include proper init handling
