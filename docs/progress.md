# Progress log

## 2026-12-06
- WSL2 Ubuntu 24.04 moved to C:, memory limited to 4 GB
- Removed Docker Desktop, installed Docker Engine + Compose natively
- Installed: build-essential, jq, yq, SDKMAN, JDK 21 (Temurin), Maven, nvm + Node LTS
- Installed: kubectl, kind, helm, k9s
- Network toolkit: dig, nmap, tcpdump, mtr, socat, ipcalc, netstat
- First kind cluster `devops-lab` running
- Git identity set, GitHub SSH key working, VS Code connected to WSL

## Lessons
- Docker Desktop vs Docker Engine: Desktop wraps the Engine in an extra VM
- Piping a script into bash needs `| bash`; downloading first lets you retry safely

## Next
- Batch 2: CI/CD, IaC, AWS
- First app: Spring Boot /users API with PostgreSQL in Docker

## 2026-12-06 (evening)
- PostgreSQL 17 in Docker Compose, localhost-only, password in gitignored .env
- Spring Boot /users API (create, list, get) backed by PostgreSQL
- /actuator/health UP with liveness and readiness probes
- Verified end to end with curl and psql
