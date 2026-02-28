# 🚀 Kafka Setup & First Message — From Docker to "Hello, Kafka!"

> **Prerequisites:** [[00-Event-Driven-Architecture]], [[01-Kafka-Core-Concepts]]  
> **Level:** Beginner → Hands-on

---

## 🐳 Setting Up Kafka with Docker (KRaft Mode — No ZooKeeper!)

Modern Kafka (3.3+) uses **KRaft** mode — no ZooKeeper needed. One less thing to manage.

### docker-compose.yml

```yaml
services:
  kafka:
    image: bitnami/kafka:3.6
    ports:
      - "9092:9092"
    environment:
      # KRaft mode (no ZooKeeper)
      KAFKA_CFG_NODE_ID: 1
      KAFKA_CFG_PROCESS_ROLES: broker,controller
      KAFKA_CFG_CONTROLLER_QUORUM_VOTERS: 1@kafka:9093
      KAFKA_CFG_LISTENERS: PLAINTEXT://:9092,CONTROLLER://:9093
      KAFKA_CFG_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092
      KAFKA_CFG_LISTENER_SECURITY_PROTOCOL_MAP: CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT
      KAFKA_CFG_CONTROLLER_LISTENER_NAMES: CONTROLLER
      KAFKA_CFG_INTER_BROKER_LISTENER_NAME: PLAINTEXT
      # Defaults
      KAFKA_CFG_AUTO_CREATE_TOPICS_ENABLE: "true"
      KAFKA_CFG_NUM_PARTITIONS: 3
      KAFKA_CFG_DEFAULT_REPLICATION_FACTOR: 1
    volumes:
      - kafkadata:/bitnami/kafka
    healthcheck:
      test: ["CMD-SHELL", "kafka-broker-api-versions.sh --bootstrap-server localhost:9092"]
      interval: 10s
      timeout: 5s
      retries: 5

  # Kafka UI — visual management (http://localhost:8080)
  kafka-ui:
    image: provectuslabs/kafka-ui
    ports:
      - "8080:8080"
    environment:
      KAFKA_CLUSTERS_0_NAME: local
      KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS: kafka:9092
    depends_on:
      kafka:
        condition: service_healthy

volumes:
  kafkadata:
```

```bash
# Start Kafka
docker compose up -d

# Verify it's running
docker compose ps
# kafka      running (healthy)
# kafka-ui   running

# Open Kafka UI
# http://localhost:8080 → See topics, messages, consumer groups
```

---

## 🛠️ Kafka CLI — Your First Topic & Message

Kafka ships with CLI tools inside the container. Let's use them.

### Create a Topic

```bash
# Exec into the Kafka container
docker compose exec kafka bash

# Create a topic
kafka-topics.sh --bootstrap-server localhost:9092 \
  --create \
  --topic order-events \
  --partitions 3 \
  --replication-factor 1

# Output: Created topic order-events.

# List all topics
kafka-topics.sh --bootstrap-server localhost:9092 --list
# Output:
# order-events

# Describe a topic (see partitions, replicas)
kafka-topics.sh --bootstrap-server localhost:9092 \
  --describe \
  --topic order-events
# Output:
# Topic: order-events  PartitionCount: 3  ReplicationFactor: 1
#   Partition: 0  Leader: 1  Replicas: 1  Isr: 1
#   Partition: 1  Leader: 1  Replicas: 1  Isr: 1
#   Partition: 2  Leader: 1  Replicas: 1  Isr: 1
```

### Produce Messages (CLI Producer)

```bash
# Start a producer (type messages, press Enter to send)
kafka-console-producer.sh --bootstrap-server localhost:9092 \
  --topic order-events

# Type these messages (one per line):
> {"orderId": "ORD-001", "event": "created", "total": 29.99}
> {"orderId": "ORD-002", "event": "created", "total": 59.50}
> {"orderId": "ORD-001", "event": "paid", "amount": 29.99}
# Press Ctrl+C to exit
```

### Consume Messages (CLI Consumer)

```bash
# Start a consumer — reads from NOW (only new messages)
kafka-console-consumer.sh --bootstrap-server localhost:9092 \
  --topic order-events

# Start from the BEGINNING (replay all messages!)
kafka-console-consumer.sh --bootstrap-server localhost:9092 \
  --topic order-events \
  --from-beginning

# Output:
# {"orderId": "ORD-001", "event": "created", "total": 29.99}
# {"orderId": "ORD-002", "event": "created", "total": 59.50}
# {"orderId": "ORD-001", "event": "paid", "amount": 29.99}

# With consumer group (tracks offsets!)
kafka-console-consumer.sh --bootstrap-server localhost:9092 \
  --topic order-events \
  --group email-service \
  --from-beginning
```

### Check Consumer Group Status

```bash
# See consumer group offsets
kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --describe \
  --group email-service

# Output:
# GROUP          TOPIC          PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG
# email-service  order-events   0          2               2               0
# email-service  order-events   1          1               1               0
# email-service  order-events   2          0               0               0

# LAG = how far behind the consumer is. 0 = caught up!
```

---

## 🟢 Your First Node.js Kafka App

### Project Setup

```bash
mkdir kafka-hello && cd kafka-hello
npm init -y
npm install kafkajs
```

### Simple Producer

```javascript
// producer.js
const { Kafka } = require('kafkajs');

const kafka = new Kafka({
  clientId: 'shopkart-producer',
  brokers: ['localhost:9092']
});

const producer = kafka.producer();

async function main() {
  // Connect to Kafka
  await producer.connect();
  console.log('Producer connected!');

  // Send a single message
  await producer.send({
    topic: 'order-events',
    messages: [
      {
        key: 'order-001',                          // Same key → same partition → ordered
        value: JSON.stringify({
          eventType: 'OrderCreated',
          orderId: 'order-001',
          userId: 'user-789',
          items: [{ product: 'Laptop', price: 999 }],
          total: 999,
          timestamp: new Date().toISOString()
        })
      }
    ]
  });
  console.log('Message sent!');

  // Send multiple messages in a batch
  await producer.send({
    topic: 'order-events',
    messages: [
      {
        key: 'order-002',
        value: JSON.stringify({ eventType: 'OrderCreated', orderId: 'order-002', total: 49.99 })
      },
      {
        key: 'order-002',
        value: JSON.stringify({ eventType: 'PaymentProcessed', orderId: 'order-002', amount: 49.99 })
      },
      {
        key: 'order-003',
        value: JSON.stringify({ eventType: 'OrderCreated', orderId: 'order-003', total: 199.00 })
      }
    ]
  });
  console.log('Batch sent! (3 messages)');

  await producer.disconnect();
}

main().catch(console.error);
```

```bash
node producer.js
# Producer connected!
# Message sent!
# Batch sent! (3 messages)
```

### Simple Consumer

```javascript
// consumer.js
const { Kafka } = require('kafkajs');

const kafka = new Kafka({
  clientId: 'shopkart-consumer',
  brokers: ['localhost:9092']
});

// Consumer in a group
const consumer = kafka.consumer({ groupId: 'email-service' });

async function main() {
  await consumer.connect();
  console.log('Consumer connected!');

  // Subscribe to topic
  await consumer.subscribe({ 
    topic: 'order-events', 
    fromBeginning: true       // Read from offset 0 (replay all)
  });

  // Process messages
  await consumer.run({
    eachMessage: async ({ topic, partition, message }) => {
      const event = JSON.parse(message.value.toString());
      
      console.log({
        partition,
        offset: message.offset,
        key: message.key?.toString(),
        eventType: event.eventType,
        orderId: event.orderId
      });
      
      // Simulate processing
      if (event.eventType === 'OrderCreated') {
        console.log(`  → Sending confirmation email for order ${event.orderId}`);
      }
      if (event.eventType === 'PaymentProcessed') {
        console.log(`  → Sending payment receipt for order ${event.orderId}`);
      }
    }
  });
}

// Graceful shutdown
process.on('SIGINT', async () => {
  console.log('Shutting down...');
  await consumer.disconnect();
  process.exit(0);
});

main().catch(console.error);
```

```bash
node consumer.js
# Consumer connected!
# { partition: 0, offset: '0', key: 'order-001', eventType: 'OrderCreated', orderId: 'order-001' }
#   → Sending confirmation email for order order-001
# { partition: 1, offset: '0', key: 'order-002', eventType: 'OrderCreated', orderId: 'order-002' }
#   → Sending confirmation email for order order-002
# { partition: 1, offset: '1', key: 'order-002', eventType: 'PaymentProcessed', orderId: 'order-002' }
#   → Sending payment receipt for order order-002
# ...
```

**Notice:** Order-002's events (Created → Paid) are on **the same partition** (both have key `order-002`) and arrive **in order**. This is the power of partition keys!

---

## 🧪 Experiment: Run Two Consumers in the Same Group

Open two terminals:

```bash
# Terminal 1
node consumer.js    # Consumer A joins group "email-service"

# Terminal 2
node consumer.js    # Consumer B joins group "email-service"
```

**What happens:** Kafka rebalances — each consumer gets some partitions:
```
Consumer A: handles Partition 0, 1
Consumer B: handles Partition 2

# Now produce more messages — they're distributed!
```

Kill Consumer B → Kafka rebalances → Consumer A takes over ALL partitions.

This is **horizontal scaling** — add more consumers to process faster.

---

## 🧪 Experiment: Two Different Consumer Groups

```javascript
// analytics-consumer.js
const consumer = kafka.consumer({ groupId: 'analytics-service' });  // Different group!
// ... rest is same
```

```bash
# Terminal 1: email-service group
node consumer.js

# Terminal 2: analytics-service group
node analytics-consumer.js

# Terminal 3: produce a message
node producer.js
```

**Both consumers receive the same message!** Different groups read independently.

---

## 📊 Verify in Kafka UI

Open http://localhost:8080 and explore:

1. **Topics** → `order-events` → See partitions, messages, configs
2. **Messages** → Browse actual message content per partition
3. **Consumer Groups** → See `email-service` and `analytics-service` with their offsets and lag
4. **Brokers** → See broker health and partition distribution

This UI is invaluable for debugging — "did my message actually get to Kafka?"

---

## 🧹 Cleanup Commands

```bash
# Delete a topic
docker compose exec kafka kafka-topics.sh \
  --bootstrap-server localhost:9092 \
  --delete \
  --topic order-events

# Reset consumer group offsets (replay from beginning)
docker compose exec kafka kafka-consumer-groups.sh \
  --bootstrap-server localhost:9092 \
  --group email-service \
  --topic order-events \
  --reset-offsets \
  --to-earliest \
  --execute

# Stop everything
docker compose down
docker compose down -v    # Also delete Kafka data
```

---

## ✅ Self-Check Before Moving On

- [ ] I have Kafka running locally with Docker
- [ ] I created a topic with multiple partitions
- [ ] I produced and consumed messages with CLI tools
- [ ] I wrote a Node.js producer that sends keyed messages
- [ ] I wrote a Node.js consumer in a consumer group
- [ ] I understand that same key = same partition = ordered
- [ ] I've seen the Kafka UI and can inspect topics/groups

---

**Next:** [[03-KafkaJS-Deep-Dive]] — Producers, Consumers, Error Handling, Exactly-Once
