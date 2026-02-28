# Chapter 9: The Real-Time Firehose — Event Streaming with Kafka 🔥

> *"RabbitMQ delivered messages perfectly. But then ShopKart hit 50,000 orders/day. We needed real-time inventory sync across 3 warehouses, live analytics dashboards, and event replay for debugging. RabbitMQ wasn't built for this. Enter Kafka."*

---

## 🎬 Previously on ShopKart...

RabbitMQ handles our service-to-service communication beautifully. But our CTO walks in and says:

> "I need a live dashboard showing orders per second. I need to replay last week's events to rebuild the search index. I need 3 warehouse systems to read the same inventory stream independently. RabbitMQ can't do all of that."

He's right. We need a **distributed event streaming platform**. We need **Kafka**.

---

## 🧠 Kafka vs RabbitMQ — Not Competitors, Complements

> [!info] 🗣️ Interview Answer
> "RabbitMQ is a message **broker** — it routes messages and deletes them after consumption. Kafka is an event **log** — it stores events durably and allows multiple consumers to read independently at their own pace. RabbitMQ excels at task distribution and routing. Kafka excels at event streaming, replay, and high-throughput ordered processing. We use both at ShopKart — RabbitMQ for command-style messages, Kafka for event sourcing and analytics."

<table style="width:100%; border-collapse: collapse;">
<tr style="background: rgba(139,92,246,0.2);">
<th style="padding: 12px;">Feature</th>
<th style="padding: 12px;">RabbitMQ 🐰</th>
<th style="padding: 12px;">Kafka 🔥</th>
</tr>
<tr style="background: rgba(34,197,94,0.1);">
<td style="padding: 10px;"><b>Model</b></td>
<td style="padding: 10px;">Message Queue (push)</td>
<td style="padding: 10px;">Event Log (pull)</td>
</tr>
<tr style="background: rgba(239,68,68,0.1);">
<td style="padding: 10px;"><b>After Consumption</b></td>
<td style="padding: 10px;">Message DELETED</td>
<td style="padding: 10px;">Event STAYS (configurable retention)</td>
</tr>
<tr style="background: rgba(34,197,94,0.1);">
<td style="padding: 10px;"><b>Replay</b></td>
<td style="padding: 10px;">❌ Cannot replay</td>
<td style="padding: 10px;">✅ Replay from any offset</td>
</tr>
<tr style="background: rgba(239,68,68,0.1);">
<td style="padding: 10px;"><b>Ordering</b></td>
<td style="padding: 10px;">Per queue (not guaranteed across)</td>
<td style="padding: 10px;">Per partition (guaranteed)</td>
</tr>
<tr style="background: rgba(34,197,94,0.1);">
<td style="padding: 10px;"><b>Routing</b></td>
<td style="padding: 10px;">Complex (exchanges, bindings)</td>
<td style="padding: 10px;">Simple (topics only)</td>
</tr>
<tr style="background: rgba(239,68,68,0.1);">
<td style="padding: 10px;"><b>Throughput</b></td>
<td style="padding: 10px;">~50k msgs/sec</td>
<td style="padding: 10px;">~1M+ msgs/sec</td>
</tr>
<tr style="background: rgba(34,197,94,0.1);">
<td style="padding: 10px;"><b>Consumer Groups</b></td>
<td style="padding: 10px;">Competing consumers only</td>
<td style="padding: 10px;">Independent consumer groups</td>
</tr>
<tr style="background: rgba(239,68,68,0.1);">
<td style="padding: 10px;"><b>Best For</b></td>
<td style="padding: 10px;">Task queues, RPC, routing</td>
<td style="padding: 10px;">Event sourcing, streaming, analytics</td>
</tr>
</table>

---

## 🏗️ Kafka Architecture — The Commit Log

### Core Concepts

```mermaid
graph TD
    subgraph "Kafka Cluster"
        subgraph "Topic: order-events"
            P0[Partition 0<br/>offset 0,1,2,3,4]
            P1[Partition 1<br/>offset 0,1,2,3]
            P2[Partition 2<br/>offset 0,1,2]
        end
    end
    
    subgraph Producers
        OS[Order Service]
    end
    
    subgraph "Consumer Group: email-service"
        C1[Consumer 1<br/>reads P0]
        C2[Consumer 2<br/>reads P1]
        C3[Consumer 3<br/>reads P2]
    end
    
    subgraph "Consumer Group: analytics"
        A1[Analyst 1<br/>reads P0+P1]
        A2[Analyst 2<br/>reads P2]
    end
    
    OS --> P0
    OS --> P1
    OS --> P2
    
    P0 --> C1
    P1 --> C2
    P2 --> C3
    
    P0 --> A1
    P1 --> A1
    P2 --> A2
    
    style P0 fill:#3b82f6,stroke:#333,color:#fff
    style P1 fill:#3b82f6,stroke:#333,color:#fff
    style P2 fill:#3b82f6,stroke:#333,color:#fff
```

<table style="width:100%; border-collapse: collapse;">
<tr style="background: rgba(59,130,246,0.2);">
<th style="padding: 12px;">Concept</th>
<th style="padding: 12px;">What It Is</th>
<th style="padding: 12px;">Analogy</th>
</tr>
<tr style="background: rgba(34,197,94,0.1);">
<td style="padding: 10px;"><b>Topic</b></td>
<td style="padding: 10px;">A category/stream of events</td>
<td style="padding: 10px;">A YouTube channel</td>
</tr>
<tr style="background: rgba(239,68,68,0.1);">
<td style="padding: 10px;"><b>Partition</b></td>
<td style="padding: 10px;">A sub-stream within a topic (ordered)</td>
<td style="padding: 10px;">A playlist within the channel</td>
</tr>
<tr style="background: rgba(34,197,94,0.1);">
<td style="padding: 10px;"><b>Offset</b></td>
<td style="padding: 10px;">Position of a message within a partition</td>
<td style="padding: 10px;">Video number in the playlist</td>
</tr>
<tr style="background: rgba(239,68,68,0.1);">
<td style="padding: 10px;"><b>Producer</b></td>
<td style="padding: 10px;">Writes events to topics</td>
<td style="padding: 10px;">YouTuber uploading videos</td>
</tr>
<tr style="background: rgba(34,197,94,0.1);">
<td style="padding: 10px;"><b>Consumer</b></td>
<td style="padding: 10px;">Reads events from topics</td>
<td style="padding: 10px;">Viewer watching videos</td>
</tr>
<tr style="background: rgba(239,68,68,0.1);">
<td style="padding: 10px;"><b>Consumer Group</b></td>
<td style="padding: 10px;">A team of consumers sharing the work</td>
<td style="padding: 10px;">A watch party — each person watches different episodes</td>
</tr>
<tr style="background: rgba(34,197,94,0.1);">
<td style="padding: 10px;"><b>Broker</b></td>
<td style="padding: 10px;">A single Kafka server</td>
<td style="padding: 10px;">One server in the cluster</td>
</tr>
<tr style="background: rgba(239,68,68,0.1);">
<td style="padding: 10px;"><b>Retention</b></td>
<td style="padding: 10px;">How long events are kept (e.g., 7 days)</td>
<td style="padding: 10px;">Video stays on YouTube for 7 days then auto-deletes</td>
</tr>
</table>

---

## 🔑 The KEY Insight — Partitions & Ordering

**This is the most important concept in Kafka.** Get this right and everything else makes sense.

```mermaid
graph LR
    subgraph "Partition 0 (userId hash = 0)"
        A0["offset 0: User-1 ordered"]
        A1["offset 1: User-1 paid"]
        A2["offset 2: User-1 shipped"]
    end
    
    subgraph "Partition 1 (userId hash = 1)"
        B0["offset 0: User-2 ordered"]
        B1["offset 1: User-2 cancelled"]
    end
    
    subgraph "Partition 2 (userId hash = 2)"
        C0["offset 0: User-3 ordered"]
        C1["offset 1: User-3 paid"]
    end
    
    style A0 fill:#22c55e,stroke:#333,color:#000
    style A1 fill:#22c55e,stroke:#333,color:#000
    style A2 fill:#22c55e,stroke:#333,color:#000
    style B0 fill:#3b82f6,stroke:#333,color:#fff
    style B1 fill:#3b82f6,stroke:#333,color:#fff
    style C0 fill:#f59e0b,stroke:#333,color:#000
    style C1 fill:#f59e0b,stroke:#333,color:#000
```

**Rules:**
1. **Within a partition** → strict ordering guaranteed (User-1's events always in order)
2. **Across partitions** → NO ordering guarantee
3. **Same key** → same partition (all User-1 events go to partition 0)
4. **No key** → round-robin across partitions

> [!info] 🗣️ Interview Answer
> "Kafka guarantees ordering within a partition, not across partitions. By using a meaningful partition key — like userId or orderId — we ensure all events for a specific entity land in the same partition and are processed in order. This is critical for state machines like order processing where 'paid' must come after 'created'."

---

## 🐳 Docker Compose — Kafka + KRaft (No Zookeeper)

```yaml
# docker-compose.kafka.yml
version: '3.8'

services:
  kafka:
    image: bitnami/kafka:3.6
    container_name: shopkart-kafka
    ports:
      - "9092:9092"     # External access
      - "9094:9094"     # Controller
    environment:
      # KRaft mode (no Zookeeper needed since Kafka 3.3+)
      KAFKA_CFG_NODE_ID: 1
      KAFKA_CFG_PROCESS_ROLES: broker,controller
      KAFKA_CFG_CONTROLLER_QUORUM_VOTERS: 1@kafka:9094
      KAFKA_CFG_CONTROLLER_LISTENER_NAMES: CONTROLLER
      
      # Listeners
      KAFKA_CFG_LISTENERS: PLAINTEXT://:9092,CONTROLLER://:9094
      KAFKA_CFG_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092
      KAFKA_CFG_LISTENER_SECURITY_PROTOCOL_MAP: PLAINTEXT:PLAINTEXT,CONTROLLER:PLAINTEXT
      KAFKA_CFG_INTER_BROKER_LISTENER_NAME: PLAINTEXT
      
      # Topic settings
      KAFKA_CFG_NUM_PARTITIONS: 3
      KAFKA_CFG_DEFAULT_REPLICATION_FACTOR: 1
      KAFKA_CFG_LOG_RETENTION_HOURS: 168        # 7 days
      KAFKA_CFG_LOG_RETENTION_BYTES: 1073741824  # 1GB per partition
      KAFKA_CFG_AUTO_CREATE_TOPICS_ENABLE: false  # Force explicit topic creation
    volumes:
      - kafka_data:/bitnami/kafka
    healthcheck:
      test: ["CMD-SHELL", "kafka-topics.sh --bootstrap-server localhost:9092 --list"]
      interval: 30s
      timeout: 10s
      retries: 5
    networks:
      - shopkart-network

  kafka-ui:
    image: provectuslabs/kafka-ui:latest
    container_name: shopkart-kafka-ui
    depends_on:
      - kafka
    ports:
      - "8080:8080"
    environment:
      KAFKA_CLUSTERS_0_NAME: shopkart-local
      KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS: kafka:9092
    networks:
      - shopkart-network

volumes:
  kafka_data:

networks:
  shopkart-network:
    driver: bridge
```

> [!tip] 💡 KRaft Mode
> Since Kafka 3.3+, Zookeeper is no longer required. Kafka manages its own metadata using the KRaft protocol. This simplifies deployment significantly.

---

## 💻 Kafka with Node.js — KafkaJS

### Installation

```bash
npm install kafkajs
```

### The Kafka Client

```javascript
// lib/kafka.js — Production-grade Kafka client
const { Kafka, logLevel } = require('kafkajs');

const kafka = new Kafka({
  clientId: 'shopkart-services',
  brokers: (process.env.KAFKA_BROKERS || 'localhost:9092').split(','),
  logLevel: logLevel.WARN,
  retry: {
    initialRetryTime: 300,
    retries: 10,
    maxRetryTime: 30000,
    factor: 2,
    multiplier: 1.5,
  },
  connectionTimeout: 10000,
  requestTimeout: 30000,
});

module.exports = kafka;
```

### Topic Administration

```javascript
// scripts/create-topics.js — Run once during setup
const kafka = require('../lib/kafka');

async function createTopics() {
  const admin = kafka.admin();
  await admin.connect();

  const topics = [
    {
      topic: 'order-events',
      numPartitions: 6,          // More partitions = more parallelism
      replicationFactor: 1,       // Set to 3 in production cluster
      configEntries: [
        { name: 'retention.ms', value: '604800000' },    // 7 days
        { name: 'cleanup.policy', value: 'delete' },      // delete old events
        { name: 'min.insync.replicas', value: '1' },      // For acks=all
      ],
    },
    {
      topic: 'payment-events',
      numPartitions: 3,
      replicationFactor: 1,
      configEntries: [
        { name: 'retention.ms', value: '2592000000' },   // 30 days (important data)
      ],
    },
    {
      topic: 'inventory-events',
      numPartitions: 3,
      replicationFactor: 1,
    },
    {
      topic: 'user-events',
      numPartitions: 3,
      replicationFactor: 1,
    },
    {
      topic: 'analytics-events',
      numPartitions: 6,
      replicationFactor: 1,
      configEntries: [
        { name: 'retention.ms', value: '86400000' },     // 1 day only
        { name: 'cleanup.policy', value: 'compact' },     // Keep latest per key
      ],
    },
  ];

  await admin.createTopics({ topics });
  console.log('✅ Topics created:', topics.map(t => t.topic));

  // List all topics
  const existingTopics = await admin.listTopics();
  console.log('📋 All topics:', existingTopics);

  await admin.disconnect();
}

createTopics().catch(console.error);
```

---

### Producer — Publishing Events

```javascript
// order-service/kafka/producer.js
const kafka = require('../../lib/kafka');

class OrderEventProducer {
  constructor() {
    this.producer = kafka.producer({
      allowAutoTopicCreation: false,
      transactionTimeout: 30000,
      idempotent: true,  // Exactly-once delivery guarantee
    });
    this.isConnected = false;
  }

  async connect() {
    if (this.isConnected) return;
    await this.producer.connect();
    this.isConnected = true;
    console.log('🔥 Kafka Producer connected');
  }

  async publishOrderCreated(order) {
    await this.connect();

    await this.producer.send({
      topic: 'order-events',
      messages: [
        {
          // KEY determines partition — all events for same order go to same partition
          key: order.userId,  // Group by user for user-level ordering
          value: JSON.stringify({
            eventType: 'ORDER_CREATED',
            data: {
              orderId: order.id,
              userId: order.userId,
              items: order.items,
              total: order.total,
              currency: order.currency,
            },
            metadata: {
              timestamp: new Date().toISOString(),
              source: 'order-service',
              version: '1.0',
              correlationId: order.correlationId,
            },
          }),
          headers: {
            'event-type': 'ORDER_CREATED',
            'source': 'order-service',
          },
        },
      ],
    });

    console.log(`🔥 Published ORDER_CREATED for ${order.id}`);
  }

  async publishOrderShipped(order, tracking) {
    await this.connect();

    await this.producer.send({
      topic: 'order-events',
      messages: [
        {
          key: order.userId,
          value: JSON.stringify({
            eventType: 'ORDER_SHIPPED',
            data: {
              orderId: order.id,
              userId: order.userId,
              trackingNumber: tracking.number,
              carrier: tracking.carrier,
              estimatedDelivery: tracking.estimatedDelivery,
            },
            metadata: {
              timestamp: new Date().toISOString(),
              source: 'order-service',
              version: '1.0',
            },
          }),
          headers: {
            'event-type': 'ORDER_SHIPPED',
          },
        },
      ],
    });
  }

  // Batch publishing — much more efficient for bulk events
  async publishBatch(events) {
    await this.connect();

    const messages = events.map(event => ({
      key: event.key,
      value: JSON.stringify(event.data),
      headers: event.headers || {},
    }));

    await this.producer.send({
      topic: 'order-events',
      messages,
    });

    console.log(`🔥 Published batch of ${messages.length} events`);
  }

  async disconnect() {
    await this.producer.disconnect();
    this.isConnected = false;
  }
}

module.exports = new OrderEventProducer();
```

---

### Consumer Groups — The Power of Kafka

```javascript
// email-service/kafka/consumer.js
const kafka = require('../../lib/kafka');
const { sendEmail } = require('../services/emailService');

class OrderEventConsumer {
  constructor() {
    this.consumer = kafka.consumer({
      groupId: 'email-service-group',  // Consumer group ID
      sessionTimeout: 30000,
      heartbeatInterval: 3000,
      maxBytesPerPartition: 1048576,   // 1MB per partition fetch
      retry: {
        retries: 5,
      },
    });
  }

  async start() {
    await this.consumer.connect();
    console.log('📧 Kafka Consumer connected [email-service-group]');

    // Subscribe to topics
    await this.consumer.subscribe({
      topics: ['order-events', 'payment-events'],
      fromBeginning: false,  // Only new messages (true = replay from start)
    });

    // Process messages
    await this.consumer.run({
      // Process one message at a time per partition
      partitionsConsumedConcurrently: 3,  // Process 3 partitions in parallel

      eachMessage: async ({ topic, partition, message, heartbeat }) => {
        const event = JSON.parse(message.value.toString());
        const eventType = message.headers['event-type']?.toString();

        console.log(`📧 [P${partition}] Received: ${eventType} @ offset ${message.offset}`);

        try {
          await this.handleEvent(event, topic);

          // Long processing? Send heartbeat to avoid rebalance
          await heartbeat();
        } catch (err) {
          console.error(`📧 ❌ Failed to process ${eventType}:`, err.message);
          // Kafka doesn't have DLQ built-in — we implement it ourselves
          await this.sendToDeadLetter(topic, message, err);
        }
      },
    });
  }

  async handleEvent(event, topic) {
    switch (event.eventType) {
      case 'ORDER_CREATED':
        await sendEmail({
          to: event.data.userId,
          subject: `Order ${event.data.orderId} confirmed!`,
          template: 'order-confirmation',
          data: event.data,
        });
        break;

      case 'ORDER_SHIPPED':
        await sendEmail({
          to: event.data.userId,
          subject: `Order ${event.data.orderId} shipped!`,
          template: 'order-shipped',
          data: {
            ...event.data,
            trackingUrl: `https://track.shopkart.com/${event.data.trackingNumber}`,
          },
        });
        break;

      case 'PAYMENT_FAILED':
        await sendEmail({
          to: event.data.userId,
          subject: 'Payment failed — action needed',
          template: 'payment-failed',
          data: event.data,
        });
        break;

      default:
        console.log(`📧 Ignoring event: ${event.eventType}`);
    }
  }

  // Manual Dead Letter Topic (Kafka doesn't have DLQ natively)
  async sendToDeadLetter(originalTopic, message, error) {
    const dlProducer = kafka.producer();
    await dlProducer.connect();

    await dlProducer.send({
      topic: `${originalTopic}.dead-letter`,
      messages: [
        {
          key: message.key,
          value: message.value,
          headers: {
            ...message.headers,
            'original-topic': originalTopic,
            'error-message': error.message,
            'failed-at': new Date().toISOString(),
          },
        },
      ],
    });

    await dlProducer.disconnect();
    console.log(`💀 Sent to dead letter: ${originalTopic}.dead-letter`);
  }

  async stop() {
    await this.consumer.disconnect();
    console.log('📧 Consumer disconnected');
  }
}

module.exports = new OrderEventConsumer();
```

---

## 🔄 Consumer Group Magic — How Scaling Works

```mermaid
graph TD
    subgraph "Topic: order-events (6 partitions)"
        P0[P0]
        P1[P1]
        P2[P2]
        P3[P3]
        P4[P4]
        P5[P5]
    end
    
    subgraph "Scenario 1: 1 Consumer"
        C1A["Consumer 1<br/>reads P0-P5 (all)"]
    end
    
    style P0 fill:#3b82f6,stroke:#333,color:#fff
    style P1 fill:#3b82f6,stroke:#333,color:#fff
    style P2 fill:#3b82f6,stroke:#333,color:#fff
    style P3 fill:#3b82f6,stroke:#333,color:#fff
    style P4 fill:#3b82f6,stroke:#333,color:#fff
    style P5 fill:#3b82f6,stroke:#333,color:#fff
```

```mermaid
graph TD
    subgraph "Same Topic (6 partitions)"
        P0[P0]
        P1[P1]
        P2[P2]
        P3[P3]
        P4[P4]
        P5[P5]
    end
    
    subgraph "Scenario 2: 3 Consumers (same group)"
        C1["Consumer 1<br/>reads P0, P1"]
        C2["Consumer 2<br/>reads P2, P3"]
        C3["Consumer 3<br/>reads P4, P5"]
    end
    
    P0 --> C1
    P1 --> C1
    P2 --> C2
    P3 --> C2
    P4 --> C3
    P5 --> C3
    
    style P0 fill:#22c55e,stroke:#333,color:#000
    style P1 fill:#22c55e,stroke:#333,color:#000
    style P2 fill:#f59e0b,stroke:#333,color:#000
    style P3 fill:#f59e0b,stroke:#333,color:#000
    style P4 fill:#8b5cf6,stroke:#333,color:#fff
    style P5 fill:#8b5cf6,stroke:#333,color:#fff
```

**Rules:**
1. Each partition is consumed by **exactly ONE consumer** within a group
2. Adding consumers = automatic rebalancing
3. More consumers than partitions = idle consumers (wasted)
4. **Different consumer groups** read independently (email-group and analytics-group both get ALL events)

> [!warning] ⚠️ Partition Count = Max Parallelism
> If you have 6 partitions, you can have at most 6 consumers in a group working in parallel. Plan partition count based on expected peak throughput.

---

## 🏗️ Real-Time Analytics — Kafka Streams Pattern in Node.js

```javascript
// analytics-service/kafka/realtimeAnalytics.js
const kafka = require('../../lib/kafka');

class RealTimeAnalytics {
  constructor() {
    this.consumer = kafka.consumer({ groupId: 'analytics-realtime-group' });
    this.metrics = {
      ordersPerMinute: 0,
      revenuePerMinute: 0,
      topProducts: new Map(),
      ordersByRegion: new Map(),
    };
    this.lastReset = Date.now();
  }

  async start() {
    await this.consumer.connect();
    await this.consumer.subscribe({
      topics: ['order-events', 'payment-events', 'user-events'],
      fromBeginning: false,
    });

    // Reset metrics every minute
    setInterval(() => this.flushMetrics(), 60000);

    await this.consumer.run({
      partitionsConsumedConcurrently: 6,
      eachMessage: async ({ topic, message }) => {
        const event = JSON.parse(message.value.toString());
        this.processEvent(topic, event);
      },
    });

    console.log('📊 Real-time analytics consumer started');
  }

  processEvent(topic, event) {
    switch (event.eventType) {
      case 'ORDER_CREATED':
        this.metrics.ordersPerMinute++;
        this.metrics.revenuePerMinute += event.data.total;

        // Track top products
        for (const item of event.data.items) {
          const count = this.metrics.topProducts.get(item.productId) || 0;
          this.metrics.topProducts.set(item.productId, count + item.quantity);
        }
        break;

      case 'PAYMENT_FAILED':
        // Track failure rate
        this.metrics.paymentFailures = (this.metrics.paymentFailures || 0) + 1;
        break;
    }
  }

  async flushMetrics() {
    const snapshot = {
      timestamp: new Date().toISOString(),
      ordersPerMinute: this.metrics.ordersPerMinute,
      revenuePerMinute: this.metrics.revenuePerMinute,
      topProducts: Object.fromEntries(this.metrics.topProducts),
      paymentFailureRate: this.metrics.paymentFailures || 0,
    };

    console.log('📊 Metrics snapshot:', JSON.stringify(snapshot, null, 2));

    // Push to WebSocket for live dashboard
    // websocket.broadcast('metrics', snapshot);

    // Push to Prometheus/Grafana
    // prometheus.gauge('orders_per_minute', snapshot.ordersPerMinute);

    // Reset
    this.metrics.ordersPerMinute = 0;
    this.metrics.revenuePerMinute = 0;
    this.metrics.topProducts.clear();
    this.metrics.paymentFailures = 0;
  }
}

module.exports = new RealTimeAnalytics();
```

---

## 🔁 Event Replay — Kafka's Superpower

**Scenario:** Search service went down for 2 hours. When it comes back, it needs ALL events it missed.

```javascript
// search-service/kafka/replayConsumer.js
const kafka = require('../../lib/kafka');

async function replayFromTimestamp(timestamp) {
  const admin = kafka.admin();
  await admin.connect();

  const consumer = kafka.consumer({ groupId: 'search-service-replay' });
  await consumer.connect();
  await consumer.subscribe({ topics: ['order-events'], fromBeginning: false });

  // Seek to specific timestamp
  consumer.on('consumer.group_join', async () => {
    const topicOffsets = await admin.fetchTopicOffsetsByTimestamp(
      'order-events',
      timestamp  // Unix timestamp in ms
    );

    for (const { partition, offset } of topicOffsets) {
      consumer.seek({
        topic: 'order-events',
        partition,
        offset,
      });
    }

    console.log(`🔁 Replaying from ${new Date(timestamp).toISOString()}`);
  });

  let replayCount = 0;
  await consumer.run({
    eachMessage: async ({ message }) => {
      const event = JSON.parse(message.value.toString());
      await updateSearchIndex(event);
      replayCount++;

      if (replayCount % 1000 === 0) {
        console.log(`🔁 Replayed ${replayCount} events...`);
      }
    },
  });
}

// Replay last 2 hours
const twoHoursAgo = Date.now() - (2 * 60 * 60 * 1000);
replayFromTimestamp(twoHoursAgo);
```

> [!info] 🗣️ Interview Answer
> "Kafka's event replay capability is a game-changer. Because events are stored as an immutable log with configurable retention, any consumer can seek to any offset or timestamp and reprocess events. This is invaluable for disaster recovery, building new read models, debugging production issues, and migrating data. At ShopKart, when we added the recommendation engine, we replayed 30 days of order events to build the initial model — no backfill scripts needed."

---

## ⚡ Exactly-Once Semantics (EOS)

The holy grail of message processing: **each event processed exactly once, even in failures**.

```javascript
// Transactional producer + consumer pattern
const kafka = require('../../lib/kafka');

// Idempotent + Transactional Producer
const producer = kafka.producer({
  idempotent: true,
  transactionalId: 'order-processor-tx',  // Required for transactions
});

const consumer = kafka.consumer({
  groupId: 'order-processor-group',
  readUncommitted: false,  // Only read committed messages
});

async function processWithEOS() {
  await producer.connect();
  await consumer.connect();
  await consumer.subscribe({ topics: ['order-events'] });

  const transaction = await producer.transaction();

  await consumer.run({
    eachMessage: async ({ topic, partition, message }) => {
      const event = JSON.parse(message.value.toString());

      try {
        // Start transaction
        const txn = await producer.transaction();

        // Process and produce in one atomic operation
        const enrichedEvent = await processOrder(event);

        await txn.send({
          topic: 'processed-orders',
          messages: [{
            key: message.key,
            value: JSON.stringify(enrichedEvent),
          }],
        });

        // Commit offset as part of the transaction
        await txn.sendOffsets({
          consumerGroupId: 'order-processor-group',
          topics: [{
            topic,
            partitions: [{
              partition,
              offset: (parseInt(message.offset) + 1).toString(),
            }],
          }],
        });

        // Commit transaction atomically
        await txn.commit();
        console.log(`✅ EOS: processed ${event.data.orderId}`);
      } catch (err) {
        console.error('❌ Transaction failed, aborting:', err.message);
        await transaction.abort();
        // Message will be reprocessed (exactly-once guarantee maintained)
      }
    },
  });
}
```

---

## 🎯 When to Use What — The Decision Matrix

```mermaid
graph TD
    A{What's the use case?} -->|"Send task to ONE worker"| B[RabbitMQ Direct]
    A -->|"Broadcast to all"| C{Need replay?}
    C -->|No| D[RabbitMQ Fanout]
    C -->|Yes| E[Kafka Topic]
    A -->|"Pattern-based routing"| F[RabbitMQ Topic Exchange]
    A -->|"High throughput streaming"| E
    A -->|"Event sourcing / audit log"| E
    A -->|"Real-time analytics"| E
    A -->|"RPC / request-reply"| G[RabbitMQ]
    
    style B fill:#22c55e,stroke:#333,color:#000
    style D fill:#22c55e,stroke:#333,color:#000
    style E fill:#f59e0b,stroke:#333,color:#000
    style F fill:#22c55e,stroke:#333,color:#000
    style G fill:#22c55e,stroke:#333,color:#000
```

<table style="width:100%; border-collapse: collapse;">
<tr style="background: rgba(139,92,246,0.2);">
<th style="padding: 12px;">ShopKart Scenario</th>
<th style="padding: 12px;">Tech Choice</th>
<th style="padding: 12px;">Why</th>
</tr>
<tr style="background: rgba(34,197,94,0.1);">
<td style="padding: 10px;">Send email on order</td>
<td style="padding: 10px;">RabbitMQ</td>
<td style="padding: 10px;">Task queue, no replay needed</td>
</tr>
<tr style="background: rgba(245,158,11,0.1);">
<td style="padding: 10px;">Real-time analytics dashboard</td>
<td style="padding: 10px;">Kafka</td>
<td style="padding: 10px;">High throughput, multiple consumers</td>
</tr>
<tr style="background: rgba(34,197,94,0.1);">
<td style="padding: 10px;">Inventory sync across warehouses</td>
<td style="padding: 10px;">Kafka</td>
<td style="padding: 10px;">Each warehouse reads independently</td>
</tr>
<tr style="background: rgba(245,158,11,0.1);">
<td style="padding: 10px;">Payment processing</td>
<td style="padding: 10px;">RabbitMQ</td>
<td style="padding: 10px;">Reliable delivery, DLQ, routing</td>
</tr>
<tr style="background: rgba(34,197,94,0.1);">
<td style="padding: 10px;">Audit log (who did what when)</td>
<td style="padding: 10px;">Kafka</td>
<td style="padding: 10px;">Immutable log, long retention, replay</td>
</tr>
<tr style="background: rgba(245,158,11,0.1);">
<td style="padding: 10px;">Search index rebuild</td>
<td style="padding: 10px;">Kafka</td>
<td style="padding: 10px;">Replay from beginning to rebuild</td>
</tr>
</table>

---

## 🧪 Self-Test Checklist

> [!check] ✅ Can You Answer These?
> - [ ] How does Kafka guarantee ordering? What's the role of partition keys?
> - [ ] What happens when you add a 4th consumer to a group with 3 partitions?
> - [ ] Explain consumer groups — how do two different services read the same events?
> - [ ] What is `fromBeginning: true` and when would you use it?
> - [ ] How is Kafka's dead letter handling different from RabbitMQ's?
> - [ ] What does idempotent producer mean and why is it important?
> - [ ] When would you pick Kafka over RabbitMQ? Give 3 scenarios.
> - [ ] How would you replay events from 6 hours ago in Kafka?
> - [ ] What is retention policy and how does `compact` differ from `delete`?

---

| [← Ch 8: RabbitMQ Deep Dive](08-Message-Queues-RabbitMQ.md) | [Dashboard](00-Dashboard.md) | [Ch 10: Resilience Patterns →](10-Resilience-Patterns.md) |
|:--|:--:|--:|
