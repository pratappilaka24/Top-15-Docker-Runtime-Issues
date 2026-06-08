# Issue 05: Volume Permission Denied — Container Cannot Write to Mounted Volume

## 🔴 What Is This Issue?

Containers fail with `Permission denied` when accessing bind-mounted directories. On RHEL 10, this is almost always caused by:
1. **SELinux label mismatch** — host directory has wrong security context
2. **UID/GID mismatch** — container process user doesn't match host directory owner
3. **Host directory permissions** — too restrictive (e.g., mode 700)

This is the #1 volume issue on RHEL/Fedora systems due to SELinux enforcement.

---

## 🧪 Pre-Setup (Required Before Starting)

```bash
# Create test directories as root (simulating the problem)
sudo mkdir -p /tmp/nginx-data-nolabel /tmp/app-data-root
sudo chmod 755 /tmp/nginx-data-nolabel
sudo chmod 700 /tmp/app-data-root   # Too restrictive
echo "<h1>Hello</h1>" | sudo tee /tmp/nginx-data-nolabel/index.html
```

## 🧪 How to Reproduce

```bash
docker compose up -d

# Check logs for permission errors
docker compose logs app-uid-mismatch
docker compose logs app-selinux-issue
```

---

## 🔍 Step-by-Step Debugging

### Step 1 — Check the exact error

```bash
docker compose logs app-uid-mismatch
docker compose logs app-selinux-issue
# Look for: "Permission denied", "Operation not permitted"
```

### Step 2 — Check container user vs host directory ownership

```bash
# What user is the container running as?
docker exec app_uid_mismatch id
docker exec app_uid_mismatch whoami

# What is the ownership of the mounted directory?
ls -la /tmp/app-data-root
# If owned by root (uid 0) and container runs as uid 1001 -> MISMATCH

# Check inside the container
docker exec app_uid_mismatch ls -la /data
```

### Step 3 — Check SELinux labels (critical on RHEL 10)

```bash
# Check SELinux context of host directory
ls -laZ /tmp/nginx-data-nolabel
ls -laZ /tmp/app-data-root
# Look for context like: system_u:object_r:tmp_t:s0
# Containers need: system_u:object_r:container_file_t:s0

# Check if SELinux is enforcing
sudo getenforce
# If "Enforcing" — SELinux denials are blocking access

# Check recent SELinux denials
sudo ausearch -m avc -ts recent | grep container
sudo ausearch -m avc -ts recent | grep denied

# Or check audit log
sudo tail -50 /var/log/audit/audit.log | grep denied
```

### Step 4 — Check directory permissions

```bash
# Check octal permissions
stat /tmp/app-data-root
# Look for: Uid, Gid, Access (permissions)

# Inside container
docker exec app_uid_mismatch stat /data
```

### Step 5 — Try to reproduce manually

```bash
# Switch to uid 1001 on host and try to write
sudo -u "#1001" touch /tmp/app-data-root/test.txt
# If this fails, same failure in container
```

### Step 6 — Verify SELinux is the cause

```bash
# Temporarily set directory to permissive SELinux context
sudo setenforce 0   # Set SELinux to permissive (TEST ONLY)
docker restart app_selinux_issue
docker logs app_selinux_issue
# If it works now, SELinux was the cause
sudo setenforce 1   # Re-enable enforcing mode!
```

---

## ✅ Resolution & Best Practices

### Fix 1 — Add SELinux volume labels (RHEL/RHEL 10 CRITICAL)

```yaml
services:
  app:
    volumes:
      # :z — shared label (multiple containers can access)
      - /host/path:/container/path:z

      # :Z — private label (only this container)
      - /host/path:/container/path:Z
```

```bash
# Or set label manually on host
sudo chcon -Rt container_file_t /tmp/nginx-data-nolabel
```

### Fix 2 — Fix UID/GID mismatch

```bash
# Option A: Change host directory ownership to match container user
sudo chown -R 1001:1001 /tmp/app-data-root

# Option B: Create directory with correct permissions before mounting
mkdir -p /opt/app-data
chown 1001:1001 /opt/app-data
chmod 755 /opt/app-data
```

### Fix 3 — Use init containers to fix permissions

```yaml
services:
  # Fix permissions before main app starts
  permission-fix:
    image: debian:12-slim
    user: "0:0"   # Run as root
    volumes:
      - /tmp/app-data-root:/data
    command: ["chown", "-R", "1001:1001", "/data"]

  app:
    depends_on:
      permission-fix:
        condition: service_completed_successfully
    user: "1001:1001"
    volumes:
      - /tmp/app-data-root:/data
```

### Fix 4 — Use named volumes (avoids SELinux issues)

```yaml
volumes:
  app-data:    # Docker manages permissions automatically

services:
  app:
    volumes:
      - app-data:/data   # No SELinux issues
```

### Fix 5 — Configure SELinux policy properly

```bash
# Generate SELinux policy from audit denials (production approach)
sudo ausearch -m avc -ts recent | audit2why
sudo ausearch -m avc -ts recent | audit2allow -M mycontainerpolicy
sudo semodule -i mycontainerpolicy.pp
```

---

## 📋 Key Commands Summary

| Command | Purpose |
|---------|---------|
| `ls -laZ /path` | Show SELinux context of files |
| `sudo getenforce` | Check SELinux mode |
| `sudo ausearch -m avc -ts recent` | Show SELinux denials |
| `sudo chcon -Rt container_file_t /path` | Set container SELinux context |
| `docker exec <c> id` | Check container user/group |
| `stat /path` | Check ownership and permissions |
| `audit2allow` | Generate SELinux policy from denials |

---

## 📚 RHEL 10 Specific Notes

- **SELinux is always enforcing by default** on RHEL — `:z`/`:Z` volume labels are mandatory for bind mounts
- Use `sudo semanage fcontext` for persistent SELinux context rules
- **Podman rootless** avoids many of these issues via user namespace mapping
- `podman unshare chown 1001:1001 /path` for rootless volume ownership fixes
