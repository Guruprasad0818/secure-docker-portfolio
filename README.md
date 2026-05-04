# 🔐 Secure Multi-Tier Web Architecture with Docker

A **production-grade, DevSecOps-focused** containerized web application demonstrating enterprise-level Docker best practices — built for real-world deployment, not just to "make it work."

> **GitHub:** https://github.com/Guruprasad0818/secure-docker-portfolio

---

## 🏗️ Architecture Overview

```
                    ┌─────────────────────────────────────────┐
   Internet ───────▶│         NGINX (Reverse Proxy)           │
                    │         Port 80  |  frontend_net         │
                    └────────────────┬────────────────────────┘
                                     │  frontend_net
                    ┌────────────────▼────────────────────────┐
                    │         FastAPI Backend (Python)         │
                    │         Port 8000  |  Non-Root User      │
                    └────────────────┬────────────────────────┘
                                     │  backend_net (internal)
                    ┌────────────────▼────────────────────────┐
                    │         PostgreSQL 15 Database           │
                    │         Port 5432  |  NO internet access │
                    └─────────────────────────────────────────┘
```

> **Key Security Insight:** The database lives on an `internal` Docker network.
> Even if the Nginx proxy is compromised, the attacker **cannot reach the database directly**.
> The API is the only bridge between the two networks.

---

## 🛡️ DevSecOps Security Features

### 1. Multi-Stage Docker Builds
The backend image is built in two completely separate stages:
- **Builder Stage:** Installs all Python dependencies inside an isolated virtual environment (`/opt/venv`)
- **Production Stage:** Copies only the compiled venv — no build tools, no pip, no compiler left in the final image

**Result:** Smaller attack surface, reduced image size, zero build-time tools shipped to production.

```dockerfile
# Stage 1: Builder — installs everything
FROM python:3.11-slim AS builder
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
RUN pip install --no-cache-dir -r requirements.txt

# Stage 2: Production — copies only what's needed
FROM python:3.11-slim
COPY --from=builder --chown=appuser:appgroup /opt/venv /opt/venv
```

---

### 2. Principle of Least Privilege (Non-Root Execution)
```dockerfile
RUN addgroup --system appgroup && adduser --system --group appuser
USER appuser
```
The application container **never runs as root**. If an attacker exploits the app, they land in a sandboxed user account with zero system privileges.

---

### 3. Network Segregation
```yaml
networks:
  frontend_net:
    driver: bridge        # Nginx <-> API traffic only
  backend_net:
    driver: bridge
    internal: true        # API <-> DB traffic — ZERO internet routing
```
Three containers. Two isolated networks. The database is **completely invisible** to the public-facing proxy.

---

### 4. Health Probes and Race Condition Prevention
```yaml
depends_on:
  db:
    condition: service_healthy   # API waits for DB to be READY
  api:
    condition: service_healthy   # Nginx waits for API to be READY
```
Docker orchestrates startup in strict order: **DB → API → Proxy**.
No more "connection refused" crashes on cold startup.

---

### 5. Read-Only Volume Mounts
```yaml
volumes:
  - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
```
The `:ro` flag means the Nginx config is **read-only** inside the container.
Even if Nginx is compromised, the attacker cannot modify the routing configuration.

---

### 6. Secret Injection via Environment Files
Database credentials are **never hardcoded** in source code or `docker-compose.yml`.
They are injected at runtime from a `.env` file that is blocked from Git via `.gitignore`.

```bash
# .env file (never committed to GitHub)
DB_USER=securesuperuser
DB_PASSWORD=SuperSecretPassword123!
DB_NAME=portfolio_db
```

---

### 7. Minimal Attack Surface with .dockerignore
```
.git
.env
__pycache__/
*.pyc
Dockerfile
docker-compose.yml
```
Sensitive files and build artifacts are **blocked from entering the Docker image** entirely.

---

## 📁 Project Structure

```
secure-docker-portfolio/
│
├── backend/
│   ├── main.py              # FastAPI application (health + root endpoints)
│   ├── requirements.txt     # Python dependencies (pinned versions)
│   ├── Dockerfile           # Multi-stage production build
│   └── .dockerignore        # Blocks secrets and cache from image
│
├── nginx/
│   └── nginx.conf           # Reverse proxy routing configuration
│
├── docker-compose.yml       # Full orchestration with all security controls
├── .env                     # Runtime secrets — excluded from Git ❌
├── .gitignore               # Protects .env from being committed
└── README.md                # You are here
```

---

## 🚀 How to Run Locally

### Prerequisites
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed and running

### Step 1 — Clone the repository
```bash
git clone https://github.com/Guruprasad0818/secure-docker-portfolio.git
cd secure-docker-portfolio
```

### Step 2 — Create your environment file
Create a file named `.env` in the root directory:
```bash
DB_USER=securesuperuser
DB_PASSWORD=SuperSecretPassword123!
DB_NAME=portfolio_db
```

### Step 3 — Build and launch all containers
```bash
docker compose up -d --build
```

### Step 4 — Verify all containers are healthy
```bash
docker ps
```
Expected output — all three containers showing **(healthy)**:
```
secure-docker-portfolio-proxy-1    Up    (healthy)
secure-docker-portfolio-api-1      Up    (healthy)
secure-docker-portfolio-db-1       Up    (healthy)
```

### Step 5 — Test the application
Open your browser and visit: **http://localhost**

Expected response:
```json
{"message": "Hello from the Secure Backend API!"}
```

Health check endpoint at **http://localhost/health**:
```json
{"status": "healthy"}
```

### Step 6 — View live logs
```bash
docker compose logs -f api
```

### Step 7 — Tear down
```bash
docker compose down
```
To also delete the persistent database volume:
```bash
docker compose down -v
```

---

## 🔍 Prove the Network Isolation Works

Run these commands after startup to verify the security boundaries:

```bash
# This SHOULD FAIL — proxy cannot see the database
docker exec secure-docker-portfolio-proxy-1 ping db
# Result: ping: bad address 'db' ✅ Network isolation confirmed

# This SHOULD SUCCEED — API can reach the database
docker exec secure-docker-portfolio-api-1 ping db
# Result: PING db — Connection successful ✅
```

---

## 📊 Security Controls Summary

| Security Control              | Implementation                             | Status |
|-------------------------------|---------------------------------------------|--------|
| Multi-stage builds            | Builder + Production stages in Dockerfile   | ✅     |
| Non-root execution            | `appuser` system account                    | ✅     |
| Network isolation             | `internal: true` on backend_net             | ✅     |
| Secret management             | `.env` file excluded from Git               | ✅     |
| Custom health probes          | HTTP healthcheck on `/health` endpoint      | ✅     |
| Dependency startup ordering   | `condition: service_healthy`                | ✅     |
| Read-only config mounts       | `:ro` flag on Nginx volume                  | ✅     |
| Image secret prevention       | `.dockerignore` blocks `.env` and `.git`    | ✅     |
| Pinned image versions         | `postgres:15-alpine`, `nginx:alpine`        | ✅     |
| Virtual environment isolation | `/opt/venv` in builder, copied to prod      | ✅     |

---

## 🧰 Tech Stack

| Component      | Technology              | Version      |
|----------------|--------------------------|--------------|
| Reverse Proxy  | Nginx                    | Alpine       |
| Backend API    | Python + FastAPI         | 3.11 / 0.104 |
| ASGI Server    | Uvicorn                  | 0.24         |
| Database       | PostgreSQL               | 15 Alpine    |
| Orchestration  | Docker Compose           | v2           |

---

## 💡 Key Concepts Demonstrated

This project covers concepts directly tested in DevSecOps and Cloud Engineer interviews:

- **Container hardening** — multi-stage builds, non-root users, minimal base images
- **Zero-trust networking** — internal Docker bridge networks with no external routing
- **Infrastructure as Code** — entire stack defined and reproducible from a single YAML file
- **Resilient orchestration** — health-check-based dependency management prevents race conditions
- **Secrets management** — runtime injection pattern, nothing sensitive in the image or Git history
- **Reverse proxy patterns** — Nginx forwarding with real IP headers passed to the backend

---

## 📄 License

MIT License — free to fork, modify, and use in your own portfolio.

---

⭐ **If this helped you, give it a star on GitHub!**
