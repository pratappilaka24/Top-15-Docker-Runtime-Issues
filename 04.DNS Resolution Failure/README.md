# Issue 04: DNS Resolution Failure Inside Containers

## 🔴 What Is This Issue?

Containers fail to resolve hostnames — either external domains (e.g., `google.com`) or internal service names (e.g., `db`, `redis`). This causes connection errors, timeouts, and application failures. Common causes include: wrong DNS server configured, `/etc/resolv.conf` issues, broken Docker network DNS, SELinux/firewall blocking DNS traffic, or systemd-resolved conflicts.

---

## 🧪 How to Reproduce

```bash
# Start all services
docker compose up -d

# Compare broken vs working DNS
docker compose logs -f app-broken-dns &
docker compose logs -f app-working-dns &
```

---

## 🔍 Step-by-Step Debugging

### Step 1 — Test DNS resolution inside the container

```bash
# Enter the broken container
docker exec -it app_broken_dns bash

# Inside the container:
cat /etc/resolv.conf          # Check configured nameservers
nslookup google.com           # Test external resolution
nslookup db                   # Test inter-container resolution
dig google.com                # Detailed DNS query info
ping -c 3 google.com          # Test connectivity
```

### Step 2 — Install DNS tools if not present

```bash
# Inside container
apt-get update && apt-get install -y dnsutils iputils-ping curl

# Or on minimal image:
cat /etc/resolv.conf
python3 -c "import socket; print(socket.gethostbyname('google.com'))"
```

### Step 3 — Check Docker embedded DNS

```bash
# Docker's internal DNS runs on 127.0.0.11
docker exec app_broken_dns cat /etc/resolv.conf
# Should show: nameserver 127.0.0.11 (Docker's embedded DNS)
# If it shows something else, DNS is misconfigured

# Test Docker DNS directly
docker exec app_broken_dns nslookup db 127.0.0.11
```

### Step 4 — Check host DNS configuration

```bash
# Host resolv.conf
cat /etc/resolv.conf

# Check systemd-resolved status (RHEL 10 often uses this)
sudo systemctl status systemd-resolved
resolvectl status

# Check what DNS is being used
resolvectl query google.com
```

### Step 5 — Test DNS port connectivity

```bash
# Check if UDP/TCP port 53 is reachable to configured nameserver
docker exec app_broken_dns bash -c "
  cat /etc/resolv.conf
  timeout 3 bash -c 'echo > /dev/udp/192.0.2.1/53' && echo 'DNS port reachable' || echo 'DNS port UNREACHABLE'
"

# On host, check firewall rules
sudo firewall-cmd --list-all
sudo iptables -L -n | grep -i dns
sudo iptables -L -n | grep "port 53"
```

### Step 6 — Check Docker daemon DNS settings

```bash
# Check Docker daemon config
sudo cat /etc/docker/daemon.json
# Look for: "dns": [...] setting

# Check Docker networks
docker network inspect app-net
# Look for "Options": {"com.docker.network.bridge.enable_icc": "true"}
```

### Step 7 — Network namespace debugging

```bash
# Get container PID
PID=$(docker inspect app_broken_dns --format='{{.State.Pid}}')

# Enter network namespace
sudo nsenter -t $PID -n -- ss -ulnp | grep 53
sudo nsenter -t $PID -n -- ip route
sudo nsenter -t $PID -n -- cat /etc/resolv.conf
```

### Step 8 — Check SELinux impact on DNS

```bash
# Check SELinux status
sudo getenforce
sudo sestatus

# Check SELinux denials related to network
sudo ausearch -m avc -ts recent | grep dns
sudo ausearch -m avc -ts recent | grep network

# Check audit log
sudo journalctl -u auditd | grep denied | grep 53
```

---

## ✅ Resolution & Best Practices

### Fix 1 — Use Docker's default DNS (127.0.0.11)

```yaml
# Don't override DNS unless necessary
services:
  app:
    # Remove custom dns: entries to use Docker's embedded DNS
    networks:
      - app-net
```

### Fix 2 — Configure custom DNS correctly

```yaml
services:
  app:
    dns:
      - 8.8.8.8      # Primary
      - 1.1.1.1      # Secondary
    dns_search:
      - svc.cluster.local   # For Kubernetes-like environments
```

### Fix 3 — Fix Docker daemon DNS globally

```bash
sudo tee /etc/docker/daemon.json << 'EOF'
{
  "dns": ["8.8.8.8", "8.8.4.4"],
  "dns-search": ["internal.company.com"]
}
EOF
sudo systemctl restart docker
```

### Fix 4 — Fix systemd-resolved conflict on RHEL 10

```bash
# RHEL 10 may use systemd-resolved which creates a stub listener
# Docker sometimes conflicts with this

# Option A: Point Docker to actual upstream DNS
sudo resolvectl dns eth0  # Check DNS servers on your interface

# Option B: Disable stub listener
sudo sed -i 's/#DNSStubListener=yes/DNSStubListener=no/' /etc/systemd/resolved.conf
sudo systemctl restart systemd-resolved
sudo systemctl restart docker
```

### Fix 5 — Fix firewall rules blocking DNS

```bash
# Allow DNS from Docker networks
sudo firewall-cmd --permanent --zone=docker --add-service=dns
sudo firewall-cmd --reload

# Or via iptables
sudo iptables -I INPUT -p udp --dport 53 -j ACCEPT
sudo iptables -I INPUT -p tcp --dport 53 -j ACCEPT
```

---

## 📋 Key Commands Summary

| Command | Purpose |
|---------|---------|
| `cat /etc/resolv.conf` (inside container) | Check nameservers |
| `nslookup <hostname>` | Test DNS resolution |
| `dig <hostname>` | Detailed DNS query |
| `resolvectl status` | Host DNS configuration |
| `docker network inspect <net>` | Network DNS settings |
| `sudo ausearch -m avc \| grep dns` | SELinux DNS denials |
| `sudo firewall-cmd --list-all` | Firewall DNS rules |
