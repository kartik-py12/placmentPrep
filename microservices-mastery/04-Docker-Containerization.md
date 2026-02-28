# 🐳 Chapter 4: Docker — "But It Works On My Machine"

> *"5 services, 3 databases, a message broker, and a cache. Good luck installing all that on your laptop."*
> Docker makes this one command: `docker-compose up`.

---

## 📖 The Scene

You've extracted the Notification Service. Now your team lead says "set up the dev environment for the new intern." You list what they need:

1. Node.js 20 (not 18, not 22 — exactly 20)
2. PostgreSQL 16 (schema already migrated)
3. RabbitMQ 3.12 (with management plugin)
4. Redis 7 (for sessions)
5. The monolith running on port 3000
6. Notification service running on port 3005

The intern has a Windows laptop. Your setup guide is 3 pages. It takes 2 days. And it still doesn't work because they have Postgres 14 from a class project.

**Docker solves this permanently.**

---

## 🧱 Docker Concepts — Buildings, Not Instructions

### The 3 Core Concepts

```mermaid
flowchart LR
    A[Dockerfile<br/>📋 Blueprint] -->|docker build| B[Image<br/>📦 Package]
    B -->|docker run| C[Container<br/>📱 Running App]
    
    style A fill:#3b82f620,stroke:#3b82f6
    style B fill:#f59e0b30,stroke:#f59e0b
    style C fill:#22c55e20,stroke:#22c55e
```

<table>
<tr><th>Concept</th><th>Analogy</th><th>What It Is</th></tr>
<tr style="background:#3b82f620"><td><strong>Dockerfile</strong></td><td>Recipe</td><td>Instructions to build the image. "Start from Node 20, copy code, install deps, run app."</td></tr>
<tr style="background:#f59e0b30"><td><strong>Image</strong></td><td>Frozen Meal</td><td>Built artifact. Read-only. Contains everything: OS, runtime, code, deps. Shareable.</td></tr>
<tr style="background:#22c55e20"><td><strong>Container</strong></td><td>Microwaved Meal</td><td>Running instance of an image. Has its own filesystem, network, process space. Ephemeral.</td></tr>
</table>

> [!tip] Key Insight
> An **image** is a snapshot. A **container** is a running instance. You can run 10 containers from 1 image. Like running 10 VMs from 1 template — but containers are 100x lighter.

---

## 🔧 Docker From Zero — Hands-On

### Your First Dockerfile

```dockerfile
# notification-service/Dockerfile

# Step 1: Start from a base image (Node.js 20 on Alpine Linux — tiny!)
FROM node:20-alpine

# Step 2: Set working directory inside the container
WORKDIR /app

# Step 3: Copy package files FIRST (Docker caches this layer)
COPY package.json package-lock.json ./

# Step 4: Install dependencies
RUN npm ci --only=production

# Step 5: Copy the rest of the source code
COPY src/ ./src/

# Step 6: Tell Docker this app uses port 3005
EXPOSE 3005

# Step 7: Health check — Docker restarts if this fails
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s \
  CMD wget -qO- http://localhost:3005/health || exit 1

# Step 8: The command to run when container starts
CMD ["node", "src/index.js"]
```

> [!note] Why Copy package.json First?
> Docker builds in **layers**. Each instruction creates a layer. If a layer hasn't changed, Docker uses the cached version.
> ```
> Layer 1: FROM node:20-alpine         (cached — OS doesn't change)
> Layer 2: COPY package*.json          (cached — deps don't change often)
> Layer 3: RUN npm ci                  (cached — runs only if package.json changed)
> Layer 4: COPY src/                   (rebuilt — source code changes every commit)
> ```
> Putting code copy AFTER npm install means: **code changes don't reinstall all dependencies.** Builds go from 2 minutes to 5 seconds.

### Build and Run

```powershell
# Build the image (run from notification-service/ directory)
docker build -t shopkart/notification-service:v1 .

# -t = tag (name:version)
# .  = build context (current directory)

# See your built image
docker images
# REPOSITORY                        TAG    SIZE
# shopkart/notification-service     v1     180MB

# Run a container from this image
docker run -d \
  --name notif-svc \
  -p 3005:3005 \
  -e RABBITMQ_URL=amqp://localhost:5672 \
  -e SMTP_HOST=localhost \
  shopkart/notification-service:v1

# -d      = detached (run in background)
# --name  = give it a name
# -p      = map host port to container port
# -e      = environment variable
```

### Essential Docker Commands

```powershell
# --- Lifecycle ---
docker build -t myapp:v1 .            # Build image from Dockerfile
docker run -d --name myapp myapp:v1   # Run container
docker stop myapp                      # Stop container
docker start myapp                     # Start stopped container
docker rm myapp                        # Remove container
docker rmi myapp:v1                    # Remove image

# --- Inspection ---
docker ps                              # List running containers
docker ps -a                           # List ALL containers (including stopped)
docker logs myapp                      # View logs
docker logs -f myapp                   # Follow logs (like tail -f)
docker exec -it myapp sh              # Shell INTO a running container
docker inspect myapp                   # Full container details (IP, mounts, etc.)

# --- Cleanup ---
docker system prune -a                 # Remove ALL unused images, containers, networks
docker volume prune                    # Remove unused volumes (⚠️ deletes data!)
```

---

## 🎼 Docker Compose — The Orchestra Conductor

Running one container manually is fine. Running **6 services + 3 databases + a message broker** manually is insanity.

**Docker Compose** = define all services in one YAML file, run them with one command.

### The Complete ShopKart docker-compose.yml

```yaml
# docker-compose.yml
version: '3.8'

services:
  # ===================================
  # INFRASTRUCTURE
  # ===================================
  
  postgres:
    image: postgres:16-alpine
    container_name: shopkart-postgres
    environment:
      POSTGRES_USER: shopkart
      POSTGRES_PASSWORD: secret123
      POSTGRES_DB: shopkart_main
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./init-db:/docker-entrypoint-initdb.d  # SQL init scripts
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U shopkart"]
      interval: 10s
      timeout: 5s
      retries: 5

  mongodb:
    image: mongo:7
    container_name: shopkart-mongo
    environment:
      MONGO_INITDB_ROOT_USERNAME: shopkart
      MONGO_INITDB_ROOT_PASSWORD: secret123
    ports:
      - "27017:27017"
    volumes:
      - mongo_data:/data/db

  redis:
    image: redis:7-alpine
    container_name: shopkart-redis
    ports:
      - "6379:6379"
    command: redis-server --maxmemory 256mb --maxmemory-policy allkeys-lru

  rabbitmq:
    image: rabbitmq:3-management-alpine
    container_name: shopkart-rabbitmq
    environment:
      RABBITMQ_DEFAULT_USER: shopkart
      RABBITMQ_DEFAULT_PASS: secret123
    ports:
      - "5672:5672"     # AMQP protocol
      - "15672:15672"   # Management UI → http://localhost:15672
    volumes:
      - rabbitmq_data:/var/lib/rabbitmq
    healthcheck:
      test: rabbitmq-diagnostics -q ping
      interval: 10s
      timeout: 5s
      retries: 5

  # ===================================
  # APPLICATION SERVICES
  # ===================================

  user-service:
    build: ./services/user-service
    container_name: shopkart-user-svc
    ports:
      - "3001:3001"
    environment:
      PORT: 3001
      DATABASE_URL: postgres://shopkart:secret123@postgres:5432/shopkart_users
      REDIS_URL: redis://redis:6379
      RABBITMQ_URL: amqp://shopkart:secret123@rabbitmq:5672
      JWT_SECRET: supersecretkey
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_started
      rabbitmq:
        condition: service_healthy
    restart: unless-stopped

  product-service:
    build: ./services/product-service
    container_name: shopkart-product-svc
    ports:
      - "3002:3002"
    environment:
      PORT: 3002
      MONGO_URL: mongodb://shopkart:secret123@mongodb:27017/shopkart_products?authSource=admin
      REDIS_URL: redis://redis:6379
      RABBITMQ_URL: amqp://shopkart:secret123@rabbitmq:5672
    depends_on:
      - mongodb
      - redis
      - rabbitmq
    restart: unless-stopped

  order-service:
    build: ./services/order-service
    container_name: shopkart-order-svc
    ports:
      - "3003:3003"
    environment:
      PORT: 3003
      DATABASE_URL: postgres://shopkart:secret123@postgres:5432/shopkart_orders
      RABBITMQ_URL: amqp://shopkart:secret123@rabbitmq:5672
      USER_SERVICE_URL: http://user-service:3001
      PRODUCT_SERVICE_URL: http://product-service:3002
    depends_on:
      postgres:
        condition: service_healthy
      rabbitmq:
        condition: service_healthy
    restart: unless-stopped

  payment-service:
    build: ./services/payment-service
    container_name: shopkart-payment-svc
    ports:
      - "3004:3004"
    environment:
      PORT: 3004
      DATABASE_URL: postgres://shopkart:secret123@postgres:5432/shopkart_payments
      RABBITMQ_URL: amqp://shopkart:secret123@rabbitmq:5672
      RAZORPAY_KEY: rzp_test_xxx
      RAZORPAY_SECRET: xxx
    depends_on:
      postgres:
        condition: service_healthy
      rabbitmq:
        condition: service_healthy
    restart: unless-stopped

  notification-service:
    build: ./services/notification-service
    container_name: shopkart-notif-svc
    ports:
      - "3005:3005"
    environment:
      PORT: 3005
      RABBITMQ_URL: amqp://shopkart:secret123@rabbitmq:5672
      SMTP_HOST: mailhog
      SMTP_PORT: 1025
    depends_on:
      rabbitmq:
        condition: service_healthy
    restart: unless-stopped

  # ===================================
  # DEV TOOLS
  # ===================================

  mailhog:
    image: mailhog/mailhog
    container_name: shopkart-mailhog
    ports:
      - "8025:8025"   # Web UI for captured emails
      - "1025:1025"   # SMTP

  # API Gateway (we'll build this in Chapter 6)
  # api-gateway:
  #   build: ./api-gateway
  #   ports:
  #     - "8080:8080"

volumes:
  postgres_data:
  mongo_data:
  rabbitmq_data:
```

### Running Everything

```powershell
# Start ALL services
docker-compose up -d

# See what's running
docker-compose ps

# Output:
# NAME                    STATUS    PORTS
# shopkart-postgres       Up        0.0.0.0:5432->5432/tcp
# shopkart-mongo          Up        0.0.0.0:27017->27017/tcp
# shopkart-redis          Up        0.0.0.0:6379->6379/tcp
# shopkart-rabbitmq       Up        0.0.0.0:5672->5672/tcp, 15672->15672/tcp
# shopkart-user-svc       Up        0.0.0.0:3001->3001/tcp
# shopkart-product-svc    Up        0.0.0.0:3002->3002/tcp
# shopkart-order-svc      Up        0.0.0.0:3003->3003/tcp
# shopkart-payment-svc    Up        0.0.0.0:3004->3004/tcp
# shopkart-notif-svc      Up        0.0.0.0:3005->3005/tcp
# shopkart-mailhog        Up        0.0.0.0:8025->8025/tcp

# View logs of specific service
docker-compose logs -f order-service

# Rebuild one service after code change
docker-compose up -d --build order-service

# Stop everything
docker-compose down

# Stop + delete all data (⚠️ nuclear option)
docker-compose down -v
```

---

## 🌐 Docker Networking — How Services Find Each Other

> [!tip] The Magic
> Inside Docker Compose, services can reach each other by **service name**. No IP addresses. No localhost.

```
From order-service container:
  ✅ http://user-service:3001/api/users/123    → Works!
  ✅ postgres://postgres:5432/shopkart_orders   → Works!
  ✅ amqp://rabbitmq:5672                       → Works!
  
  ❌ http://localhost:3001                       → WRONG (localhost = own container)
```

```mermaid
flowchart TD
    subgraph DockerNetwork["Docker Network: shopkart_default"]
        US["user-service<br/>IP: 172.18.0.5"]
        PS["product-service<br/>IP: 172.18.0.6"]
        OS["order-service<br/>IP: 172.18.0.7"]
        PG["postgres<br/>IP: 172.18.0.2"]
        RMQ["rabbitmq<br/>IP: 172.18.0.3"]
        RD["redis<br/>IP: 172.18.0.4"]
    end
    
    OS -->|"http://user-service:3001"| US
    OS -->|"postgres://postgres:5432"| PG
    OS -->|"amqp://rabbitmq:5672"| RMQ
    
    style DockerNetwork fill:#3b82f620,stroke:#3b82f6
```

> Docker Compose automatically creates a network and gives each service a DNS name matching its service name in the YAML. `user-service` resolves to that container's IP. This is why environment variables use `postgres` not `localhost`.

---

## 📦 Volumes — Persisting Data

```
Without volumes:
  docker-compose down → All Postgres data GONE. All RabbitMQ messages GONE.
  
With volumes:
  docker-compose down → Data lives in Docker volumes on your host.
  docker-compose up   → Same data, exactly where you left off.
```

```yaml
# Named volumes (managed by Docker)
volumes:
  postgres_data:    # Postgres stores data here
  mongo_data:       # MongoDB stores data here
  rabbitmq_data:    # RabbitMQ messages + config here
```

```powershell
# See all volumes
docker volume ls

# Inspect a volume
docker volume inspect shopkart_postgres_data

# Delete ALL volumes (lose all data)
docker volume prune
```

---

## 🏗️ Multi-Stage Builds — Production Optimization

For production, your image should be as small as possible. Multi-stage builds let you build in one stage and copy only the result to a final slim image.

```dockerfile
# services/order-service/Dockerfile — Production optimized

# === BUILD STAGE ===
FROM node:20-alpine AS builder

WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY src/ ./src/

# If using TypeScript:
# RUN npm run build

# === PRODUCTION STAGE ===
FROM node:20-alpine AS production

# Security: don't run as root
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

WORKDIR /app

# Copy only production deps
COPY package*.json ./
RUN npm ci --only=production && npm cache clean --force

# Copy built code from builder stage
COPY --from=builder /app/src ./src

# Non-root user
USER appuser

EXPOSE 3003

HEALTHCHECK --interval=30s --timeout=3s \
  CMD wget -qO- http://localhost:3003/health || exit 1

CMD ["node", "src/index.js"]
```

<table>
<tr><th>Build Type</th><th>Image Size</th><th>Why</th></tr>
<tr style="background:#ef444430"><td>Regular (node:20)</td><td>~1 GB</td><td>Full Debian, includes build tools, test deps</td></tr>
<tr style="background:#f59e0b30"><td>Alpine (node:20-alpine)</td><td>~180 MB</td><td>Minimal Linux, smaller but has all node deps</td></tr>
<tr style="background:#22c55e20"><td>Multi-stage + Alpine</td><td>~120 MB</td><td>No dev deps, no build artifacts, no cache</td></tr>
</table>

---

## 🛡️ Docker Best Practices

<table>
<tr><th>Practice</th><th>Why</th><th>Example</th></tr>
<tr style="background:#22c55e20"><td><strong>Use .dockerignore</strong></td><td>Don't copy node_modules, .git into image</td><td><code>node_modules<br/>.git<br/>.env</code></td></tr>
<tr style="background:#22c55e20"><td><strong>Non-root user</strong></td><td>Security — if container is compromised, attacker isn't root</td><td><code>USER appuser</code></td></tr>
<tr style="background:#22c55e20"><td><strong>Health checks</strong></td><td>Docker restarts unhealthy containers automatically</td><td><code>HEALTHCHECK CMD wget...</code></td></tr>
<tr style="background:#22c55e20"><td><strong>Pin versions</strong></td><td>node:20, not node:latest (builds must be reproducible)</td><td><code>FROM node:20-alpine</code></td></tr>
<tr style="background:#22c55e20"><td><strong>Layer caching</strong></td><td>Copy package.json before source code for fast rebuilds</td><td>COPY package*.json first</td></tr>
<tr style="background:#22c55e20"><td><strong>Multi-stage builds</strong></td><td>Production image has no dev tools, test files, or build cache</td><td>FROM builder → FROM production</td></tr>
<tr style="background:#ef444430"><td><strong>❌ Don't store secrets in image</strong></td><td>ENV in Dockerfile is visible in docker inspect</td><td>Use env vars or secrets manager</td></tr>
</table>

### .dockerignore

```
# .dockerignore
node_modules
npm-debug.log
.git
.gitignore
.env
.env.*
Dockerfile
docker-compose.yml
README.md
tests/
coverage/
.vscode/
```

---

## 🔥 Hot Reload in Development

You don't want to rebuild the image every time you change a line of code during development.

```yaml
# docker-compose.override.yml — automatically merged with docker-compose.yml
version: '3.8'

services:
  order-service:
    build:
      context: ./services/order-service
      dockerfile: Dockerfile.dev      # Development Dockerfile
    volumes:
      - ./services/order-service/src:/app/src    # Mount source code
    command: npx nodemon src/index.js             # Auto-restart on change
    environment:
      NODE_ENV: development
```

```dockerfile
# services/order-service/Dockerfile.dev
FROM node:20-alpine

WORKDIR /app
COPY package*.json ./
RUN npm install     # ALL deps including dev dependencies
COPY . .

# nodemon watches for file changes and auto-restarts
CMD ["npx", "nodemon", "src/index.js"]
```

> Now when you edit code on your host machine, the container picks it up instantly through the volume mount.

---

## 🧠 Docker Mental Model

```
Your Laptop
├── Docker Engine (runs containers)
│   ├── Network: shopkart_default
│   │   ├── Container: postgres → stores data in Volume: postgres_data
│   │   ├── Container: rabbitmq → stores data in Volume: rabbitmq_data
│   │   ├── Container: user-service → code from Image: shopkart/user-svc:v1
│   │   ├── Container: order-service → code from Image: shopkart/order-svc:v1
│   │   └── ...
│   ├── Volumes (persistent data on your disk)
│   └── Images (cached, reusable layers)
└── Your Code (mounted into containers via volumes in dev)
```

> [!info] 🗣️ Interview Answer
> "Docker solves the 'works on my machine' problem by packaging each service with its exact OS, runtime, and dependencies into a container. In our microservices setup, each service has its own Dockerfile and runs as an independent container. Docker Compose orchestrates all of them — one `docker-compose up` starts 6 services + Postgres + MongoDB + Redis + RabbitMQ with correct networking. Services communicate using Docker's DNS: `http://user-service:3001` resolves to the container's IP automatically. We use multi-stage builds for production (120MB images), volume mounts for development hot-reload, and health checks for automatic restart of failed services."

---

## ✅ Self-Test

- [ ] Can I write a Dockerfile from scratch for a Node.js service?
- [ ] Can I explain Docker layers and why copy order matters?
- [ ] Can I explain multi-stage builds and when to use them?
- [ ] Can I write a docker-compose.yml with 3+ services and a database?
- [ ] Can I explain how Docker networking works (service name = hostname)?
- [ ] Can I explain volumes and why they're needed?
- [ ] Can I set up hot-reload for development with Docker?

---

*← [[03-Your-First-Microservice]] | Next: [[05-Service-Communication]] →*
