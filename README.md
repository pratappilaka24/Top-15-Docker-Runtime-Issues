# RHEL 10 Runtime Issues Demonstrations

This repository contains 15 reproducible runtime issues on RHEL 10, each in its own folder.

## Demonstrated Issues

1. OOM (Out-of-Memory) Killer
2. CPU Throttling
3. Disk IO Exhaustion
4. DNS Resolution Failure
5. Volume Permission Denied
6. Port Binding Conflicts
7. Health Check & Restart Loops
8. Docker Socket Exposure
9. Zombie Processes
10. Container Logs Exhaustion
11. Network MTU Mismatch
12. Environment Variable Secret Leakage
13. Timezone Mismatch Inside Containers
14. Open File Limit Exhaustion
15. SELinux Blocking Container Operations

## Repository Structure

Each numbered folder contains:
- `docker-compose.yml`
- `README.md`

Use the folder-specific README files for issue details, reproduction steps, and remediation guidance.
