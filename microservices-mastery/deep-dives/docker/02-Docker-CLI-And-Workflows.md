# 🖥️ Docker CLI & Workflows — Every Command You'll Actually Use

> **Prerequisites:** [[00-What-Is-Docker]], [[01-Dockerfile-Mastery]]  
> **Level:** Beginner → Everyday Proficiency

---

## 🗣️ The Mindset

Think of Docker CLI like Git — you don't need to memorize 200 commands. You need 15-20 commands that you use 95% of the time, and know how to find the rest.

---

## 🏗️ Image Commands

### Building Images

```bash
# Basic build (. = build context = current directory)
docker build -t my-app .

# Build with a specific tag
docker build -t my-app:1.0.0 .

# Build with a specific Dockerfile
docker build -f Dockerfile.production -t my-app:prod .

# Build with build arguments
docker build --build-arg NODE_VERSION=20 -t my-app .

# Build with no cache (fresh build, useful for debugging)
docker build --no-cache -t my-app .

# Build for a specific platform (useful on Apple Silicon M1/M2)
docker build --platform linux/amd64 -t my-app .
```

**Tag naming conventions:**
```bash
# Format: registry/organization/image-name:tag
docker build -t my-app:latest .                   # Local use
docker build -t my-app:1.2.3 .                    # Semantic versioning
docker build -t shopkart/order-service:1.0.0 .    # Organization prefix
docker build -t ghcr.io/shopkart/api:v2.1 .       # GitHub Container Registry
```

### Listing & Managing Images

```bash
# List all images
docker images
# Or
docker image ls

# Output:
# REPOSITORY    TAG       IMAGE ID       CREATED         SIZE
# my-app        1.0.0     a1b2c3d4e5f6   2 hours ago     82MB
# node          18-alpine 7f8a9b0c1d2e   3 days ago      175MB

# Filter images
docker images --filter "reference=my-app*"

# Remove an image
docker rmi my-app:1.0.0
# Or
docker image rm my-app:1.0.0

# Remove ALL unused images (dangling = untagged)
docker image prune

# Nuclear option — remove ALL images not being used by a container
docker image prune -a
```

### Understanding Image Layers

```bash
# See the layers in an image
docker history my-app:1.0.0

# Output:
# IMAGE          CREATED       CREATED BY                                      SIZE
# a1b2c3d4e5f6   2 hours ago   CMD ["node" "server.js"]                        0B
# 5e6f7a8b9c0d   2 hours ago   COPY . .                                        1.5MB
# 1a2b3c4d5e6f   2 hours ago   RUN npm ci --only=production                    30MB
# 9f8e7d6c5b4a   2 hours ago   COPY package.json package-lock.json ./          150KB
# ...            ...           FROM node:18-alpine                              175MB

# Inspect detailed image info (env vars, layers, ports, etc.)
docker inspect my-app:1.0.0

# Just get specific info with Go templates
docker inspect --format='{{.Config.ExposedPorts}}' my-app:1.0.0
```

---

## 📦 Container Lifecycle Commands

### The Container Lifecycle

```mermaid
graph LR
    A[Image] -->|docker create| B[Created]
    B -->|docker start| C[Running]
    A -->|docker run| C
    C -->|docker pause| D[Paused]
    D -->|docker unpause| C
    C -->|docker stop| E[Stopped]
    E -->|docker start| C
    E -->|docker rm| F[Removed]
    C -->|docker kill| E
    
    style A fill:#3b82f620,stroke:#3b82f6
    style C fill:#22c55e20,stroke:#22c55e
    style D fill:#f59e0b30,stroke:#f59e0b
    style E fill:#ef444430,stroke:#ef4444
    style F fill:#64748b30,stroke:#64748b
```

### Running Containers

```bash
# Run a container (pull image if needed + create + start)
docker run my-app:1.0.0

# Run in background (detached)
docker run -d my-app:1.0.0

# Run with port mapping
docker run -d -p 3000:3000 my-app:1.0.0

# Run with a name (easier to reference later)
docker run -d -p 3000:3000 --name order-service my-app:1.0.0

# Run with environment variables
docker run -d \
  -p 3000:3000 \
  -e NODE_ENV=production \
  -e DB_HOST=postgres \
  -e DB_PASSWORD=secret123 \
  --name order-service \
  my-app:1.0.0

# Run with env file (cleaner for many variables)
docker run -d -p 3000:3000 --env-file .env --name order-service my-app:1.0.0

# Run with auto-restart
docker run -d --restart=unless-stopped -p 3000:3000 my-app:1.0.0

# Run and auto-remove when container stops (great for one-off tasks)
docker run --rm my-app:1.0.0 node scripts/migrate.js

# Run interactive (get a shell inside)
docker run -it --rm node:18-alpine sh
```

**Restart policies:**

| Policy | Behavior |
|:---|:---|
| `no` | Never restart (default) |
| `always` | Always restart, even after reboot |
| `unless-stopped` | Restart unless you explicitly `docker stop` |
| `on-failure:5` | Restart on error, max 5 attempts |

### Managing Running Containers

```bash
# List running containers
docker ps

# Output:
# CONTAINER ID   IMAGE         STATUS          PORTS                    NAMES
# a1b2c3d4e5f6   my-app:1.0   Up 5 minutes    0.0.0.0:3000->3000/tcp   order-service

# List ALL containers (including stopped)
docker ps -a

# Stop a container (sends SIGTERM → waits 10s → SIGKILL)
docker stop order-service

# Stop with custom timeout
docker stop -t 30 order-service    # Wait 30 seconds before killing

# Start a stopped container
docker start order-service

# Restart a container
docker restart order-service

# Kill immediately (SIGKILL — no graceful shutdown)
docker kill order-service

# Remove a stopped container
docker rm order-service

# Force remove a running container (stop + rm)
docker rm -f order-service

# Remove ALL stopped containers
docker container prune
```

### Looking Inside Containers

```bash
# View logs
docker logs order-service

# Follow logs in real-time (like tail -f)
docker logs -f order-service

# Last 100 lines + follow
docker logs --tail 100 -f order-service

# Logs with timestamps
docker logs -t order-service

# Execute a command inside a RUNNING container
docker exec order-service ls /app

# Get an interactive shell inside a running container (debugging!)
docker exec -it order-service sh

# Inside the shell, you can:
#   ls /app
#   cat /app/package.json
#   node -e "console.log(process.env)"
#   wget -qO- http://localhost:3000/health
#   exit

# See resource usage (CPU, memory, network)
docker stats

# Output (live updating):
# CONTAINER    CPU %     MEM USAGE / LIMIT     MEM %
# order-svc    0.15%     45.2MiB / 7.77GiB     0.57%
# postgres     0.08%     65.3MiB / 7.77GiB     0.82%

# See processes running inside a container
docker top order-service

# Copy files between host and container
docker cp order-service:/app/logs/error.log ./debug/    # Container → Host
docker cp ./fix.js order-service:/app/fix.js            # Host → Container

# Inspect container details (IP address, env vars, volumes, etc.)
docker inspect order-service

# Get just the IP address
docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' order-service
```

---

## 💾 Volumes — Persistent Storage

**The problem:** Containers are ephemeral. Stop a container, all data inside it is gone.  
**The solution:** Volumes — storage that lives outside the container.

### Three Types of Mounts

```
┌────────────────────────────────────────────┐
│            Your Host Machine               │
│                                            │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐ │
│  │  Bind    │  │ Named    │  │  tmpfs   │ │
│  │  Mount   │  │ Volume   │  │  Mount   │ │
│  │(your dir)│  │(Docker   │  │(RAM only)│ │
│  │          │  │ managed) │  │          │ │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘ │
│       │              │              │       │
├───────┼──────────────┼──────────────┼───────┤
│  Container filesystem                       │
│       │              │              │       │
│  /app/data      /var/lib/pg     /tmp/cache  │
└────────────────────────────────────────────┘
```

### Named Volumes (Recommended)

```bash
# Create a named volume
docker volume create shopkart-db-data

# Run with a named volume
docker run -d \
  -v shopkart-db-data:/var/lib/postgresql/data \
  -p 5432:5432 \
  postgres:15

# List volumes
docker volume ls

# Inspect a volume
docker volume inspect shopkart-db-data

# Remove a volume (careful — data is deleted!)
docker volume rm shopkart-db-data

# Remove ALL unused volumes
docker volume prune
```

### Bind Mounts (Development — map host directory)

```bash
# Mount current directory into /app (great for development with hot reload)
docker run -d \
  -v $(pwd):/app \
  -v /app/node_modules \   # Don't overwrite container's node_modules
  -p 3000:3000 \
  my-app:dev

# On Windows PowerShell, use ${PWD} instead of $(pwd)
docker run -d -v ${PWD}:/app -p 3000:3000 my-app:dev
```

**Bind mount for dev = live reload.** You edit `server.js` on your laptop → the change appears instantly inside the container → nodemon picks it up and restarts.

### When to Use What

<table>
<tr><th>Type</th><th>Use Case</th><th>Persists?</th><th>Example</th></tr>
<tr><td style="background:#22c55e20"><b>Named Volume</b></td><td>Database data, uploads</td><td>Yes (Docker manages)</td><td><code>-v pgdata:/var/lib/postgresql/data</code></td></tr>
<tr><td style="background:#3b82f620"><b>Bind Mount</b></td><td>Development (hot reload)</td><td>Yes (your filesystem)</td><td><code>-v $(pwd)/src:/app/src</code></td></tr>
<tr><td style="background:#f59e0b30"><b>tmpfs Mount</b></td><td>Temp files, secrets</td><td>No (RAM only)</td><td><code>--tmpfs /tmp</code></td></tr>
</table>

---

## 🌐 Networking

### Default Networks

```bash
# List networks
docker network ls

# Output:
# NETWORK ID     NAME      DRIVER    SCOPE
# a1b2c3d4e5f6   bridge    bridge    local   ← Default
# 9f8e7d6c5b4a   host      host      local
# 3c4d5e6f7a8b   none      null      local
```

| Network | Behavior |
|:---|:---|
| **bridge** | Default. Containers can talk to each other by IP (not name) |
| **host** | Container uses host's network directly (no port mapping needed) |
| **none** | No network access |

### Custom Networks (What You Should Use)

```bash
# Create a custom network
docker network create shopkart-network

# Run containers on the same network
docker run -d --network shopkart-network --name postgres postgres:15
docker run -d --network shopkart-network --name order-service my-app:1.0

# Now order-service can reach postgres BY NAME:
# Connection URL: postgres://postgres:5432/shopkart
# Docker DNS resolves "postgres" → container's IP automatically!
```

**Why custom networks?**
1. **DNS resolution** — containers can reach each other by name (`postgres`, not `172.18.0.2`)
2. **Isolation** — only containers on the same network can talk
3. **No `--link` needed** — `--link` is deprecated

```
Custom Network: shopkart-network
┌──────────────────────────────────────┐
│  order-service ←→ postgres           │  ← Can talk by name
│  order-service ←→ redis              │
│  payment-service ←→ postgres         │
└──────────────────────────────────────┘

Default Bridge:
┌──────────────────────────────────────┐
│  random-container (isolated)         │  ← Can only talk by IP
└──────────────────────────────────────┘
```

```bash
# Connect a running container to a network
docker network connect shopkart-network existing-container

# Disconnect
docker network disconnect shopkart-network existing-container

# Inspect network (see which containers are connected)
docker network inspect shopkart-network

# Remove network
docker network rm shopkart-network
```

---

## 🧹 Cleanup Commands — "My Disk Is Full"

Docker eats disk space over time. Here's how to clean up:

```bash
# See how much space Docker is using
docker system df

# Output:
# TYPE            TOTAL     ACTIVE    SIZE      RECLAIMABLE
# Images          15        4         3.2GB     2.1GB (65%)
# Containers      8         3         150MB     100MB
# Local Volumes   5         2         800MB     500MB
# Build Cache     -         -         1.5GB     1.5GB

# Remove stopped containers
docker container prune

# Remove unused images
docker image prune        # Only dangling (untagged)
docker image prune -a     # ALL unused images

# Remove unused volumes (careful with data!)
docker volume prune

# Remove unused networks
docker network prune

# NUCLEAR OPTION — remove everything unused
docker system prune -a --volumes

# This removes:
# - All stopped containers
# - All unused networks
# - All unused images (not just dangling)
# - All unused volumes
# - All build cache
```

> [!warning] ⚠️ `docker system prune -a --volumes`
> This is the "delete everything" button. Great for cleaning up dev machines, DANGEROUS if you have important data in volumes. Always check `docker volume ls` first.

---

## 🔄 Daily Developer Workflow

### Morning Setup
```bash
# Start your development stack
docker compose up -d

# Check everything is healthy
docker compose ps

# Tail logs from all services
docker compose logs -f
```

### During Development
```bash
# Rebuild after changing Dockerfile or dependencies
docker compose up -d --build order-service

# Shell into a service to debug
docker exec -it order-service sh

# View logs for one service
docker compose logs -f order-service

# Restart a misbehaving service
docker compose restart order-service
```

### Running One-Off Commands
```bash
# Run database migrations
docker exec order-service node scripts/migrate.js

# Run tests inside the container
docker exec order-service npm test

# Open a psql shell
docker exec -it postgres psql -U shopkart
```

### End of Day
```bash
# Stop everything
docker compose down

# Stop and remove volumes (fresh start tomorrow)
docker compose down -v
```

---

## 📋 Command Cheatsheet — Pin This

| Action | Command |
|:---|:---|
| **Build image** | `docker build -t name:tag .` |
| **Run container** | `docker run -d -p 3000:3000 --name app image` |
| **List running** | `docker ps` |
| **List all** | `docker ps -a` |
| **Stop** | `docker stop container_name` |
| **Remove** | `docker rm container_name` |
| **View logs** | `docker logs -f container_name` |
| **Shell into** | `docker exec -it container_name sh` |
| **Copy file out** | `docker cp container:/path ./local` |
| **List images** | `docker images` |
| **Remove image** | `docker rmi image:tag` |
| **Create volume** | `docker volume create vol_name` |
| **Create network** | `docker network create net_name` |
| **Clean everything** | `docker system prune -a` |
| **Disk usage** | `docker system df` |
| **Resource stats** | `docker stats` |

---

## ✅ Self-Check Before Moving On

- [ ] I can build an image and run a container from memory
- [ ] I know how to view logs, exec into containers, and debug
- [ ] I understand Named Volumes (database data) vs Bind Mounts (dev hot reload)
- [ ] I can create a custom network and explain why it's better than default bridge
- [ ] I know how to clean up Docker resources when disk gets full
- [ ] I'm comfortable with the daily developer workflow

---

**Next:** [[03-Docker-Compose-From-Zero]] — Orchestrating Multiple Containers Like a Pro
