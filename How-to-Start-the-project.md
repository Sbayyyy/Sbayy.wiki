# 🏷️ SBay Marketplace

An eBay-like marketplace platform built with:

- **Backend:** ASP.NET Core 9 (C#)
- **Frontend:** Next.js 14 + React
- **Database:** PostgreSQL 16
- **Cache:** Redis 7
- **Infrastructure:** Docker Compose (multi-service orchestration)

---

## 🧩 Project Structure

```
sbay/
├── Backend/
│   └── SBay.Backend/               # ASP.NET Core API
│       ├── Dockerfile
│       └── src/
│
├── Frontend/
│   ├── web/                        # Next.js web app
│   │   ├── Dockerfile
│   │   ├── package.json
│   │   └── src/
│   ├── mobile/                     # (optional) React Native app
│   └── packages/
│       └── shared/                 # Shared types & utilities
│
├── Database/
│   ├── 01_schema.sql               # Initial schema
│   └── seeds/                      # Seed data
│
├── docker-compose.yml              # All services defined here
├── .env                            # Environment variables
└── README.md
```

---

## ⚙️ Environment Configuration

Create a `.env` file in the **project root**:

```bash
NODE_ENV=development

DB_NAME=sbay
DB_USER=postgres
DB_PASSWORD=postgres_password
DB_HOST_PORT=7070

REDIS_HOST_PORT=6379

API_HOST_PORT=3001

WEB_PORT=3000
WEB_HOST_PORT=3000
WEB_PUBLIC_API_URL=http://api:8080
```

> 🔐 **Note:** Never commit `.env` with real secrets in production.

---

## 🚀 Starting the Full Stack

### 1️⃣ Build and start everything

```bash
docker compose --env-file .env up -d --build
```

This starts:

| Service | Description | Port |
|----------|--------------|------|
| `postgres` | PostgreSQL database | `localhost:7070` |
| `redis` | Redis cache | `localhost:6379` |
| `api` | ASP.NET backend | `localhost:3001` |
| `web` | Next.js frontend | `localhost:3000` |

---

### 2️⃣ Check running containers

```bash
docker compose ps
```

You should see all four services `Up`.

---

### 3️⃣ Access the application

- 🌐 **Frontend (Next.js):** [http://localhost:3000](http://localhost:3000)  
- ⚙️ **API (ASP.NET):** [http://localhost:3001](http://localhost:3001)  
- 🗃️ **Postgres:** `localhost:7070` (connect via pgAdmin or psql)
- 💾 **Redis:** `localhost:6379`

---

## 🧠 Common Commands

| Action | Command |
|---------|----------|
| Stop everything | `docker compose down` |
| Stop and remove volumes (reset DB) | `docker compose down -v` |
| Rebuild a single service | `docker compose build web` |
| View logs | `docker compose logs -f api` |
| Restart only the frontend | `docker compose up -d web` |
| Connect to API shell | `docker compose exec api bash` |
| Connect to Postgres CLI | `docker compose exec postgres psql -U postgres -d sbay` |

---

## 🧰 Local Database Access

You can connect to the Postgres DB directly from pgAdmin or your SQL client:

| Field | Value |
|-------|--------|
| **Host** | `localhost` |
| **Port** | `7070` |
| **Database** | `sbay` |
| **Username** | `postgres` |
| **Password** | `postgres_password` |

---

## 🧹 Clean-Up

If you want to reset everything (images, volumes, networks):

```bash
docker system prune -a --volumes
```

---

## 💡 Troubleshooting

**Frontend 404 / API not reachable**
- Check that your `web` container is using the rewrite rule:
  `/api/* → http://api:8080/*`
- Verify `.env` → `WEB_PUBLIC_API_URL=http://api:8080`
- Rebuild only web: `docker compose build web && docker compose up -d web`

**Postgres connection refused**
- Confirm container is running: `docker compose ps`
- Ensure port `7070` isn’t blocked by another service.

**Changes not reflecting**
- Always rebuild after changing Dockerfiles or environment variables:
  ```bash
  docker compose down -v
  docker compose --env-file .env up -d --build
  ```

---

## 🧱 Stack Summary

| Layer | Tech | Description |
|-------|------|--------------|
| Frontend | Next.js 14, React 18 | SSR web app |
| Backend | ASP.NET 9 | REST API |
| Database | PostgreSQL 16 | Relational data store |
| Cache | Redis 7 | Session / caching |
| Orchestration | Docker Compose | Multi-service environment |

---

**Author:** Moe Ar.  
**License:** MIT  
**Last Updated:** November 2025
