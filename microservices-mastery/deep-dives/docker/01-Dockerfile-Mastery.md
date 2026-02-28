# 📝 Dockerfile Mastery — From First File to Production-Grade Builds

> **Prerequisites:** [[00-What-Is-Docker]] (Images, Containers, Layers concept)  
> **Level:** Beginner → Intermediate → Production-ready

---

## 🗣️ Story Continues — "Your Intern Just Pushed a 2GB Image"

Day 5 at ShopKart. The intern writes his first Dockerfile:

```dockerfile
FROM ubuntu:22.04
RUN apt-get update && apt-get install -y nodejs npm
COPY . .
RUN npm install
CMD ["node", "server.js"]
```

**Image size: 1.8GB.** The senior dev screams.

By the end of this chapter, you'll know:
- Why this is terrible
- How to write it correctly (50MB instead of 1.8GB)
- Every Dockerfile instruction and when to use it
- Multi-stage builds (production secret weapon)
- Layer caching strategies that save 10 minutes per build

---

## 📖 Every Dockerfile Instruction — The Complete Guide

### `FROM` — Choose Your Base Image

Every Dockerfile starts with `FROM`. It sets the **base image** — the starting layer.

```dockerfile
# Full OS (big, has everything)
FROM ubuntu:22.04        # ~77MB
FROM debian:bookworm     # ~124MB

# Slim versions (smaller, most things removed)
FROM node:18-slim        # ~200MB
FROM python:3.11-slim    # ~130MB

# Alpine (tiny Linux distro — ~5MB)
FROM node:18-alpine      # ~120MB ← Best for Node.js
FROM python:3.11-alpine  # ~50MB

# Distroless (Google's minimal images — no shell, no package manager)
FROM gcr.io/distroless/nodejs18  # ~120MB, ultra-secure

# Scratch (literally empty — for compiled languages)
FROM scratch             # 0MB — you bring EVERYTHING
```

**How to choose:**

<table>
<tr><th>Base Image</th><th>Size</th><th>When to Use</th><th>Verdict</th></tr>
<tr><td><code>ubuntu/debian</code></td><td style="background:#ef444430">Large</td><td>Need apt-get, system tools, debugging</td><td>Dev only</td></tr>
<tr><td><code>*-slim</code></td><td style="background:#f59e0b30">Medium</td><td>Need some system libs but want smaller</td><td>Good default</td></tr>
<tr><td><code>*-alpine</code></td><td style="background:#22c55e20">Small</td><td>Most cases. Tiny footprint.</td><td>Recommended</td></tr>
<tr><td><code>distroless</code></td><td style="background:#22c55e20">Small</td><td>Production. No shell = no attacker shell access</td><td>Best for prod</td></tr>
<tr><td><code>scratch</code></td><td style="background:#22c55e20">Tiny</td><td>Go/Rust compiled binaries</td><td>Advanced</td></tr>
</table>

> [!warning] ⚠️ Alpine Gotcha
> Alpine uses `musl` instead of `glibc`. Some native Node.js modules (like `bcrypt`, `sharp`) might need extra setup. If you hit weird errors, try `-slim` instead.

---

### `WORKDIR` — Set Your Working Directory

```dockerfile
WORKDIR /app
```

- Creates `/app` if it doesn't exist
- All subsequent `COPY`, `RUN`, `CMD` happen relative to this directory
- Like doing `cd /app` but persistent

**DON'T do this:**
```dockerfile
# Bad — running commands from root, files scattered everywhere
COPY . /my-app
RUN cd /my-app && npm install    # cd doesn't persist!
```

**DO this:**
```dockerfile
# Good — clean, organized
WORKDIR /app
COPY . .
RUN npm install
```

---

### `COPY` vs `ADD` — Getting Files Into the Image

```dockerfile
# COPY — straightforward file copy
COPY package.json .            # Copy one file
COPY package.json package-lock.json ./  # Copy multiple files
COPY . .                       # Copy everything from build context
COPY src/ ./src/               # Copy a directory

# ADD — like COPY but with superpowers (usually unnecessary)
ADD https://example.com/file.tar.gz /app/   # Downloads URLs
ADD archive.tar.gz /app/                     # Auto-extracts archives
```

**Rule:** Always use `COPY` unless you specifically need `ADD`'s URL download or auto-extract. `COPY` is more explicit and predictable.

---

### `RUN` — Execute Commands During Build

```dockerfile
# Each RUN creates a new layer
RUN npm install
RUN apt-get update
RUN apt-get install -y curl

# Better — chain commands to reduce layers
RUN apt-get update && \
    apt-get install -y curl wget && \
    rm -rf /var/lib/apt/lists/*    # Clean up to reduce layer size
```

**Why chaining matters:**

```
Bad (3 layers, 150MB):          Good (1 layer, 50MB):
Layer 3: rm -rf /cache (0MB)    Layer 1: install + cleanup (50MB)
Layer 2: install stuff (100MB)  
Layer 1: update cache (50MB)    ← Old layers still exist!
```

Even though you delete in Layer 3, Layers 1+2 still contain the data. Docker layers are **additive** — deleted files still take space in earlier layers.

---

### `CMD` vs `ENTRYPOINT` — What Runs When Container Starts

This confuses everyone. Here's the clear explanation:

**`CMD`** — Default command (can be overridden)
```dockerfile
CMD ["node", "server.js"]

# User can override:
docker run my-app                    # Runs: node server.js
docker run my-app node test.js       # Runs: node test.js (CMD overridden!)
```

**`ENTRYPOINT`** — Fixed command (always runs)
```dockerfile
ENTRYPOINT ["node"]
CMD ["server.js"]

# User can only override CMD part:
docker run my-app                    # Runs: node server.js
docker run my-app test.js            # Runs: node test.js
docker run my-app --version          # Runs: node --version
```

**When to use what:**

| Scenario | Use | Example |
|:---|:---|:---|
| Regular app | `CMD` | `CMD ["node", "server.js"]` |
| CLI tool wrapped in Docker | `ENTRYPOINT` + `CMD` | `ENTRYPOINT ["npm"]` `CMD ["start"]` |
| Need to always run a startup script | `ENTRYPOINT` | `ENTRYPOINT ["./docker-entrypoint.sh"]` |

**Shell form vs Exec form:**
```dockerfile
# Exec form (preferred — runs directly, PID 1, receives signals properly)
CMD ["node", "server.js"]

# Shell form (runs through /bin/sh -c, doesn't receive SIGTERM properly!)
CMD node server.js
```

> [!danger] Always use exec form `["command", "arg"]` in production
> Shell form spawns a shell process → your app runs as a child → `docker stop` sends SIGTERM to shell, NOT your app → your app never shuts down gracefully → Docker kills it after 10 seconds.

---

### `EXPOSE` — Document the Port

```dockerfile
EXPOSE 3000
```

**`EXPOSE` does NOT actually publish the port.** It's documentation — a note saying "this container listens on port 3000." You still need `-p` when running:

```bash
docker run -p 3000:3000 my-app    # Actually maps the port
```

Think of `EXPOSE` as a comment for humans and tools.

---

### `ENV` — Environment Variables

```dockerfile
ENV NODE_ENV=production
ENV PORT=3000
ENV DATABASE_URL=postgres://localhost:5432/shopkart
```

- Available during build AND when container runs
- Can be overridden at runtime: `docker run -e PORT=4000 my-app`

**For secrets (passwords, API keys) — NEVER use `ENV`!**
```dockerfile
# TERRIBLE — password baked into image, visible to anyone with the image
ENV DB_PASSWORD=supersecret123   # ❌ NEVER DO THIS

# Instead, pass at runtime:
docker run -e DB_PASSWORD=supersecret123 my-app    # ✅
# Or use Docker secrets / .env files
```

---

### `ARG` — Build-time Variables

```dockerfile
ARG NODE_VERSION=18
FROM node:${NODE_VERSION}-alpine

ARG BUILD_DATE
RUN echo "Built on ${BUILD_DATE}"
```

- Only available during `docker build` (NOT at runtime)
- Set with: `docker build --build-arg NODE_VERSION=20 .`

| Feature | `ENV` | `ARG` |
|:---|:---|:---|
| Available during build | ✅ | ✅ |
| Available at runtime | ✅ | ❌ |
| Visible in image layers | ✅ | ✅ (don't put secrets!) |
| Override at runtime | `docker run -e` | N/A |
| Override at build | N/A | `docker build --build-arg` |

---

### `USER` — Don't Run as Root

```dockerfile
# Create a non-root user
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

# Switch to non-root user
USER appuser

# All subsequent commands run as appuser
COPY --chown=appuser:appgroup . .
CMD ["node", "server.js"]
```

**Why?** If someone exploits your app inside the container, they're `appuser` (limited permissions), not `root`. This is a **security best practice** for production.

---

### `.dockerignore` — What NOT to Copy

Create a `.dockerignore` file (like `.gitignore`):

```gitignore
# .dockerignore
node_modules        # Don't copy local node_modules (npm install runs in container)
npm-debug.log
.git                # Git history is useless in the image
.env                # Secrets! Never bake into image
.env.*
Dockerfile          # The Dockerfile itself isn't needed
docker-compose.yml
.dockerignore
README.md
.vscode
coverage
.nyc_output
dist                # Build output (we'll build fresh in container)
```

**Without `.dockerignore`:** `COPY . .` copies EVERYTHING — including `node_modules` (500MB), `.git` (could be huge), secrets. Image bloats to gigabytes.

---

## 🧪 Building Our First Dockerfile — Step by Step

Let's build a real Express.js app:

**The app (`server.js`):**
```javascript
const express = require('express');
const app = express();
const PORT = process.env.PORT || 3000;

app.get('/', (req, res) => {
  res.json({ 
    message: 'Hello from ShopKart!',
    environment: process.env.NODE_ENV || 'development',
    version: process.env.APP_VERSION || '1.0.0'
  });
});

app.get('/health', (req, res) => {
  res.json({ status: 'healthy', uptime: process.uptime() });
});

app.listen(PORT, () => {
  console.log(`ShopKart API running on port ${PORT}`);
});
```

**The Dockerfile:**
```dockerfile
# === Stage: Production Image ===
FROM node:18-alpine

# Set working directory
WORKDIR /app

# Copy dependency files FIRST (for layer caching)
COPY package.json package-lock.json ./

# Install dependencies
RUN npm ci --only=production

# Copy application code
COPY . .

# Set environment
ENV NODE_ENV=production
ENV PORT=3000

# Document the port
EXPOSE 3000

# Create non-root user
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser

# Start the application
CMD ["node", "server.js"]
```

**Build and run:**
```bash
# Build the image (. = current directory as build context)
docker build -t shopkart-api:1.0 .

# Run a container from the image
docker run -d -p 3000:3000 --name shopkart shopkart-api:1.0

# Test it
curl http://localhost:3000
# {"message":"Hello from ShopKart!","environment":"production","version":"1.0.0"}

curl http://localhost:3000/health
# {"status":"healthy","uptime":5.123}
```

---

## ⚡ Layer Caching — The #1 Speed Optimization

**The Rule:** Docker caches each layer. If the instruction + input haven't changed, Docker reuses the cached layer. But **if one layer changes, ALL layers below it are invalidated.**

```dockerfile
# ❌ BAD ORDER — any code change invalidates npm install
FROM node:18-alpine
WORKDIR /app
COPY . .                    # ← Copies EVERYTHING including code
RUN npm ci --only=production  # ← Reinstalls even if only code changed!
CMD ["node", "server.js"]
```

```
Change server.js →
  COPY . . CHANGED → cache miss →
  RUN npm ci → must reinstall → 2 MINUTES wasted!
```

```dockerfile
# ✅ GOOD ORDER — package.json changes rarely, code changes often
FROM node:18-alpine
WORKDIR /app
COPY package.json package-lock.json ./   # ← Changes rarely
RUN npm ci --only=production             # ← Cached if package.json unchanged!
COPY . .                                 # ← Only this layer rebuilds
CMD ["node", "server.js"]
```

```
Change server.js →
  COPY package.json → unchanged → CACHED ✅
  RUN npm ci → unchanged → CACHED ✅ (saves 2 minutes!)
  COPY . . → changed → rebuild (instant)
```

> [!tip] 🎯 Golden Rule
> **Copy things that change LEAST first, things that change MOST last.**
> 
> Order: base image → system deps → language deps → config → code

---

## 🏭 Multi-Stage Builds — The Production Weapon

**Problem:** Build tools, dev dependencies, source code — none of this belongs in your production image. But you need it to BUILD the app.

**Solution:** Multi-stage builds — use one stage to build, another to run.

### Example: Node.js with TypeScript

```dockerfile
# ==================================
# STAGE 1: Build (has everything)
# ==================================
FROM node:18-alpine AS builder

WORKDIR /app

# Install ALL dependencies (including devDependencies like typescript)
COPY package.json package-lock.json ./
RUN npm ci

# Copy source code and build
COPY tsconfig.json ./
COPY src/ ./src/
RUN npm run build          # tsc → compiles to /app/dist/

# ==================================
# STAGE 2: Production (minimal)
# ==================================
FROM node:18-alpine AS production

WORKDIR /app

# Install ONLY production dependencies
COPY package.json package-lock.json ./
RUN npm ci --only=production && npm cache clean --force

# Copy ONLY the compiled JavaScript from builder stage
COPY --from=builder /app/dist ./dist

# Security: non-root user
RUN addgroup -S app && adduser -S app -G app
USER app

ENV NODE_ENV=production
EXPOSE 3000

CMD ["node", "dist/server.js"]
```

**What happens:**

```
Stage 1 (builder):                    Stage 2 (production):
├── node_modules (ALL deps) ~300MB    ├── node_modules (prod only) ~80MB
├── src/ (TypeScript source)          ├── dist/ (compiled JS only)
├── tsconfig.json                     └── CMD node dist/server.js
├── typescript compiler               
└── Other dev tools                   ← None of this makes it to production!

Builder image: ~500MB (discarded)     Final image: ~120MB ✅
```

### Example: Go Application (even more dramatic)

```dockerfile
# Build stage
FROM golang:1.21-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o server .

# Production stage — FROM SCRATCH (empty!)
FROM scratch
COPY --from=builder /app/server /server
EXPOSE 8080
ENTRYPOINT ["/server"]
```

```
Builder image: ~800MB
Final image: ~12MB (just the compiled binary!) 🤯
```

---

## 🎯 Complete Production Dockerfile Template

Here's what a real production Dockerfile looks like at ShopKart:

```dockerfile
# ============================================
# ShopKart Order Service — Production Dockerfile
# ============================================

# --- Build Stage ---
FROM node:18-alpine AS builder

# Security: avoid running npm as root where possible
WORKDIR /build

# Layer cache: dependencies first
COPY package.json package-lock.json ./
RUN npm ci

# Build application
COPY tsconfig.json ./
COPY src/ ./src/
RUN npm run build
RUN npm prune --production    # Remove devDependencies after build

# --- Production Stage ---
FROM node:18-alpine

# Metadata
LABEL maintainer="team@shopkart.io"
LABEL description="Order Service"
LABEL version="1.0.0"

# Install security updates + tini for proper signal handling
RUN apk update && \
    apk upgrade && \
    apk add --no-cache tini && \
    rm -rf /var/cache/apk/*

# Create non-root user
RUN addgroup -S shopkart && adduser -S order-svc -G shopkart

WORKDIR /app

# Copy only what's needed from builder
COPY --from=builder --chown=order-svc:shopkart /build/node_modules ./node_modules
COPY --from=builder --chown=order-svc:shopkart /build/dist ./dist
COPY --from=builder --chown=order-svc:shopkart /build/package.json ./

# Environment
ENV NODE_ENV=production
ENV PORT=3000

# Switch to non-root
USER order-svc

# Document port
EXPOSE 3000

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD wget -q --spider http://localhost:3000/health || exit 1

# Use tini as PID 1 (handles zombie processes + signal forwarding)
ENTRYPOINT ["/sbin/tini", "--"]

# Start application
CMD ["node", "dist/server.js"]
```

### What Makes This Production-Grade?

| Feature | Why It Matters |
|:---|:---|
| **Multi-stage** | Final image has no build tools, dev deps, source code |
| **`npm ci`** | Deterministic installs from lock file (not `npm install`) |
| **Non-root user** | Security — compromised app can't modify system files |
| **`tini`** | Proper PID 1 that forwards signals and reaps zombie processes |
| **`HEALTHCHECK`** | Docker knows if your app is actually healthy (not just running) |
| **`apk upgrade`** | Patches known vulnerabilities in base image |
| **`LABEL`** | Metadata for image management |
| **`--chown`** | Files owned by non-root user |
| **Layer ordering** | Dependencies cached, code layer rebuilds fast |

---

## 🔥 Common Mistakes & Fixes

### Mistake 1: `npm install` in production
```dockerfile
# ❌ Bad — might install different versions than your lockfile
RUN npm install

# ✅ Good — installs exactly what's in package-lock.json
RUN npm ci --only=production
```

### Mistake 2: Running as root
```dockerfile
# ❌ Default is root — security risk
CMD ["node", "server.js"]

# ✅ Create and switch to non-root user
RUN addgroup -S app && adduser -S app -G app
USER app
CMD ["node", "server.js"]
```

### Mistake 3: No .dockerignore
```bash
# Without .dockerignore, COPY . . includes:
node_modules/     # 500MB — npm ci will install anyway!
.git/             # Potentially huge
.env              # YOUR SECRETS!
coverage/         # Test artifacts
```

### Mistake 4: Using `latest` tag
```dockerfile
# ❌ "latest" changes — your build might break tomorrow
FROM node:latest

# ✅ Pin to specific version
FROM node:18.19-alpine
```

### Mistake 5: Huge, unoptimized images

```
Intern's image:                    Production image:
FROM ubuntu:22.04      (77MB)     FROM node:18-alpine   (50MB)
+ apt install nodejs   (200MB)    + npm ci --prod       (30MB) 
+ npm install (all)    (300MB)    + compiled dist/      (2MB)
+ source code          (50MB)     ─────────────────────
+ node_modules dev     (500MB)    Total: ~82MB ✅
+ .git                 (100MB)
─────────────────────
Total: ~1.2GB ❌
```

---

## 🧠 Interview Quick-Fire

> **Q: What's the difference between CMD and ENTRYPOINT?**  
> CMD sets default command that can be overridden. ENTRYPOINT sets a fixed command — arguments passed at runtime are appended to it. Use ENTRYPOINT when your container IS a specific tool.

> **Q: How would you optimize a Docker image for production?**  
> Multi-stage builds (separate build and runtime stages), Alpine base images, proper layer ordering for cache efficiency, `.dockerignore` to exclude unnecessary files, non-root user, only production dependencies.

> **Q: What is layer caching and how do you optimize it?**  
> Each Dockerfile instruction creates a cached layer. If an instruction's input hasn't changed, Docker reuses the cache. Order instructions from least-frequently-changing to most-frequently-changing. Copy `package.json` before source code so dependency install is cached.

> **Q: Why shouldn't you run containers as root?**  
> If an attacker exploits a vulnerability in your app, they'd have root access inside the container. While container isolation exists, running as non-root adds defense-in-depth. It's a security best practice — principle of least privilege.

---

## ✅ Self-Check Before Moving On

- [ ] I can write a Dockerfile from memory for a Node.js app
- [ ] I understand every instruction: FROM, WORKDIR, COPY, RUN, CMD, ENTRYPOINT, EXPOSE, ENV, ARG, USER
- [ ] I know why layer ordering matters for caching
- [ ] I can explain multi-stage builds and why they're used
- [ ] I know the difference between `CMD` and `ENTRYPOINT`
- [ ] I always use `.dockerignore`
- [ ] I never run as root in production

---

**Next:** [[02-Docker-CLI-And-Workflows]] — Master Every Docker Command You'll Ever Need
