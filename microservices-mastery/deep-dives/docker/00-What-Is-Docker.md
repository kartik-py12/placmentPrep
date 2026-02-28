# 🐳 What Is Docker? — From Zero to "Oh, That's Why Everyone Uses It"

> **Reading path:** `00 → 01 → 02 → 03 → 04`  
> This is file 00. Start here if you've never touched Docker.

---

## 🗣️ The Story — "It Works on My Machine"

It's your first week as an intern at ShopKart. You clone the repo, run `npm install`, and... 47 errors. The senior dev comes over, looks at your screen, and says:

> "Oh, you need Node 18, not 20. Also install PostgreSQL 15, Redis 7, and make sure your MongoDB is running on port 27017. Also set these 12 environment variables..."

Two hours later, it still doesn't work. The senior dev says the magic words:

> **"It works on my machine."**

This is the problem Docker solves.

---

## 🎯 What Is Docker, Really?

**Docker is a tool that packages your application AND everything it needs to run (OS libraries, language runtime, dependencies, configs) into a single portable unit called a container.**

Think of it like this:

| Analogy | Without Docker | With Docker |
|:---|:---|:---|
| **Shipping** | You send loose items — some break, some get lost | You put everything in a **shipping container** — it arrives exactly as packed |
| **Cooking** | "Buy these 30 ingredients, use THIS brand of flour..." | You get a **meal kit** — everything pre-measured, guaranteed to work |
| **Gaming** | "Install DirectX 9, Visual C++ 2015, .NET 3.5..." | You get a **self-contained game** that just runs |

> [!info] 🗣️ Interview Answer
> "Docker is a containerization platform that packages applications with their dependencies into lightweight, portable containers. These containers run consistently across any environment — dev, staging, production — eliminating the 'it works on my machine' problem."

---

## 🤔 Container vs Virtual Machine — The Interview Classic

This is asked in **every** interview. Let's nail it.

### Virtual Machine (VM)

A VM is like renting an **entire apartment** in a building:
- You get your own kitchen, bathroom, living room (full OS)
- Heavy — each apartment has its own plumbing, electrical (OS kernel)
- Slow to start — furnishing a whole apartment takes time
- Uses a **hypervisor** (VMware, VirtualBox) to manage apartments

```
┌──────────────────────────────────────────┐
│              Your Computer               │
├──────────────────────────────────────────┤
│             Hypervisor (VMware)          │
├────────────┬────────────┬────────────────┤
│    VM 1    │    VM 2    │     VM 3       │
│ ┌────────┐ │ ┌────────┐ │ ┌────────────┐ │
│ │ App A  │ │ │ App B  │ │ │   App C    │ │
│ ├────────┤ │ ├────────┤ │ ├────────────┤ │
│ │ Node18 │ │ │Python3 │ │ │  Java 17   │ │
│ ├────────┤ │ ├────────┤ │ ├────────────┤ │
│ │Ubuntu  │ │ │ CentOS │ │ │  Debian    │ │ ← Full OS each!
│ │ (2GB)  │ │ │ (2GB)  │ │ │  (2GB)     │ │
│ └────────┘ │ └────────┘ │ └────────────┘ │
└────────────┴────────────┴────────────────┘
Total overhead: ~6GB just for operating systems
```

### Container (Docker)

A container is like renting a **co-working desk** in a shared office:
- You get your own desk and locker (isolated filesystem)
- Share the building's plumbing and electrical (host OS kernel)
- Super fast to set up — just bring your laptop
- Uses the **Docker Engine** to manage desks

```
┌──────────────────────────────────────────┐
│              Your Computer               │
├──────────────────────────────────────────┤
│          Host OS (Linux Kernel)          │
├──────────────────────────────────────────┤
│             Docker Engine                │
├────────────┬────────────┬────────────────┤
│ Container1 │ Container2 │  Container3    │
│ ┌────────┐ │ ┌────────┐ │ ┌────────────┐ │
│ │ App A  │ │ │ App B  │ │ │   App C    │ │
│ ├────────┤ │ ├────────┤ │ ├────────────┤ │
│ │ Node18 │ │ │Python3 │ │ │  Java 17   │ │
│ │ (50MB) │ │ │ (80MB) │ │ │  (150MB)   │ │
│ └────────┘ │ └────────┘ │ └────────────┘ │
└────────────┴────────────┴────────────────┘
Total overhead: ~280MB (shared kernel!)
```

### The Comparison Table

<table>
<tr><th>Feature</th><th>Virtual Machine</th><th>Container</th></tr>
<tr><td><b>Startup Time</b></td><td style="background:#ef444430">Minutes</td><td style="background:#22c55e20">Seconds</td></tr>
<tr><td><b>Size</b></td><td style="background:#ef444430">GBs (full OS)</td><td style="background:#22c55e20">MBs (just app + deps)</td></tr>
<tr><td><b>OS</b></td><td>Each has its own kernel</td><td>Shares host kernel</td></tr>
<tr><td><b>Isolation</b></td><td style="background:#22c55e20">Strong (hardware-level)</td><td style="background:#f59e0b30">Good (process-level)</td></tr>
<tr><td><b>Performance</b></td><td style="background:#f59e0b30">~5-10% overhead</td><td style="background:#22c55e20">Near-native</td></tr>
<tr><td><b>Density</b></td><td>10-20 per host</td><td style="background:#22c55e20">100s per host</td></tr>
<tr><td><b>Use Case</b></td><td>Different OS needed</td><td>Same OS, different apps</td></tr>
</table>

> [!tip] 🎯 Interview Killer Line
> "Containers virtualize the **operating system**, VMs virtualize the **hardware**. Containers share the host kernel, making them lightweight and fast. VMs include a full OS, making them heavier but more isolated — suitable when you need different OS types or stronger security boundaries."

---

## 🧱 Docker's Core Building Blocks

Before touching any commands, understand these 5 concepts:

### 1. Docker Image 📦

An image is a **read-only blueprint/template** for creating containers.

Think of it like a **class** in OOP:
```
Image  = Class definition   (blueprint)
Container = Object instance  (running thing)
```

An image contains:
- A base OS layer (like Alpine Linux, Ubuntu)
- Your runtime (Node.js, Python, Java)
- Your application code
- Your dependencies (`node_modules`, pip packages)
- Configuration (env vars, startup command)

**Images are built in layers** (more on this in the next file):
```
Layer 4: COPY . /app          ← Your code (changes often)
Layer 3: RUN npm install      ← Dependencies  
Layer 2: Node.js 18           ← Runtime
Layer 1: Alpine Linux          ← Base OS (tiny, ~5MB)
```

### 2. Docker Container 📫

A container is a **running instance** of an image.

```
Image: node-app:1.0
  ├── Container 1 (running on port 3000)  
  ├── Container 2 (running on port 3001)   ← Same image, different instances
  └── Container 3 (running on port 3002)
```

Key properties:
- **Isolated** — has its own filesystem, network, process space
- **Ephemeral** — when container stops, changes inside it are LOST (unless you use volumes)
- **Lightweight** — shares the host OS kernel

### 3. Dockerfile 📝

A Dockerfile is the **recipe** for building an image. It's a text file with instructions:

```dockerfile
FROM node:18-alpine     # Start from Node.js 18 on Alpine Linux
WORKDIR /app            # Set working directory
COPY package.json .     # Copy package.json first
RUN npm install         # Install dependencies
COPY . .                # Copy rest of the code
EXPOSE 3000             # Document which port the app uses
CMD ["node", "server.js"]  # Command to run when container starts
```

### 4. Docker Registry 🏪

A registry is a **store for Docker images** (like npm for packages, GitHub for code).

- **Docker Hub** — public registry (like npm public registry)
- **Amazon ECR** — AWS private registry
- **Google GCR** — Google Cloud private registry
- **GitHub Container Registry** — GitHub's registry

```
You build image → Push to registry → Pull from registry → Run on any machine

Developer laptop → Docker Hub → Production server
                                → Staging server
                                → Another dev's laptop
```

### 5. Docker Engine 🔧

The background service that actually runs containers. When you install "Docker Desktop," you're installing the Docker Engine + a nice GUI.

```
┌─────────────────────────────────────────┐
│         Docker Desktop (GUI)            │
├─────────────────────────────────────────┤
│         Docker CLI (docker ...)         │
├─────────────────────────────────────────┤
│ Docker Engine (daemon)                  │
│  ├── Image management                  │
│  ├── Container lifecycle               │ 
│  ├── Network management                │
│  └── Volume management                 │
├─────────────────────────────────────────┤
│         Host Operating System           │
└─────────────────────────────────────────┘
```

---

## 🏗️ How Docker Actually Works Under the Hood

Docker uses **Linux kernel features** to create isolation:

### Namespaces — "What you can SEE"

Each container gets its own isolated view:

| Namespace | Isolates | Effect |
|:---|:---|:---|
| **PID** | Process IDs | Container sees only its own processes (PID 1 = your app) |
| **NET** | Network | Container gets its own IP, ports, routing table |
| **MNT** | Filesystem | Container has its own root filesystem (`/`) |
| **UTS** | Hostname | Container can have its own hostname |
| **IPC** | Inter-process communication | Containers can't see each other's shared memory |
| **USER** | User IDs | Root inside container ≠ root on host |

### Control Groups (cgroups) — "What you can USE"

Limits the **resources** a container can consume:

```
Container A: max 512MB RAM, 0.5 CPU cores
Container B: max 1GB RAM, 2 CPU cores
```

Without cgroups, one container could eat all the host's memory and crash everything.

### Union Filesystem — "How images are layered"

Images are built as stacked read-only layers. When a container runs, Docker adds a thin read-write layer on top:

```
┌─────────────────────┐
│  Read-Write Layer   │ ← Container's changes (temp files, logs)
├─────────────────────┤
│  Layer: COPY . .    │ ← Your code (read-only)
├─────────────────────┤
│  Layer: npm install │ ← node_modules (read-only)
├─────────────────────┤
│  Layer: Node.js 18  │ ← Runtime (read-only)
├─────────────────────┤
│  Layer: Alpine OS   │ ← Base OS (read-only)
└─────────────────────┘
```

**Why layers matter:**
- Layers are **cached** — if nothing changed in a layer, Docker reuses it
- Layers are **shared** — if 5 containers use `node:18-alpine`, the base layer exists ONCE on disk
- This is why Dockerfiles have a specific order (we'll master this in file 01)

---

## 🔧 Installing Docker

### Windows
1. Download **Docker Desktop** from [docker.com](https://www.docker.com/products/docker-desktop/)
2. Install → Enable WSL 2 backend (recommended)
3. Restart → Docker icon appears in system tray

### macOS
1. Download Docker Desktop for Mac
2. Drag to Applications → Launch
3. Grant permissions when asked

### Linux (Ubuntu/Debian)
```bash
# Add Docker's official GPG key and repository
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc

# Add the repository
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
  https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Install
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-compose-plugin

# Verify
docker --version
docker compose version
```

### Verify Installation
```bash
docker run hello-world
```

If you see "Hello from Docker!" — you're ready.

---

## 🚀 Your First Container — Under 2 Minutes

Let's run a real web server without installing ANYTHING on your machine:

```bash
# Run an Nginx web server
docker run -d -p 8080:80 --name my-first-container nginx
```

Open `http://localhost:8080` → You see the Nginx welcome page! 🎉

Let's break down that command:

| Part | Meaning |
|:---|:---|
| `docker run` | Create and start a container |
| `-d` | **Detached** mode (runs in background) |
| `-p 8080:80` | Map your port 8080 → container's port 80 |
| `--name my-first-container` | Give it a friendly name |
| `nginx` | The image to use (pulled from Docker Hub) |

```
Your browser → localhost:8080 → Docker maps to → Container's port 80 → Nginx

┌──────────┐     ┌──────────────────────┐
│  Browser │────►│  Host port 8080      │
│ :8080    │     │     ↓ (port mapping) │
│          │     │  Container port 80   │
│          │◄────│  ← Nginx response    │
└──────────┘     └──────────────────────┘
```

Now clean up:
```bash
docker stop my-first-container    # Stop it
docker rm my-first-container      # Remove the container
```

---

## 🧪 Hands-On: Run a Node.js App Without Installing Node

You don't even need Node.js installed on your machine:

```bash
# Start an interactive Node.js container
docker run -it --rm node:18-alpine node

# You're now in a Node.js REPL inside a container!
> console.log("Hello from Docker!")
Hello from Docker!
> 2 + 2
4
> process.version
'v18.x.x'
> .exit
```

| Flag | Meaning |
|:---|:---|
| `-it` | **Interactive** + **TTY** (gives you a terminal) |
| `--rm` | Auto-remove container when it exits |
| `node:18-alpine` | Image: Node.js 18 on Alpine Linux |
| `node` | Command to run inside the container |

---

## 🗺️ The Docker Workflow — Big Picture

```mermaid
graph LR
    A[Write Code] --> B[Write Dockerfile]
    B --> C[docker build]
    C --> D[Docker Image]
    D --> E[docker push]
    E --> F[Registry<br/>Docker Hub / ECR]
    F --> G[docker pull]
    G --> H[docker run]
    H --> I[Running Container]
    
    style A fill:#3b82f620,stroke:#3b82f6
    style D fill:#22c55e20,stroke:#22c55e
    style F fill:#f59e0b30,stroke:#f59e0b
    style I fill:#8b5cf620,stroke:#8b5cf6
```

**Daily developer workflow:**
1. **Write** code + Dockerfile
2. **Build** image (`docker build -t my-app .`)
3. **Run** locally (`docker run my-app`)
4. **Push** to registry (`docker push my-app`)
5. **Deploy** — production server pulls and runs the same image

**The guarantee:** If it runs in your Docker container locally, it runs the SAME WAY in production. Period.

---

## ❓ Why Not Just Use VMs? When Docker Isn't Enough

Docker isn't a silver bullet. Here's when you'd still want VMs:

<table>
<tr><th>Scenario</th><th>Use</th><th>Why</th></tr>
<tr><td>Running Linux apps on Linux</td><td style="background:#22c55e20">Docker</td><td>Native, fast, lightweight</td></tr>
<tr><td>Running Windows + Linux apps</td><td style="background:#f59e0b30">VMs</td><td>Different kernels needed</td></tr>
<tr><td>Strict security isolation (multi-tenant)</td><td style="background:#f59e0b30">VMs or gVisor</td><td>Containers share kernel = larger attack surface</td></tr>
<tr><td>Different kernel versions</td><td style="background:#f59e0b30">VMs</td><td>Containers share host kernel</td></tr>
<tr><td>Quick dev environment setup</td><td style="background:#22c55e20">Docker</td><td>Seconds vs minutes</td></tr>
<tr><td>CI/CD pipelines</td><td style="background:#22c55e20">Docker</td><td>Fast, reproducible, cacheable</td></tr>
<tr><td>Running untrusted code</td><td style="background:#f59e0b30">VMs</td><td>Stronger isolation</td></tr>
</table>

---

## 🧠 Key Terms Cheatsheet

| Term | One-liner |
|:---|:---|
| **Image** | Read-only blueprint for containers (like a class) |
| **Container** | Running instance of an image (like an object) |
| **Dockerfile** | Recipe to build an image |
| **Registry** | Storage for images (Docker Hub, ECR) |
| **Docker Engine** | Background service that manages containers |
| **Layer** | One step in an image (cached, shared, read-only) |
| **Namespace** | Linux feature for isolation (what container can SEE) |
| **cgroup** | Linux feature for resource limits (what container can USE) |
| **Volume** | Persistent storage that survives container restart |
| **Port mapping** | Connecting host ports to container ports (`-p 8080:80`) |

---

## ✅ Self-Check Before Moving On

- [ ] I can explain Docker vs VM to a non-technical person
- [ ] I understand Image vs Container (class vs object)
- [ ] I know what a Dockerfile is (recipe)
- [ ] I ran `docker run hello-world` successfully
- [ ] I understand that containers share the host kernel
- [ ] I know what namespaces and cgroups do (conceptually)
- [ ] I can explain port mapping (`-p 8080:80`)

---

**Next:** [[01-Dockerfile-Mastery]] — Writing Your First Dockerfile → Multi-Stage Builds
