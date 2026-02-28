# Deep Dive: Docker Compose Multi-Service Orchestration 🐳

> *"You have 6 services, 4 infrastructure components, health checks, volumes, and networking. One `docker compose up` and everything spins up. Here's how to build that."*

---

## 🏗️ The Complete ShopKart Docker Compose

```yaml
# docker-compose.yml — The full ShopKart stack
version: '3.8'

# ============================
#  INFRASTRUCTURE SERVICES
# ============================
services:

  # --- PostgreSQL (Order + Payment Service) ---
  postgres:
    image: postgres:16-alpine
    container_name: shopkart-postgres
    environment:
      POSTGRES_USER: shopkart
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: shopkart
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./infrastructure/init-databases.sql:/docker-entrypoint-initdb.d/01-init.sql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U shopkart"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - shopkart-net

  # --- MongoDB (Product + Inventory Service) ---
  mongo:
    image: mongo:7
    container_name: shopkart-mongo
    environment:
      MONGO_INITDB_ROOT_USERNAME: shopkart
      MONGO_INITDB_ROOT_PASSWORD: secret
    ports:
      - "27017:27017"
    volumes:
      - mongo_data:/data/db
    healthcheck:
      test: ["CMD", "mongosh", "--eval", "db.adminCommand('ping')"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - shopkart-net

  # --- Redis (Caching + Rate Limiting + Sessions) ---
  redis:
    image: redis:7-alpine
    container_name: shopkart-redis
    ports:
      - "6379:6379"
    command: redis-server --requirepass secret --maxmemory 256mb --maxmemory-policy allkeys-lru
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "-a", "secret", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - shopkart-net

  # --- RabbitMQ (Message Broker) ---
  rabbitmq:
    image: rabbitmq:3.12-management-alpine
    container_name: shopkart-rabbitmq
    hostname: shopkart-rabbit
    environment:
      RABBITMQ_DEFAULT_USER: shopkart
      RABBITMQ_DEFAULT_PASS: secret
      RABBITMQ_DEFAULT_VHOST: shopkart
    ports:
      - "5672:5672"
      - "15672:15672"   # Management UI
    volumes:
      - rabbitmq_data:/var/lib/rabbitmq
    healthcheck:
      test: ["CMD", "rabbitmq-diagnostics", "check_port_connectivity"]
      interval: 30s
      timeout: 10s
      retries: 5
    networks:
      - shopkart-net

  # --- Kafka (Event Streaming) ---
  kafka:
    image: bitnami/kafka:3.6
    container_name: shopkart-kafka
    environment:
      KAFKA_CFG_NODE_ID: 1
      KAFKA_CFG_PROCESS_ROLES: broker,controller
      KAFKA_CFG_CONTROLLER_QUORUM_VOTERS: 1@kafka:9094
      KAFKA_CFG_CONTROLLER_LISTENER_NAMES: CONTROLLER
      KAFKA_CFG_LISTENERS: PLAINTEXT://:9092,CONTROLLER://:9094
      KAFKA_CFG_ADVERTISED_LISTENERS: PLAINTEXT://kafka:9092
      KAFKA_CFG_LISTENER_SECURITY_PROTOCOL_MAP: PLAINTEXT:PLAINTEXT,CONTROLLER:PLAINTEXT
      KAFKA_CFG_INTER_BROKER_LISTENER_NAME: PLAINTEXT
      KAFKA_CFG_NUM_PARTITIONS: 3
      KAFKA_CFG_AUTO_CREATE_TOPICS_ENABLE: "false"
    ports:
      - "9092:9092"
    volumes:
      - kafka_data:/bitnami/kafka
    healthcheck:
      test: ["CMD-SHELL", "kafka-topics.sh --bootstrap-server localhost:9092 --list"]
      interval: 30s
      timeout: 10s
      retries: 5
    networks:
      - shopkart-net

# ============================
#  APPLICATION SERVICES
# ============================

  # --- API Gateway ---
  api-gateway:
    build:
      context: ./api-gateway
      dockerfile: Dockerfile
    container_name: shopkart-gateway
    ports:
      - "3000:3000"
    environment:
      NODE_ENV: production
      PORT: 3000
      SERVICE_NAME: api-gateway
      ORDER_SERVICE_URL: http://order-service:3001
      PAYMENT_SERVICE_URL: http://payment-service:3002
      INVENTORY_SERVICE_URL: http://inventory-service:3003
      USER_SERVICE_URL: http://user-service:3005
      REDIS_URL: redis://:secret@redis:6379
      JWT_SECRET: shopkart-jwt-secret-change-in-production
    depends_on:
      redis:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "wget", "--spider", "-q", "http://localhost:3000/health"]
      interval: 15s
      timeout: 5s
      retries: 3
    restart: unless-stopped
    networks:
      - shopkart-net

  # --- Order Service ---
  order-service:
    build:
      context: ./order-service
      dockerfile: Dockerfile
    container_name: shopkart-orders
    environment:
      NODE_ENV: production
      PORT: 3001
      SERVICE_NAME: order-service
      DATABASE_URL: postgresql://shopkart:secret@postgres:5432/shopkart_orders
      RABBITMQ_URL: amqp://shopkart:secret@rabbitmq:5672/shopkart
      KAFKA_BROKERS: kafka:9092
      REDIS_URL: redis://:secret@redis:6379
      PAYMENT_SERVICE_URL: http://payment-service:3002
      INVENTORY_SERVICE_URL: http://inventory-service:3003
      OTEL_EXPORTER_OTLP_ENDPOINT: http://jaeger:4318
    depends_on:
      postgres:
        condition: service_healthy
      rabbitmq:
        condition: service_healthy
      kafka:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "wget", "--spider", "-q", "http://localhost:3001/health"]
      interval: 15s
      timeout: 5s
      retries: 3
    restart: unless-stopped
    networks:
      - shopkart-net

  # --- Payment Service ---
  payment-service:
    build:
      context: ./payment-service
      dockerfile: Dockerfile
    container_name: shopkart-payments
    environment:
      NODE_ENV: production
      PORT: 3002
      SERVICE_NAME: payment-service
      DATABASE_URL: postgresql://shopkart:secret@postgres:5432/shopkart_payments
      RABBITMQ_URL: amqp://shopkart:secret@rabbitmq:5672/shopkart
      KAFKA_BROKERS: kafka:9092
      REDIS_URL: redis://:secret@redis:6379
      STRIPE_SECRET_KEY: sk_test_your_stripe_key
    depends_on:
      postgres:
        condition: service_healthy
      rabbitmq:
        condition: service_healthy
    restart: unless-stopped
    networks:
      - shopkart-net

  # --- Inventory Service ---
  inventory-service:
    build:
      context: ./inventory-service
      dockerfile: Dockerfile
    container_name: shopkart-inventory
    environment:
      NODE_ENV: production
      PORT: 3003
      SERVICE_NAME: inventory-service
      MONGO_URL: mongodb://shopkart:secret@mongo:27017/shopkart_inventory?authSource=admin
      KAFKA_BROKERS: kafka:9092
      REDIS_URL: redis://:secret@redis:6379
    depends_on:
      mongo:
        condition: service_healthy
      kafka:
        condition: service_healthy
    restart: unless-stopped
    networks:
      - shopkart-net

  # --- Email Service ---
  email-service:
    build:
      context: ./email-service
      dockerfile: Dockerfile
    container_name: shopkart-emails
    environment:
      NODE_ENV: production
      PORT: 3004
      SERVICE_NAME: email-service
      RABBITMQ_URL: amqp://shopkart:secret@rabbitmq:5672/shopkart
      SMTP_HOST: mailhog
      SMTP_PORT: 1025
    depends_on:
      rabbitmq:
        condition: service_healthy
    restart: unless-stopped
    networks:
      - shopkart-net

  # --- User Service ---
  user-service:
    build:
      context: ./user-service
      dockerfile: Dockerfile
    container_name: shopkart-users
    environment:
      NODE_ENV: production
      PORT: 3005
      SERVICE_NAME: user-service
      DATABASE_URL: postgresql://shopkart:secret@postgres:5432/shopkart_users
      REDIS_URL: redis://:secret@redis:6379
      JWT_SECRET: shopkart-jwt-secret-change-in-production
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    restart: unless-stopped
    networks:
      - shopkart-net

# ============================
#  MONITORING STACK
# ============================

  prometheus:
    image: prom/prometheus:v2.48.0
    container_name: shopkart-prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    networks:
      - shopkart-net

  grafana:
    image: grafana/grafana:10.2.2
    container_name: shopkart-grafana
    ports:
      - "3030:3000"
    environment:
      GF_SECURITY_ADMIN_USER: admin
      GF_SECURITY_ADMIN_PASSWORD: shopkart
    volumes:
      - grafana_data:/var/lib/grafana
    depends_on:
      - prometheus
    networks:
      - shopkart-net

  jaeger:
    image: jaegertracing/all-in-one:1.52
    container_name: shopkart-jaeger
    ports:
      - "16686:16686"
      - "4318:4318"
    environment:
      COLLECTOR_OTLP_ENABLED: "true"
    networks:
      - shopkart-net

  # --- MailHog (dev email testing) ---
  mailhog:
    image: mailhog/mailhog:latest
    container_name: shopkart-mailhog
    ports:
      - "8025:8025"   # Web UI
      - "1025:1025"   # SMTP
    networks:
      - shopkart-net

# ============================
#  VOLUMES & NETWORKS
# ============================
volumes:
  postgres_data:
  mongo_data:
  redis_data:
  rabbitmq_data:
  kafka_data:
  prometheus_data:
  grafana_data:

networks:
  shopkart-net:
    driver: bridge
    name: shopkart-network
```

---

## 🗄️ Database Initialization Script

```sql
-- infrastructure/init-databases.sql
-- Creates separate databases for each service that uses Postgres

CREATE DATABASE shopkart_orders;
CREATE DATABASE shopkart_payments;
CREATE DATABASE shopkart_users;

-- Grant access
GRANT ALL PRIVILEGES ON DATABASE shopkart_orders TO shopkart;
GRANT ALL PRIVILEGES ON DATABASE shopkart_payments TO shopkart;
GRANT ALL PRIVILEGES ON DATABASE shopkart_users TO shopkart;
```

---

## 📋 Service Dockerfile Template

```dockerfile
# Multi-stage Dockerfile for any ShopKart service
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .

FROM node:20-alpine
WORKDIR /app
RUN addgroup -g 1001 shopkart && adduser -u 1001 -G shopkart -s /bin/sh -D shopkart
COPY --from=builder --chown=shopkart:shopkart /app .
USER shopkart
EXPOSE 3001
HEALTHCHECK --interval=15s --timeout=5s CMD wget --spider -q http://localhost:3001/health || exit 1
CMD ["node", "index.js"]
```

---

## 🚀 Operations Commands

```bash
# Start everything
docker compose up -d

# Start only infrastructure
docker compose up -d postgres mongo redis rabbitmq kafka

# Start specific services
docker compose up -d order-service payment-service

# View logs for a service
docker compose logs -f order-service

# View logs across all services (unified)
docker compose logs -f --tail=100

# Restart a single service (after code change)
docker compose up -d --build order-service

# Scale a service (3 instances of order-service)
docker compose up -d --scale order-service=3

# Check health of all services
docker compose ps

# Stop everything but keep data
docker compose stop

# Destroy everything including volumes
docker compose down -v

# View resource usage
docker stats
```

---

## 🌐 Service Access Points

<table style="width:100%; border-collapse: collapse;">
<tr style="background: rgba(59,130,246,0.2);">
<th style="padding: 10px;">Service</th>
<th style="padding: 10px;">URL</th>
<th style="padding: 10px;">Purpose</th>
</tr>
<tr style="background: rgba(34,197,94,0.1);">
<td style="padding: 10px;">API Gateway</td>
<td style="padding: 10px;">http://localhost:3000</td>
<td style="padding: 10px;">All client traffic</td>
</tr>
<tr style="background: rgba(245,158,11,0.1);">
<td style="padding: 10px;">RabbitMQ UI</td>
<td style="padding: 10px;">http://localhost:15672</td>
<td style="padding: 10px;">Queue management</td>
</tr>
<tr style="background: rgba(34,197,94,0.1);">
<td style="padding: 10px;">Grafana</td>
<td style="padding: 10px;">http://localhost:3030</td>
<td style="padding: 10px;">Dashboards</td>
</tr>
<tr style="background: rgba(245,158,11,0.1);">
<td style="padding: 10px;">Prometheus</td>
<td style="padding: 10px;">http://localhost:9090</td>
<td style="padding: 10px;">Metrics queries</td>
</tr>
<tr style="background: rgba(34,197,94,0.1);">
<td style="padding: 10px;">Jaeger</td>
<td style="padding: 10px;">http://localhost:16686</td>
<td style="padding: 10px;">Distributed tracing</td>
</tr>
<tr style="background: rgba(245,158,11,0.1);">
<td style="padding: 10px;">MailHog</td>
<td style="padding: 10px;">http://localhost:8025</td>
<td style="padding: 10px;">Email testing</td>
</tr>
</table>

---

| [← Ch 11: Observability](../11-Observability-Stack.md) | [Dashboard](../00-Dashboard.md) | [Kafka Hands-On →](02-Kafka-Hands-On-NodeJS.md) |
|:--|:--:|--:|
