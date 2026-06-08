# Issue 11: Network MTU Mismatch — Silent Packet Loss & Intermittent Failures

## 🔴 What Is This Issue?

MTU (Maximum Transmission Unit) defines the largest packet size a network interface can carry. Docker's default MTU is 1500 bytes. If the underlying network (VPN, cloud VPC, overlay network) has a smaller MTU (e.g., 1450 for VPN, 1450 for VXLAN), large packets get fragmented or silently dropped. This causes:

- **Intermittent connection failures** (only for large payloads)
- **Slow transfers** that suddenly hang
- **HTTP timeouts** that are hard to reproduce
- Works in testing (small data) but fails in production (large data)

---

## 🧪 How to Reproduce

```bash
docker compose up -d

# Test connectivity
docker compose logs -f service-client

# Check MTU inside containers
docker exec mtu_diagnostics ip link show
```

---

## 🔍 Step-by-Step Debugging

### Step 1 — Check MTU of container interfaces

```bash
# Check MTU inside the container
docker exec mtu_diagnostics ip link show
# Look for: mtu XXXX — if this doesn't match the physical network, issues occur

# Check host interfaces
ip link show
# Physical NIC MTU vs Docker bridge MTU
```

### Step 2 — Test for MTU issues with ping

```bash
# Test maximum packet size that gets through (no fragmentation)
# -M do = don't fragment, -s = packet size (data only, add 28 for headers)

# From host:
ping -M do -s 1472 8.8.8.8    # 1472 + 28 headers = 1500 (standard Ethernet)
ping -M do -s 1422 8.8.8.8    # 1422 + 28 headers = 1450 (VPN tunnel MTU)

# From container:
docker exec mtu_diagnostics bash -c "
  for size in 1200 1300 1400 1422 1450 1472 1500; do
    if ping -c 1 -M do -s \$size 8.8.8.8 -q 2>/dev/null | grep -q '1 received'; then
      echo \"MTU \$((size + 28)) WORKS\"
    else
      echo \"MTU \$((size + 28)) FAILS\"
    fi
  done
"
```

### Step 3 — Check Docker network MTU settings

```bash
# Inspect Docker network MTU
docker network inspect correct-mtu-net | python3 -c "
import json, sys
data = json.load(sys.stdin)
for net in data:
    print('Network:', net['Name'])
    print('MTU option:', net['Options'].get('com.docker.network.driver.mtu', 'default(1500)'))
"

# Check all Docker networks
docker network ls
for net in $(docker network ls -q); do
  name=$(docker network inspect $net --format='{{.Name}}')
  mtu=$(docker network inspect $net --format='{{index .Options "com.docker.network.driver.mtu"}}')
  echo "$name: MTU=$mtu"
done
```

### Step 4 — Check the physical/host MTU

```bash
# What is the host's main NIC MTU?
ip link show eth0 | grep mtu   # or ens3, ens160, etc.

# For cloud/VPN environments check all interfaces
ip link show | grep mtu

# Check if there's a VPN/overlay that reduces MTU
ip route show table main
# Tunnel interfaces (tun0, vxlan0, etc.) often have smaller MTU
```

### Step 5 — Identify with tcpdump (packet capture)

```bash
# Capture traffic and look for ICMP "fragmentation needed" messages
sudo tcpdump -i docker0 'icmp[icmptype] = icmp-unreach' -v

# Or check for TCP retransmissions (sign of MTU issues)
sudo tcpdump -i docker0 tcp -v 2>/dev/null | grep -i retran

# Capture on VPN interface
sudo tcpdump -i tun0 -s 1600 -v
```

### Step 6 — Test with curl for large payloads

```bash
# Generate large response and test
docker exec service_client python3 -c "
import urllib.request, time

# Small request (always works even with MTU mismatch)
start = time.time()
r = urllib.request.urlopen('http://service-correct-mtu:8080/')
data = r.read()
print(f'Large: {len(data)} bytes in {(time.time()-start)*1000:.1f}ms')
"
```

---

## ✅ Resolution & Best Practices

### Fix 1 — Set MTU in Docker network

```yaml
networks:
  app-net:
    driver: bridge
    driver_opts:
      com.docker.network.driver.mtu: "1450"   # Match your VPN/cloud MTU
```

### Fix 2 — Set global Docker daemon MTU

```bash
sudo tee /etc/docker/daemon.json << 'EOF'
{
  "mtu": 1450
}
EOF
sudo systemctl restart docker
```

### Fix 3 — Discover correct MTU for your environment

```bash
# Binary search for maximum working packet size
for size in 1400 1450 1460 1470 1480 1490 1500; do
  if ping -c 1 -M do -s $size $(ip route get 8.8.8.8 | grep -oP 'via \K[0-9.]+') -q 2>/dev/null | grep -q '1 received'; then
    echo "MTU $((size + 28)) works"
  else
    echo "MTU $((size + 28)) FAILS"
  fi
done
```

### Fix 4 — Enable PMTUD (Path MTU Discovery) — usually default

```bash
# Check PMTUD setting on host
sudo sysctl net.ipv4.ip_no_pmtu_disc   # Should be 0

# Enable if disabled
sudo sysctl -w net.ipv4.ip_no_pmtu_disc=0
echo "net.ipv4.ip_no_pmtu_disc = 0" | sudo tee /etc/sysctl.d/99-pmtud.conf
```

### Fix 5 — Use TCP MSS clamping (iptables)

```bash
# Clamp TCP maximum segment size to prevent MTU issues
sudo iptables -t mangle -A POSTROUTING -p tcp --tcp-flags SYN,RST SYN \
  -j TCPMSS --set-mss 1412
# 1412 = 1450 MTU - 20 IP header - 20 TCP header = 1410 (with some margin)
```

---

## 📋 Key Commands Summary

| Command | Purpose |
|---------|---------|
| `ip link show` | Interface MTU values |
| `ping -M do -s 1472 <host>` | Test specific MTU path |
| `docker network inspect <net>` | Network MTU settings |
| `sudo tcpdump 'icmp[icmptype]=icmp-unreach'` | Fragmentation needed messages |
| `sudo sysctl net.ipv4.ip_no_pmtu_disc` | PMTUD status |

---

## 📚 RHEL 10 Specific Notes

- RHEL 10 on cloud (AWS, Azure, GCP) often needs MTU 9001 (jumbo) or 1450 depending on instance type
- Check: `ip link show eth0` and compare with Docker bridge MTU
- Podman networks: `podman network create --opt mtu=1450 mynet`
- `nmcli connection show <iface> | grep mtu` to see NetworkManager MTU settings
