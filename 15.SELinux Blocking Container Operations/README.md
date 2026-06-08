# Issue 15: SELinux Blocking Container Operations on RHEL 10

## 🔴 What Is This Issue?

SELinux (Security-Enhanced Linux) is **always enabled and enforcing by default** on RHEL 10. It adds mandatory access controls on top of standard Unix permissions. When a container tries to access resources with incorrect SELinux labels, the kernel blocks the access with an AVC (Access Vector Cache) denial. The container sees `Permission denied`, but the real cause is invisible — SELinux. This is extremely confusing because `ls -la` permissions look correct.

**Key symptom:** `Permission denied` error that goes away when you run `sudo setenforce 0` (DON'T do this in production!).

---

## 🧪 Pre-Setup

```bash
# Create test directories (RHEL host)
sudo mkdir -p /tmp/selinux-test /tmp/selinux-correct
sudo chmod 777 /tmp/selinux-test /tmp/selinux-correct
```

## 🧪 How to Reproduce

```bash
# On RHEL 10 with SELinux enforcing:
docker compose up -d app-bind-mount app-correct-selinux

# Compare: bind-mount without label (may fail) vs with :z (should work)
docker compose logs -f app-bind-mount
docker compose logs -f app-correct-selinux
```

---

## 🔍 Step-by-Step Debugging

### Step 1 — Check if SELinux is enabled and enforcing

```bash
# Check SELinux mode
getenforce
# Output: Enforcing | Permissive | Disabled

# Detailed status
sestatus
# Look for: SELinux status, SELinuxfs mount, Current mode, Policy type

# RHEL 10 always ships with SELinux enforcing
sudo cat /etc/selinux/config
```

### Step 2 — Check for SELinux AVC denials

```bash
# Recent denials (last hour)
sudo ausearch -m avc -ts recent

# Specific denials for containers
sudo ausearch -m avc -ts recent | grep container

# Continuous monitoring
sudo tail -f /var/log/audit/audit.log | grep "avc:.*denied"

# Human-readable format
sudo ausearch -m avc -ts recent | audit2why

# Check journal for SELinux messages
sudo journalctl | grep -i "selinux\|avc\|denied" | tail -20
```

### Step 3 — Check SELinux context of files and processes

```bash
# File contexts (ls -Z shows SELinux labels)
ls -laZ /tmp/selinux-test
ls -laZ /tmp/selinux-correct
# Container needs: system_u:object_r:container_file_t:s0

# Process contexts
ps auxZ | grep docker
ps auxZ | grep python

# Check container process context
docker exec app_bind_mount bash -c "cat /proc/1/attr/current"
# Should show: system_u:system_r:container_t:s0:c123,c456
```

### Step 4 — Identify the correct security context

```bash
# What context does the container process have?
sudo ausearch -m avc -ts recent | python3 -c "
import sys, re
for line in sys.stdin:
    if 'denied' in line:
        # Extract scontext (source) and tcontext (target)
        scontext = re.search(r'scontext=(\S+)', line)
        tcontext = re.search(r'tcontext=(\S+)', line)
        tclass = re.search(r'tclass=(\S+)', line)
        perms = re.search(r'\{([^}]+)\}', line)
        if scontext:
            print(f'SOURCE (container): {scontext.group(1)}')
            print(f'TARGET (resource):  {tcontext.group(1) if tcontext else \"??\"}')
            print(f'CLASS: {tclass.group(1) if tclass else \"??\"}')
            print(f'DENIED: {perms.group(1) if perms else \"??\"}')
            print('---')
"
```

### Step 5 — Understand the denial

```bash
# audit2why explains denials in plain English
sudo ausearch -m avc -ts recent | audit2why

# Example output:
# Was caused by:
#   Missing type enforcement (TE) allow rule.
#   You can use audit2allow to generate a loadable module to allow this access.
```

### Step 6 — Check container SELinux labels on Docker objects

```bash
# Check Docker containers' SELinux label
docker inspect app_bind_mount | python3 -c "
import json, sys
data = json.load(sys.stdin)
hc = data[0]['HostConfig']
print('SecurityOpt:', hc.get('SecurityOpt', []))
# Look for: label:type:..., label:level:...
"

# Check if Docker has SELinux enabled
docker info | grep -i selinux
```

---

## ✅ Resolution & Best Practices

### Fix 1 — Use :z or :Z volume labels (MOST IMPORTANT)

```yaml
services:
  app:
    volumes:
      - /host/path:/container/path:z    # :z = shared (multiple containers)
      - /host/path:/container/path:Z    # :Z = private (single container only)
```

```bash
# :z effect: sets label to container_file_t (shared)
# :Z effect: sets label to container_file_t with unique MCS level
ls -laZ /host/path    # Verify label changed
```

### Fix 2 — Set context manually with chcon

```bash
# Set container_file_t context on directory
sudo chcon -Rt container_file_t /tmp/selinux-test

# Or use semanage for persistent context (survives relabeling)
sudo semanage fcontext -a -t container_file_t "/tmp/selinux-test(/.*)?"
sudo restorecon -Rv /tmp/selinux-test
```

### Fix 3 — Generate custom SELinux policy

```bash
# Record denials for your workload (permissive mode for specific type)
sudo semanage permissive -a container_t    # Make container domain permissive

# Run your container, trigger all paths
# Then generate policy from denials
sudo ausearch -m avc -ts recent | audit2allow -M mycontainerpolicy
sudo semodule -i mycontainerpolicy.pp
sudo semanage permissive -d container_t    # Re-enable enforcement
```

### Fix 4 — Use security options in compose

```yaml
services:
  app:
    security_opt:
      - label:type:container_t    # Standard container type
      # - label:disable           # DANGEROUS: disables SELinux for container
```

### Fix 5 — Use udica to generate per-container policies

```bash
# Install udica (RHEL 10 tool for container SELinux policies)
sudo dnf install -y udica

# Run container, generate policy from its profile
docker inspect app_bind_mount > container.json
sudo udica -j container.json myapp_policy

# Load the generated policy
sudo semodule -i myapp_policy.cil /usr/share/udica/templates/*.cil

# Run with the new policy
docker run --security-opt label:type:myapp_policy_t myapp
```

### Fix 6 — Booleans for common container scenarios

```bash
# List SELinux booleans related to containers
sudo getsebool -a | grep container

# Common useful booleans:
# Allow containers to connect to any TCP port
sudo setsebool -P container_connect_any 1

# Allow containers to use NFS mounts
sudo setsebool -P virt_use_nfs 1

# Allow containers to read/write all non-security files
sudo setsebool -P virt_sandbox_use_all_caps 1
```

---

## 📋 Key Commands Summary

| Command | Purpose |
|---------|---------|
| `getenforce` | Check SELinux mode |
| `sestatus` | Full SELinux status |
| `sudo ausearch -m avc -ts recent` | Recent AVC denials |
| `sudo ausearch -m avc -ts recent \| audit2why` | Explain denials |
| `sudo ausearch -m avc -ts recent \| audit2allow -M mypol` | Generate policy |
| `ls -laZ /path` | Show SELinux file context |
| `sudo chcon -Rt container_file_t /path` | Set container label |
| `sudo semanage fcontext -a -t container_file_t "/path(/.*)?"` | Persistent label |
| `sudo restorecon -Rv /path` | Apply semanage contexts |
| `sudo getsebool -a \| grep container` | Container SELinux booleans |
| `sudo udica` | Generate container-specific policy |

---

## 📚 RHEL 10 Specific Notes

- **NEVER disable SELinux** in production: `setenforce 0` is a security disaster
- Use `sudo semanage permissive -a container_t` to debug without disabling SELinux entirely
- **udica** is Red Hat's tool specifically for container SELinux policies — prefer it over manual audit2allow
- **Podman** on RHEL 10 handles SELinux labels automatically for named volumes but not bind mounts
- `podman run -v /host:/container:Z` — same `:z`/`:Z` syntax as Docker
- Check Red Hat's container security guide: `dnf info container-selinux`
