# 🔧 KafkaJS Deep Dive — Production-Grade Producers & Consumers

> **Prerequisites:** [[01-Kafka-Core-Concepts]], [[02-Setup-And-First-Message]]  
> **Level:** Intermediate → Production-ready  
> **Next:** [[04-Production-Patterns]] (full real-world project)

---

## 🏭 Producer Deep Dive

### Producer Configuration

```javascript
const { Kafka, Partitioners, CompressionTypes, logLevel } = require('kafkajs');

const kafka = new Kafka({
  clientId: 'order-service',
  brokers: ['localhost:9092'],
  
  // Retry configuration
  retry: {
    initialRetryTime: 300,        // Start with 300ms
    retries: 8,                   // Max retries
    maxRetryTime: 30000,          // Cap at 30 seconds
    factor: 2,                    // Exponential backoff factor
  },
  
  // Logging
  logLevel: logLevel.WARN,       // ERROR, WARN, INFO, DEBUG
});

const producer = kafka.producer({
  // Idempotent producer — prevents duplicates on retry
  idempotent: true,
  maxInFlightRequests: 5,        // Max parallel requests (≤5 for idempotent)
  
  // How many broker acknowledgments before considering send "successful"
  // acks: 0 → Fire and forget (fastest, can lose data)
  // acks: 1 → Leader acknowledged (good balance)
  // acks: -1 (all) → All ISRs acknowledged (safest, required for idempotent)
  
  // Batching (performance)
  allowAutoTopicCreation: false,   // Don't auto-create topics in production
});
```

### Acks Explained Visually

```
acks: 0 (fire and forget)
  Producer → send → done! (didn't wait)
  ⚡ Fastest | 💀 Can lose messages

acks: 1 (leader only)  
  Producer → send → Leader writes → ACK back
  ⚡ Fast | ✅ Leader has it | ⚠️ If leader dies before replication, data lost

acks: -1 / all (all replicas)
  Producer → send → Leader writes → Replicas sync → ACK back
  🐌 Slowest | ✅ Data on multiple brokers | 🔒 Safest
```

<table>
<tr><th>Setting</th><th>Speed</th><th>Durability</th><th>When to Use</th></tr>
<tr><td><code>acks: 0</code></td><td style="background:#22c55e20">Fastest</td><td style="background:#ef444430">Can lose data</td><td>Metrics, logs (loss acceptable)</td></tr>
<tr><td><code>acks: 1</code></td><td style="background:#f59e0b30">Fast</td><td style="background:#f59e0b30">Rare loss possible</td><td>Most general use cases</td></tr>
<tr><td><code>acks: -1</code></td><td style="background:#ef444430">Slowest</td><td style="background:#22c55e20">No data loss</td><td>Payments, orders, critical events</td></tr>
</table>

### Sending Patterns

```javascript
// 1. Single message
await producer.send({
  topic: 'order-events',
  messages: [{ key: 'order-123', value: JSON.stringify(event) }]
});

// 2. Batch to SAME topic
await producer.send({
  topic: 'order-events',
  messages: [
    { key: 'order-1', value: JSON.stringify(event1) },
    { key: 'order-2', value: JSON.stringify(event2) },
    { key: 'order-3', value: JSON.stringify(event3) },
  ]
});

// 3. Batch to MULTIPLE topics (sendBatch)
await producer.sendBatch({
  topicMessages: [
    {
      topic: 'order-events',
      messages: [{ key: 'order-1', value: JSON.stringify(orderEvent) }]
    },
    {
      topic: 'payment-events',
      messages: [{ key: 'pay-1', value: JSON.stringify(paymentEvent) }]
    },
    {
      topic: 'inventory-events',
      messages: [{ key: 'inv-1', value: JSON.stringify(inventoryEvent) }]
    }
  ]
});

// 4. With headers (metadata without modifying the value)
await producer.send({
  topic: 'order-events',
  messages: [{
    key: 'order-123',
    value: JSON.stringify(event),
    headers: {
      'correlation-id': 'req-abc-123',    // For distributed tracing
      'source-service': 'order-service',
      'event-version': '2',               // Schema version
    }
  }]
});

// 5. With compression (reduce network/storage)
await producer.send({
  topic: 'order-events',
  compression: CompressionTypes.GZIP,    // or Snappy, LZ4, ZSTD
  messages: [{ key: 'order-1', value: JSON.stringify(bigEvent) }]
});
```

### Production Producer Wrapper

```javascript
// kafka/producer.js
class KafkaProducer {
  constructor(kafka) {
    this.producer = kafka.producer({ idempotent: true });
    this.isConnected = false;
  }

  async connect() {
    if (this.isConnected) return;
    await this.producer.connect();
    this.isConnected = true;
    console.log('[Kafka Producer] Connected');
  }

  async publish(topic, key, data, headers = {}) {
    if (!this.isConnected) await this.connect();

    const message = {
      key: String(key),
      value: JSON.stringify({
        ...data,
        _metadata: {
          publishedAt: new Date().toISOString(),
          source: process.env.SERVICE_NAME || 'unknown',
        }
      }),
      headers: {
        'correlation-id': headers.correlationId || this._generateId(),
        'event-type': data.eventType || 'unknown',
        ...headers
      }
    };

    const result = await this.producer.send({
      topic,
      messages: [message]
    });

    console.log(`[Kafka] Published to ${topic} partition ${result[0].partition} offset ${result[0].baseOffset}`);
    return result;
  }

  async disconnect() {
    await this.producer.disconnect();
    this.isConnected = false;
  }

  _generateId() {
    return `${Date.now()}-${Math.random().toString(36).slice(2, 9)}`;
  }
}

module.exports = KafkaProducer;
```

---

## 🎧 Consumer Deep Dive

### Consumer Configuration

```javascript
const consumer = kafka.consumer({
  groupId: 'email-service',
  
  // How to handle a new consumer group (no existing offsets)
  // 'earliest' → read from beginning (replay all)
  // 'latest' → read only new messages (skip history)
  
  // Session management
  sessionTimeout: 30000,     // Consumer considered dead if no heartbeat for 30s
  heartbeatInterval: 3000,   // Send heartbeat every 3s
  
  // Rebalance
  rebalanceTimeout: 60000,   // Time allowed for rebalance
  
  // Fetching
  maxBytesPerPartition: 1048576,   // 1MB max per partition per fetch
  maxWaitTimeInMs: 5000,           // Wait up to 5s for data
  minBytes: 1,                     // Fetch when at least 1 byte available
});
```

### Processing Patterns

```javascript
// Pattern 1: eachMessage — process one message at a time
await consumer.run({
  eachMessage: async ({ topic, partition, message, heartbeat }) => {
    const event = JSON.parse(message.value.toString());
    
    // Process the message
    await processEvent(event);
    
    // For long processing, send heartbeat to prevent session timeout
    await heartbeat();
    
    // Offset auto-committed after this function returns successfully
  }
});

// Pattern 2: eachBatch — process multiple messages at once (higher throughput)
await consumer.run({
  eachBatch: async ({ batch, heartbeat, commitOffsetsIfNecessary, isRunning }) => {
    for (const message of batch.messages) {
      // Check if consumer is still running (graceful shutdown)
      if (!isRunning()) break;
      
      const event = JSON.parse(message.value.toString());
      await processEvent(event);
      
      // Commit offset after each message (or batch)
      await commitOffsetsIfNecessary();
      await heartbeat();
    }
  }
});
```

### Offset Management (Critical!)

```javascript
// AUTO-COMMIT (default) — offsets committed automatically every 5 seconds
const consumer = kafka.consumer({
  groupId: 'email-service',
  // Default: autoCommit enabled
});

// MANUAL COMMIT — you control exactly when offsets are committed
const consumer = kafka.consumer({
  groupId: 'payment-service',    // Payments need to be precise!
});

await consumer.run({
  autoCommit: false,              // Disable auto-commit
  eachMessage: async ({ topic, partition, message }) => {
    const event = JSON.parse(message.value.toString());
    
    // Process the payment
    await processPayment(event);
    
    // Only commit AFTER successful processing
    await consumer.commitOffsets([{
      topic,
      partition,
      offset: (Number(message.offset) + 1).toString()   // +1 = "next to read"
    }]);
  }
});
```

**Why manual commit matters:**

```
Auto-commit scenario:
  1. Consumer reads message at offset 5
  2. Auto-commit runs → commits offset 6
  3. Processing FAILS (payment gateway down)
  4. Consumer restarts → starts from offset 6 → SKIPPED offset 5!
  → Customer paid but order wasn't recorded 💀

Manual-commit scenario:
  1. Consumer reads message at offset 5
  2. Processing FAILS
  3. No commit happened
  4. Consumer restarts → starts from offset 5 → retries!
  → Message processed correctly ✅
```

---

### Error Handling & Dead Letter Topics

```javascript
// consumer-with-dlq.js
const DLQ_TOPIC = 'order-events.dlq';   // Dead Letter Queue topic

await consumer.run({
  eachMessage: async ({ topic, partition, message }) => {
    try {
      const event = JSON.parse(message.value.toString());
      await processEvent(event);
      
    } catch (error) {
      console.error(`Failed to process message:`, {
        topic, partition,
        offset: message.offset,
        error: error.message
      });
      
      // Send to Dead Letter Topic for manual investigation
      await producer.send({
        topic: DLQ_TOPIC,
        messages: [{
          key: message.key,
          value: message.value,          // Original message
          headers: {
            ...message.headers,
            'dlq-reason': error.message,
            'dlq-timestamp': new Date().toISOString(),
            'original-topic': topic,
            'original-partition': String(partition),
            'original-offset': message.offset,
            'retry-count': String(
              Number(message.headers?.['retry-count'] || 0) + 1
            )
          }
        }]
      });
      
      // Don't throw — let the offset advance (message is in DLQ now)
    }
  }
});
```

### Retry with Backoff

```javascript
async function processWithRetry(event, maxRetries = 3) {
  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      await processEvent(event);
      return;  // Success — exit retry loop
    } catch (error) {
      if (attempt === maxRetries) throw error;  // Final attempt failed
      
      const delay = Math.min(1000 * Math.pow(2, attempt), 10000);  // Exponential backoff
      console.log(`Retry ${attempt}/${maxRetries} in ${delay}ms...`);
      await new Promise(r => setTimeout(r, delay));
    }
  }
}
```

---

## 🔄 Consumer Group Rebalancing

When consumers join or leave a group, partitions get redistributed:

```
Initial state (3 partitions, 2 consumers):
  Consumer A: P0, P1
  Consumer B: P2

Consumer C joins → REBALANCE:
  Consumer A: P0
  Consumer B: P1
  Consumer C: P2

Consumer B crashes → REBALANCE:
  Consumer A: P0, P1
  Consumer C: P2
```

**During rebalance, no messages are processed.** This is called "stop-the-world" rebalance.

**KafkaJS rebalance events:**

```javascript
consumer.on('consumer.group_join', ({ payload }) => {
  console.log(`Joined group. Member: ${payload.memberId}`);
  console.log(`Assigned partitions:`, payload.memberAssignment);
});

consumer.on('consumer.rebalancing', () => {
  console.log('Rebalancing started...');
});

consumer.on('consumer.crash', ({ payload }) => {
  console.error('Consumer crashed:', payload.error);
});
```

---

## 🧩 Admin Client — Managing Topics Programmatically

```javascript
// admin.js
const admin = kafka.admin();

async function setupTopics() {
  await admin.connect();

  // Create topics
  await admin.createTopics({
    topics: [
      {
        topic: 'order-events',
        numPartitions: 6,
        replicationFactor: 1,
        configEntries: [
          { name: 'retention.ms', value: String(7 * 24 * 60 * 60 * 1000) },  // 7 days
          { name: 'cleanup.policy', value: 'delete' },
        ]
      },
      {
        topic: 'order-events.dlq',
        numPartitions: 1,
        replicationFactor: 1,
        configEntries: [
          { name: 'retention.ms', value: String(30 * 24 * 60 * 60 * 1000) }, // 30 days
        ]
      },
      {
        topic: 'user-events',
        numPartitions: 3,
        replicationFactor: 1,
        configEntries: [
          { name: 'cleanup.policy', value: 'compact' },  // Keep latest per key
        ]
      }
    ]
  });
  
  console.log('Topics created!');

  // List topics
  const topics = await admin.listTopics();
  console.log('All topics:', topics);

  // Get topic metadata
  const metadata = await admin.fetchTopicMetadata({ topics: ['order-events'] });
  console.log('Partitions:', metadata.topics[0].partitions.length);

  // Check consumer group offsets
  const offsets = await admin.fetchOffsets({ groupId: 'email-service', topics: ['order-events'] });
  console.log('Consumer offsets:', offsets);

  await admin.disconnect();
}

setupTopics().catch(console.error);
```

---

## 🛡️ Graceful Shutdown

```javascript
// Proper shutdown — don't lose in-flight messages
const signals = ['SIGINT', 'SIGTERM'];

signals.forEach(signal => {
  process.on(signal, async () => {
    console.log(`Received ${signal}. Shutting down gracefully...`);
    try {
      await consumer.disconnect();   // Stop consuming, commit final offsets
      await producer.disconnect();   // Flush pending messages
      console.log('Disconnected cleanly.');
      process.exit(0);
    } catch (error) {
      console.error('Error during shutdown:', error);
      process.exit(1);
    }
  });
});
```

---

## 📋 Configuration Cheatsheet

### Producer Settings

| Setting | Default | Recommended | Purpose |
|:---|:---|:---|:---|
| `acks` | -1 (all) | -1 for critical | How many broker ACKs needed |
| `idempotent` | false | **true** | Prevent duplicates on retry |
| `maxInFlightRequests` | - | ≤5 | Concurrent requests (must ≤5 if idempotent) |
| `compression` | none | gzip or snappy | Reduce message size |

### Consumer Settings

| Setting | Default | Recommended | Purpose |
|:---|:---|:---|:---|
| `groupId` | required | per-service name | Consumer group identity |
| `sessionTimeout` | 30000 | 30000 | Max time before consumer considered dead |
| `heartbeatInterval` | 3000 | 3000 | How often to ping broker |
| `autoCommit` | true | **false** for critical | When offsets are committed |
| `maxBytesPerPartition` | 1MB | 1MB | Max fetch size per partition |

---

## ✅ Self-Check Before Moving On

- [ ] I can configure a producer with acks, idempotency, and compression
- [ ] I understand auto-commit vs manual commit and when to use each
- [ ] I can implement a Dead Letter Topic for failed messages
- [ ] I know how consumer group rebalancing works
- [ ] I can use the Admin client to create and manage topics
- [ ] I handle graceful shutdown properly

---

**Next:** [[04-Production-Patterns]] — Full Real-World Inventory Sync Project
