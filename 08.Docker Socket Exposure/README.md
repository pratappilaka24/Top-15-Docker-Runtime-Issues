# Issue 08: Docker Socket Exposure — Critical Container Security Vulnerability

## 🔴 What Is This Issue?

Mounting `/var/run/docker.sock` into a container gives that container **full, unrestricted root-level access to the host**. Any process in the container can start new containers, mount host directories, execute commands as root on the host, and escape the container entirely. This is one of the most severe container security misconfigurations in production.

**Common places this appears:** Portainer, Jenkins CI agents, Watchtower, monitoring tools, custom deployment scripts.

---

## 🧪 How to Reproduce

```bash
docker compose up -d socket-exposed-app

# Observe how the container can control the host
docker logs socket_exposed_app

# Enter the container and demonstrate full host access
docker exec -it socket_exposed_app sh
```

Inside the container:
```bash
# List host containers
docker ps

# Mount host root filesystem via a new container!
docker run --rm -v /:/hostfs alpine ls /hostfs/etc/shadow
# This reads /etc/shadow from the HOST as root!

# Execute commands as root on the host
docker run --rm --privileged --pid=host alpine nsenter -t 1 -m -u -i -n sh
# This opens a root shell in the HOST's PID namespace!
```

---

## 🔍 Step-by-Step Debugging

### Step 1 — Audit all containers mounting the Docker socket

```bash
# Find all containers with socket mount
docker inspect $(docker ps -q) --format='{{.Name}}: {{json .Mounts}}' | \
  python3 -c "
import sys, json
for line in sys.stdin:
    name, mounts_json = line.split(': ', 1)
    mounts = json.loads(mounts_json)
    for m in mounts:
        if 'docker.sock' in str(m.get('Source', '')):
            print(f'⚠️  SOCKET EXPOSED: {name}')
            print(f'   Source: {m[\"Source\"]}')
            print(f'   Mode: {m.get(\"Mode\", \"rw\")}')
"
```

### Step 2 — Check socket permissions on host

```bash
# Check socket ownership and permissions
ls -la /var/run/docker.sock
stat /var/run/docker.sock
# Should show: srw-rw---- root docker (or similar)

# Who is in the docker group?
getent group docker
# Members of docker group have root equivalent access!
```

### Step 3 — Audit docker group membership

```bash
# List all users in docker group
getent group docker | cut -d: -f4

# Check if service accounts have docker group
for user in $(getent group docker | cut -d: -f4 | tr ',' ' '); do
  echo "Docker group member: $user ($(id $user 2>/dev/null))"
done
```

### Step 4 — Check for socket exposure in images

```bash
# Inspect images for socket references in Dockerfile (if you have access)
# Check running containers' security profile
docker inspect socket_exposed_app | python3 -c "
import json, sys
data = json.load(sys.stdin)
hc = data[0]['HostConfig']
print('Privileged:', hc.get('Privileged'))
print('Mounts:', [m['Source'] for m in data[0]['Mounts']])
print('Capabilities:', hc.get('CapAdd'))
print('SecurityOpt:', hc.get('SecurityOpt'))
"
```

### Step 5 — Check SELinux/AppArmor on socket

```bash
# Check SELinux context of Docker socket
ls -laZ /var/run/docker.sock

# Check if SELinux is protecting it
sudo ausearch -m avc -ts recent | grep docker.sock
```

### Step 6 — Scan for other security issues

```bash
# Check for containers running as root
docker inspect $(docker ps -q) --format='{{.Name}}: User={{.Config.User}}' | grep "User=$"

# Check for privileged containers
docker inspect $(docker ps -q) --format='{{.Name}}: Privileged={{.HostConfig.Privileged}}'

# Check for containers with all capabilities
docker inspect $(docker ps -q) --format='{{.Name}}: CapAdd={{.HostConfig.CapAdd}}'
```

---

## ✅ Resolution & Best Practices

### Fix 1 — Remove socket mount entirely (best option)

```yaml
# Remove the socket volume completely
services:
  app:
    volumes:
      # - /var/run/docker.sock:/var/run/docker.sock  # REMOVED
      - ./app-data:/data
```

### Fix 2 — Use read-only socket with specific tooling

```yaml
# If read access is required (e.g., monitoring)
services:
  monitoring:
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro  # Read-only
```

### Fix 3 — Use Docker-in-Docker for CI/CD

```yaml
services:
  ci-runner:
    image: docker:24-dind
    privileged: true    # Only for DinD
    environment:
      DOCKER_TLS_CERTDIR: /certs
    volumes:
      - ci-dind-certs:/certs/ca
```

### Fix 4 — Use a Docker API proxy (Tecnativa/docker-socket-proxy)

```yaml
services:
  # Proxy that limits which Docker API calls are allowed
  socket-proxy:
    image: tecnativa/docker-socket-proxy
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
    environment:
      CONTAINERS: 1    # Allow listing containers only
      NETWORKS: 0      # Deny network operations
      VOLUMES: 0       # Deny volume operations
      IMAGES: 0        # Deny image operations
      POST: 0          # Deny all write operations
    networks:
      - socket-proxy-net

  app:
    environment:
      DOCKER_HOST: tcp://socket-proxy:2375  # Use proxy, not direct socket
    networks:
      - socket-proxy-net
```

### Fix 5 — Audit and remove from docker group

```bash
# Remove unnecessary users from docker group
sudo gpasswd -d username docker

# For service accounts: use specific permissions instead
sudo setfacl -m u:serviceaccount:rw /var/run/docker.sock
```

### Fix 6 — Use rootless Docker/Podman

```bash
# Rootless Docker: socket is in user space, no host root access
dockerd-rootless-setuptool.sh install

# Rootless Podman (preferred on RHEL 10)
# Podman is rootless by default — no daemon, no socket issue
podman run myapp
```

---

## 📋 Key Commands Summary

| Command | Purpose |
|---------|---------|
| `ls -la /var/run/docker.sock` | Socket permissions |
| `getent group docker` | Docker group members |
| `docker inspect <c> --format='{{json .Mounts}}'` | Check mounts |
| `docker inspect <c> --format='{{.HostConfig.Privileged}}'` | Privileged check |
| `docker run tecnativa/docker-socket-proxy` | Secure API proxy |

---

## 📚 RHEL 10 Specific Notes

- **Podman** is preferred on RHEL 10 — it's rootless by default, no daemon socket required
- `podman generate systemd` creates proper systemd units without socket exposure
- Use `podman` instead of `docker` whenever possible on RHEL systems
- Red Hat's **container security operator** can enforce no-socket policies in OpenShift
