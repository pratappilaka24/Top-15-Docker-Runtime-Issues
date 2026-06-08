# Issue 12: Environment Variable Secret Leakage

## 🔴 What Is This Issue?

Storing secrets (passwords, API keys, tokens) in environment variables is a **critical security anti-pattern**. Secrets in env vars are exposed via:
- `docker inspect` — any user with Docker socket access can read them
- `/proc/<pid>/environ` — readable by root and container processes
- Docker Hub/registry if baked into images via `Dockerfile ENV`
- Log files if accidentally printed to stdout
- CI/CD system logs if echoed during debugging

---

## 🧪 How to Reproduce

```bash
mkdir -p secrets && echo -n "superSecretPassword123!" > secrets/db_password
docker compose up -d insecure-app

# Demonstrate secret exposure
docker inspect insecure_app | grep -A20 '"Env"'
```

---

## 🔍 Step-by-Step Debugging / Audit

### Step 1 — Audit environment variables of running containers

```bash
# Dump all env vars for all running containers
for container in $(docker ps -q); do
  name=$(docker inspect $container --format='{{.Name}}')
  echo "=== $name ==="
  docker inspect $container --format='{{json .Config.Env}}' | \
    python3 -c "
import json, sys
envs = json.load(sys.stdin)
keywords = ['password', 'secret', 'key', 'token', 'passwd', 'credential', 'auth']
for env in envs:
    k = env.split('=')[0].lower()
    if any(word in k for word in keywords):
        print(f'  ⚠️  POTENTIAL SECRET: {env[:80]}')
    else:
        print(f'  {env[:80]}')
"
done
```

### Step 2 — Check /proc/environ inside container

```bash
# Any process in the container can read all env vars
docker exec insecure_app cat /proc/1/environ | tr '\0' '\n'

# On the host, with the container's PID
PID=$(docker inspect insecure_app --format='{{.State.Pid}}')
sudo cat /proc/$PID/environ | tr '\0' '\n'
```

### Step 3 — Check if secrets are in image history

```bash
# Check Dockerfile layers for embedded secrets
docker history python:3.11-slim --no-trunc
docker history insecure_app --no-trunc | grep -i "env\|password\|secret\|key"

# Check image environment
docker image inspect python:3.11-slim | python3 -c "
import json, sys
data = json.load(sys.stdin)
print('Image ENV:', data[0]['Config'].get('Env', []))
"
```

### Step 4 — Scan for secrets in logs

```bash
# Search container logs for patterns that look like secrets
docker logs insecure_app 2>&1 | grep -iE "(password|secret|key|token|bearer)\s*[=:]\s*\S+"

# Search with regex for common secret patterns
docker logs insecure_app 2>&1 | grep -E "[A-Za-z0-9+/]{40,}|sk-[a-z]+-[A-Za-z0-9]+"
```

### Step 5 — Audit docker-compose files for hardcoded secrets

```bash
# Find compose files with potential secrets
grep -r -i "password\|secret\|api_key\|token\|credential" \
  --include="docker-compose*.yml" \
  --include=".env" \
  . 2>/dev/null | grep -v "FILE\|_file\|#"
```

### Step 6 — Check .env files

```bash
# docker-compose reads .env automatically — check if it has secrets
cat .env 2>/dev/null || echo "No .env file"

# Check .env file permissions
ls -la .env 2>/dev/null
# Should be: 600 (readable only by owner)
```

---

## ✅ Resolution & Best Practices

### Fix 1 — Use Docker secrets (Swarm mode)

```yaml
secrets:
  db_password:
    external: true    # Created with: docker secret create db_password <(echo "secret")

services:
  app:
    secrets:
      - db_password
    # Secrets available at /run/secrets/db_password (file, not env var)
```

### Fix 2 — Use file-based secrets in Compose

```yaml
services:
  app:
    environment:
      DB_PASSWORD_FILE: /run/secrets/db_password
    volumes:
      - ./secrets/db_password:/run/secrets/db_password:ro
```

```python
# In your app, read from file:
import os

def get_secret(env_var):
    """Get secret from file if _FILE suffix exists, else direct value."""
    file_var = env_var + '_FILE'
    if file_var in os.environ:
        with open(os.environ[file_var]) as f:
            return f.read().strip()
    return os.environ.get(env_var)

password = get_secret('DB_PASSWORD')
```

### Fix 3 — Use environment-specific .env files (not committed)

```bash
# Create .env.production (never commit this!)
echo "DB_PASSWORD=actual_secret_here" > .env.production
chmod 600 .env.production

# Add to .gitignore
echo ".env.production" >> .gitignore
echo ".env.local" >> .gitignore
```

### Fix 4 — Use a secrets manager (production best practice)

```python
# AWS Secrets Manager
import boto3
def get_secret(secret_name):
    client = boto3.client('secretsmanager')
    return client.get_secret_value(SecretId=secret_name)['SecretString']

# HashiCorp Vault
import hvac
client = hvac.Client(url='http://vault:8200', token=os.environ['VAULT_TOKEN'])
secret = client.secrets.kv.v2.read_secret_version(path='myapp/db')
```

### Fix 5 — Use tmpfs for secrets in memory

```yaml
services:
  app:
    tmpfs:
      - /run/secrets:size=1m,mode=0700
    # Write secrets to tmpfs at startup via entrypoint script
```

### Fix 6 — Scan with trufflehog/gitleaks

```bash
# Scan for secrets in Docker images
docker run --rm trufflesecurity/trufflehog image --image myapp:latest

# Scan git history
docker run --rm zricethezav/gitleaks detect --source .
```

---

## 📋 Key Commands Summary

| Command | Purpose |
|---------|---------|
| `docker inspect <c> --format='{{json .Config.Env}}'` | Dump all env vars |
| `docker exec <c> cat /proc/1/environ \| tr '\0' '\n'` | Process environment |
| `docker history <image> --no-trunc` | Check for secrets in layers |
| `docker secret create` | Create Docker Swarm secret |
| `grep -r "password\|secret" --include="*.yml" .` | Audit compose files |

---

## 📚 RHEL 10 Specific Notes

- **RHEL 10 Vault Integration**: Use `rhel-system-roles` for HashiCorp Vault integration
- Podman: `podman secret create mypassword <(echo "secret")` and `podman secret ls`
- Consider **Red Hat Secrets Store CSI Driver** for OpenShift environments
- Use `systemd credentials` on RHEL for systemd-managed services
