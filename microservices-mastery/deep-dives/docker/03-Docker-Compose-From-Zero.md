# 🎼 Docker Compose From Zero — Orchestrating Multiple Containers

> **Prerequisites:** [[00-What-Is-Docker]], [[01-Dockerfile-Mastery]], [[02-Docker-CLI-And-Workflows]]  
> **Level:** Beginner → Intermediate  
> **Next:** [[04-Production-Multi-Service]] (the full 15-service beast)

---

## 🗣️ The Problem — "I Need 5 Terminal Windows Just to Start the App"

Your ShopKart app needs:
- PostgreSQL database
- Redis cache  
- The API server itself

Without Docker Compose, you'd run:
```bash
# Terminal 1
docker run -d --name postgres -p 5432:5432 -e POSTGRES_PASSWORD=secret postgres:15

# Terminal 2
docker run -d --name redis -p 6379:6379 redis:7-alpine

# Terminal 3 — wait, does Postgres need a volume? What network are they on?
docker run -d --name api -p 3000:3000 \
  -e DB_HOST=??? \     # What's the Postgres container's IP?
  --link postgres \    # deprecated!
  my-app:1.0

# Now repeat this every time you want to start development...
```

**Docker Compose** lets you define ALL of this in ONE file and start everything with ONE command.

---

## 📝 What Is Docker Compose?

**Docker Compose is a tool for defining and running multi-container Docker applications using a YAML file.**

```
One YAML file (docker-compose.yml)
    ↓
    docker compose up
    ↓
All services start, connected, configured, ready
```

Think of it as an **orchestra conductor** — you define what instruments (containers) play, how they're connected, and the conductor starts them all in the right order.

---

## 🧱 YAML Crash Course (2 Minutes)

If you've never seen YAML:

```yaml
# YAML = indentation-based (like Python, use SPACES not tabs)

# Key-value pairs
name: ShopKart
version: "3.8"

# Nested objects (indent 2 spaces)
database:
  host: localhost
  port: 5432
  name: shopkart

# Lists (use - prefix)
features:
  - orders
  - payments
  - notifications

# Environment variables (two syntaxes, both work)
environment:
  NODE_ENV: production      # Map syntax
  
environment:
  - NODE_ENV=production     # List syntax
  
# Multi-line strings
description: |
  This is a multi-line
  string that preserves
  line breaks.
```

**YAML gotchas:**
- **Indentation MUST be spaces** (never tabs)
- **Consistent indentation** (usually 2 spaces)
- **Strings with special chars** need quotes: `"3.8"`, `"yes"`, `"true"`
- **Comments** start with `#`

---

## 🚀 Your First docker-compose.yml

Let's build up from the simplest possible file:

### Level 1: Just One Service

```yaml
# docker-compose.yml
services:
  api:
    image: node:18-alpine
    ports:
      - "3000:3000"
    command: node server.js
```

```bash
docker compose up       # Start (foreground, see logs)
docker compose up -d    # Start (background)
docker compose down     # Stop and remove everything
```

That's it. One service, running.

### Level 2: App + Database

```yaml
services:
  # --- Our Application ---
  api:
    build: .                    # Build from Dockerfile in current directory
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=development
      - DB_HOST=postgres        # ← Use the SERVICE NAME as hostname!
      - DB_PORT=5432
      - DB_NAME=shopkart
      - DB_PASSWORD=secret123
    depends_on:
      - postgres                # Start postgres before api

  # --- Database ---
  postgres:
    image: postgres:15-alpine
    ports:
      - "5432:5432"
    environment:
      POSTGRES_DB: shopkart
      POSTGRES_PASSWORD: secret123
    volumes:
      - pgdata:/var/lib/postgresql/data   # Persist data!

# Named volumes (declared at the bottom)
volumes:
  pgdata:
```

**Key breakthrough: `DB_HOST=postgres`**  
Docker Compose creates a network automatically. Containers reach each other BY SERVICE NAME. The service named `postgres` is reachable at hostname `postgres`.

```bash
docker compose up -d
# Postgres starts first (depends_on)
# API starts after Postgres is running
# API connects to postgres:5432 ✅
```

### Level 3: App + Database + Cache

```yaml
services:
  api:
    build: .
    ports:
      - "3000:3000"
    environment:
      NODE_ENV: development
      DB_HOST: postgres
      DB_PORT: 5432
      DB_NAME: shopkart
      DB_PASSWORD: secret123
      REDIS_HOST: redis
      REDIS_PORT: 6379
    depends_on:
      - postgres
      - redis

  postgres:
    image: postgres:15-alpine
    ports:
      - "5432:5432"
    environment:
      POSTGRES_DB: shopkart
      POSTGRES_PASSWORD: secret123
    volumes:
      - pgdata:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redisdata:/data

volumes:
  pgdata:
  redisdata:
```

---

## 📖 Every Compose Feature — Explained

### `build` — Build from Dockerfile

```yaml
services:
  api:
    # Simple — Dockerfile in current directory
    build: .
    
    # With options
    build:
      context: .                    # Build context directory
      dockerfile: Dockerfile.dev    # Custom Dockerfile name
      args:                         # Build arguments
        NODE_VERSION: "18"
      target: development           # Multi-stage: build only up to this stage
```

### `image` — Use Pre-built Image

```yaml
services:
  postgres:
    image: postgres:15-alpine      # From Docker Hub
  
  my-api:
    image: ghcr.io/shopkart/api:1.2  # From GitHub Container Registry
```

**`build` + `image` together:**
```yaml
services:
  api:
    build: .
    image: shopkart/api:dev    # Build AND tag the image with this name
```

### `ports` — Port Mapping

```yaml
services:
  api:
    ports:
      - "3000:3000"          # HOST:CONTAINER
      - "9229:9229"          # Debug port
      - "127.0.0.1:3000:3000"  # Only accessible from localhost (more secure)
```

```
Format: "HOST_PORT:CONTAINER_PORT"

Your Machine                Docker Container
┌──────────────┐           ┌──────────────┐
│  port 3000 ──┼──────────►│── port 3000  │
│  port 9229 ──┼──────────►│── port 9229  │
└──────────────┘           └──────────────┘
```

### `environment` — Environment Variables

```yaml
services:
  api:
    # Map syntax
    environment:
      NODE_ENV: production
      DB_HOST: postgres
    
    # List syntax (same result)
    environment:
      - NODE_ENV=production
      - DB_HOST=postgres
    
    # From a file
    env_file:
      - .env                  # Load from .env file
      - .env.production       # Override with production values
```

**.env file:**
```env
# .env
NODE_ENV=development
DB_HOST=postgres
DB_PORT=5432
DB_PASSWORD=supersecret
API_KEY=abc123
```

> [!tip] `.env` file next to `docker-compose.yml` is auto-loaded
> Docker Compose automatically reads `.env` in the same directory for **variable substitution** in the YAML file:
> ```yaml
> services:
>   postgres:
>     environment:
>       POSTGRES_PASSWORD: ${DB_PASSWORD}   # Reads from .env!
> ```

### `volumes` — Persistent Storage

```yaml
services:
  postgres:
    volumes:
      # Named volume (Docker manages the location)
      - pgdata:/var/lib/postgresql/data
      
      # Bind mount (your local directory → container)
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql
  
  api:
    volumes:
      # Bind mount for development (hot reload!)
      - ./src:/app/src
      
      # Anonymous volume (prevent overwriting container's node_modules)
      - /app/node_modules

# Declare named volumes at the bottom
volumes:
  pgdata:              # Docker creates and manages this
  
  pgdata:              # With options
    driver: local
    driver_opts:
      type: none
      device: /data/postgres    # Specific host path
      o: bind
```

### `depends_on` — Start Order

```yaml
services:
  api:
    depends_on:
      - postgres      # Simple: just waits for container to START
      
    # Better: wait until container is HEALTHY
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
  
  postgres:
    image: postgres:15-alpine
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U shopkart"]
      interval: 5s
      timeout: 3s
      retries: 5
      start_period: 10s
```

> [!warning] ⚠️ `depends_on` without `condition: service_healthy`
> By default, `depends_on` only waits for the container to **start**, NOT for the app inside to be **ready**. Your API might start before Postgres is accepting connections! Always use healthchecks.

### `networks` — Service Communication

```yaml
services:
  api:
    networks:
      - frontend     # Can talk to nginx
      - backend      # Can talk to database
  
  nginx:
    networks:
      - frontend     # Can talk to api
  
  postgres:
    networks:
      - backend      # Can talk to api
  
  # nginx CANNOT reach postgres (different networks!)

networks:
  frontend:
  backend:
```

```
┌──────────── frontend network ────────────┐
│  nginx (port 80) ←→ api (port 3000)     │
└──────────────────────────────────────────┘

┌──────────── backend network ─────────────┐
│  api (port 3000) ←→ postgres (port 5432) │
│                  ←→ redis (port 6379)    │
└──────────────────────────────────────────┘

nginx → postgres = ❌ BLOCKED (not on same network)
```

### `restart` — Auto-restart Policies

```yaml
services:
  api:
    restart: unless-stopped    # Restart on crash, docker daemon restart

  worker:
    restart: on-failure        # Only restart if exit code ≠ 0
    
  one-off-task:
    restart: "no"              # Never restart (default)
```

### `healthcheck` — Is the App Actually Working?

```yaml
services:
  api:
    healthcheck:
      test: ["CMD", "wget", "-q", "--spider", "http://localhost:3000/health"]
      interval: 30s        # Check every 30 seconds
      timeout: 3s          # Fail if no response in 3 seconds
      retries: 3           # Unhealthy after 3 consecutive failures
      start_period: 10s    # Grace period for app startup

  postgres:
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U shopkart"]
      interval: 5s
      timeout: 3s
      retries: 5

  redis:
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5
```

### `deploy` — Resource Limits

```yaml
services:
  api:
    deploy:
      resources:
        limits:
          cpus: '0.5'        # Max 50% of one CPU
          memory: 512M       # Max 512MB RAM
        reservations:
          cpus: '0.25'       # Guaranteed 25% CPU
          memory: 256M       # Guaranteed 256MB RAM
```

---

## 🔧 Essential Docker Compose Commands

```bash
# ──── Starting & Stopping ────
docker compose up                     # Start all (foreground, logs visible)
docker compose up -d                  # Start all (background)
docker compose up -d api postgres     # Start specific services only
docker compose down                   # Stop and remove containers + networks
docker compose down -v                # Also remove volumes (fresh start!)

# ──── Building ────
docker compose build                  # Build all images
docker compose build api              # Build specific service
docker compose up -d --build          # Rebuild and restart
docker compose up -d --build --force-recreate  # Force fresh containers

# ──── Viewing ────
docker compose ps                     # List running services
docker compose logs                   # All logs
docker compose logs -f                # Follow all logs
docker compose logs -f api            # Follow specific service logs
docker compose logs --tail 50 api     # Last 50 lines

# ──── Executing ────
docker compose exec api sh            # Shell into running service
docker compose exec postgres psql -U shopkart  # Postgres shell
docker compose run --rm api npm test  # Run one-off command in new container

# ──── Managing ────
docker compose restart api            # Restart a service
docker compose stop                   # Stop without removing
docker compose start                  # Start stopped services
docker compose pull                   # Pull latest images

# ──── Scaling ────
docker compose up -d --scale api=3    # Run 3 instances of api
```

---

## 🎯 Complete Development Setup — ShopKart

This is what a real development `docker-compose.yml` looks like:

```yaml
# docker-compose.yml — ShopKart Development Environment

services:
  # =====================
  # APPLICATION
  # =====================
  api:
    build:
      context: .
      dockerfile: Dockerfile
      target: development        # Multi-stage: use dev stage
    ports:
      - "3000:3000"
      - "9229:9229"             # Node.js debugger
    environment:
      NODE_ENV: development
      DB_HOST: postgres
      DB_PORT: 5432
      DB_NAME: shopkart
      DB_PASSWORD: ${DB_PASSWORD:-localdev123}
      REDIS_URL: redis://redis:6379
      RABBITMQ_URL: amqp://guest:guest@rabbitmq:5672
    volumes:
      - ./src:/app/src           # Hot reload — edit code, see changes
      - ./package.json:/app/package.json
      - /app/node_modules        # Don't override container's modules
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    restart: unless-stopped
    command: npx nodemon --inspect=0.0.0.0:9229 src/server.js

  # =====================
  # DATABASES
  # =====================
  postgres:
    image: postgres:15-alpine
    ports:
      - "5432:5432"
    environment:
      POSTGRES_DB: shopkart
      POSTGRES_USER: shopkart
      POSTGRES_PASSWORD: ${DB_PASSWORD:-localdev123}
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./scripts/init.sql:/docker-entrypoint-initdb.d/01-init.sql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U shopkart"]
      interval: 5s
      timeout: 3s
      retries: 5
      start_period: 10s

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    command: redis-server --appendonly yes
    volumes:
      - redisdata:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5

  # =====================
  # MESSAGE QUEUE
  # =====================
  rabbitmq:
    image: rabbitmq:3-management-alpine
    ports:
      - "5672:5672"              # AMQP protocol
      - "15672:15672"            # Management UI
    environment:
      RABBITMQ_DEFAULT_USER: guest
      RABBITMQ_DEFAULT_PASS: guest
    volumes:
      - rabbitmqdata:/var/lib/rabbitmq
    healthcheck:
      test: ["CMD", "rabbitmq-diagnostics", "-q", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  # =====================
  # TOOLS
  # =====================
  
  # pgAdmin — GUI for PostgreSQL (http://localhost:5050)
  pgadmin:
    image: dpage/pgadmin4
    ports:
      - "5050:80"
    environment:
      PGADMIN_DEFAULT_EMAIL: admin@shopkart.io
      PGADMIN_DEFAULT_PASSWORD: admin
    depends_on:
      - postgres
    profiles:
      - tools                   # Only starts with: docker compose --profile tools up

volumes:
  pgdata:
  redisdata:
  rabbitmqdata:
```

### The `profiles` Trick

```yaml
pgadmin:
  profiles:
    - tools     # Not started by default
```

```bash
# Normal development — pgAdmin doesn't start (saves resources)
docker compose up -d

# Need pgAdmin? Explicitly include the profile
docker compose --profile tools up -d

# Or set in .env
COMPOSE_PROFILES=tools
```

### The Dev Dockerfile (Multi-Stage)

```dockerfile
# === Development Stage ===
FROM node:18-alpine AS development
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm install              # ALL dependencies (including devDeps)
COPY . .
# Note: no CMD here — docker-compose.yml's `command` overrides it
# nodemon watches for changes and restarts

# === Production Stage ===
FROM node:18-alpine AS production
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --only=production
COPY --from=development /app/dist ./dist
USER node
CMD ["node", "dist/server.js"]
```

### How Hot Reload Works

```
You edit src/server.js on your laptop
         │
         ▼
Bind mount syncs to container: -v ./src:/app/src
         │
         ▼
Nodemon detects file change
         │
         ▼
Node.js process restarts inside container
         │
         ▼
http://localhost:3000 serves updated code ✅

All in ~1 second. No docker rebuild needed!
```

---

## 📦 Multiple Compose Files (Override Pattern)

Real projects use multiple compose files:

```
project/
├── docker-compose.yml           # Base (shared config)
├── docker-compose.override.yml  # Dev overrides (auto-loaded!)
├── docker-compose.prod.yml      # Production overrides
└── docker-compose.test.yml      # Testing overrides
```

**Base file (`docker-compose.yml`):**
```yaml
services:
  api:
    build: .
    environment:
      DB_HOST: postgres
  postgres:
    image: postgres:15-alpine
```

**Dev override (`docker-compose.override.yml`) — auto-loaded:**
```yaml
services:
  api:
    ports:
      - "3000:3000"
      - "9229:9229"        # Debugger
    volumes:
      - ./src:/app/src      # Hot reload
    command: npx nodemon --inspect=0.0.0.0:9229 src/server.js
  postgres:
    ports:
      - "5432:5432"        # Expose for local tools
```

**Production (`docker-compose.prod.yml`):**
```yaml
services:
  api:
    ports:
      - "3000:3000"        # No debugger port!
    restart: always
    # No volumes — use built code inside image
    deploy:
      resources:
        limits:
          memory: 512M
  postgres:
    # No exposed ports — only reachable internally
    restart: always
```

```bash
# Development (base + override auto-loaded)
docker compose up -d

# Production (base + prod, skip override)
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d

# Testing
docker compose -f docker-compose.yml -f docker-compose.test.yml up -d
```

---

## 🧠 Interview Questions

> **Q: What's the difference between `docker compose up` and `docker compose run`?**  
> `up` starts all services defined in the compose file. `run` starts a single service in a new container for one-off commands (like running tests or migrations), without starting dependent services unless specified.

> **Q: How do containers communicate in Docker Compose?**  
> Compose creates a default network where services can reach each other by their service name (DNS resolution). If my API service needs to reach PostgreSQL, it connects to `postgres:5432` where `postgres` is the service name.

> **Q: What happens when you `docker compose down -v`?**  
> It stops and removes all containers, removes the default network, AND removes all named volumes. This is a complete teardown — any database data in volumes is permanently deleted.

> **Q: How do you handle secrets in Docker Compose?**  
> Never hardcode secrets in `docker-compose.yml`. Use `.env` files (gitignored), environment variable substitution `${VAR}`, or Docker secrets for production. For local development, `.env` files are acceptable.

---

## ✅ Self-Check Before Moving On

- [ ] I can write a `docker-compose.yml` from scratch for app + database + cache
- [ ] I understand service-to-service communication by name
- [ ] I can use `depends_on` with healthchecks
- [ ] I know the difference between named volumes and bind mounts in compose
- [ ] I use `.env` files for configuration
- [ ] I can use `docker compose up`, `down`, `logs`, `exec` confidently
- [ ] I understand the override pattern for dev/prod

---

**Next:** [[04-Production-Multi-Service]] — The Full 15-Service ShopKart Stack
