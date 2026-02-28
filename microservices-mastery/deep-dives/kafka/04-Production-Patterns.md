# Deep Dive: Kafka Hands-On with Node.js 🔥

> *"Stop reading theory. Let's build a real-time inventory sync system where 3 warehouse services read from the same Kafka topic independently."*

---

## 🎯 What We're Building

```mermaid
graph LR
    OS[Order Service<br/>Producer] -->|order-events| K[Kafka Topic<br/>6 partitions]
    
    K --> WH1[Warehouse Mumbai<br/>Consumer Group: wh-mumbai]
    K --> WH2[Warehouse Delhi<br/>Consumer Group: wh-delhi]
    K --> WH3[Warehouse Bangalore<br/>Consumer Group: wh-blr]
    K --> AN[Analytics<br/>Consumer Group: analytics]
    
    style K fill:#f59e0b,stroke:#333,color:#000
```

Each warehouse reads **ALL** events independently. That's the power of consumer groups.

---

## 📦 Project Setup

```bash
mkdir kafka-inventory-sync && cd kafka-inventory-sync
npm init -y
npm install kafkajs express uuid winston
```

```javascript
// lib/kafka.js
const { Kafka, logLevel } = require('kafkajs');

const kafka = new Kafka({
  clientId: 'shopkart-inventory',
  brokers: (process.env.KAFKA_BROKERS || 'localhost:9092').split(','),
  logLevel: logLevel.WARN,
  retry: { initialRetryTime: 300, retries: 8 },
});

module.exports = kafka;
```

---

## 🛠️ Topic Setup Script

```javascript
// scripts/setup-topics.js
const kafka = require('../lib/kafka');

async function setup() {
  const admin = kafka.admin();
  await admin.connect();

  await admin.createTopics({
    topics: [
      {
        topic: 'order-events',
        numPartitions: 6,
        replicationFactor: 1,
        configEntries: [
          { name: 'retention.ms', value: '604800000' },  // 7 days
        ],
      },
      {
        topic: 'inventory-updates',
        numPartitions: 3,
        replicationFactor: 1,
        configEntries: [
          { name: 'cleanup.policy', value: 'compact' },  // Keep latest per key
        ],
      },
      {
        topic: 'order-events.dead-letter',
        numPartitions: 1,
        replicationFactor: 1,
      },
    ],
  });

  const topics = await admin.listTopics();
  console.log('✅ Topics:', topics);

  // Show topic details
  const metadata = await admin.fetchTopicMetadata({ topics: ['order-events'] });
  console.log('📊 Partitions:', metadata.topics[0].partitions.length);

  await admin.disconnect();
}

setup().catch(console.error);
```

---

## 📤 Producer — Order Service Publishing Events

```javascript
// producer/orderProducer.js
const kafka = require('../lib/kafka');
const { v4: uuid } = require('uuid');

class OrderProducer {
  constructor() {
    this.producer = kafka.producer({
      idempotent: true,            // Avoid duplicate messages
      maxInFlightRequests: 5,
      allowAutoTopicCreation: false,
    });
    this.connected = false;
  }

  async connect() {
    if (this.connected) return;
    await this.producer.connect();
    this.connected = true;

    this.producer.on('producer.disconnect', () => {
      this.connected = false;
      console.error('🔥 Producer disconnected');
    });

    console.log('🔥 Producer connected');
  }

  async publishOrderCreated(order) {
    await this.connect();

    const event = {
      eventId: uuid(),
      eventType: 'ORDER_CREATED',
      timestamp: new Date().toISOString(),
      data: {
        orderId: order.id,
        userId: order.userId,
        items: order.items.map(item => ({
          productId: item.productId,
          quantity: item.quantity,
          warehouseId: item.warehouseId,
        })),
        total: order.total,
      },
    };

    // Key = userId → all orders from same user go to same partition (ordering)
    const result = await this.producer.send({
      topic: 'order-events',
      messages: [{
        key: order.userId,
        value: JSON.stringify(event),
        headers: {
          'event-type': 'ORDER_CREATED',
          'correlation-id': order.correlationId || uuid(),
        },
      }],
    });

    console.log(`📤 ORDER_CREATED → partition ${result[0].partition}, offset ${result[0].baseOffset}`);
    return result;
  }

  // Batch publish for high throughput
  async publishBatch(orders) {
    await this.connect();

    const messages = orders.map(order => ({
      key: order.userId,
      value: JSON.stringify({
        eventId: uuid(),
        eventType: 'ORDER_CREATED',
        timestamp: new Date().toISOString(),
        data: order,
      }),
      headers: { 'event-type': 'ORDER_CREATED' },
    }));

    const result = await this.producer.sendBatch({
      topicMessages: [{
        topic: 'order-events',
        messages,
      }],
    });

    console.log(`📤 Batch: ${messages.length} events published`);
    return result;
  }

  async disconnect() {
    await this.producer.disconnect();
    this.connected = false;
  }
}

module.exports = new OrderProducer();
```

---

## 📥 Consumer — Warehouse Inventory Sync

```javascript
// consumers/warehouseConsumer.js
const kafka = require('../lib/kafka');

class WarehouseConsumer {
  constructor(warehouseId, warehouseCity) {
    this.warehouseId = warehouseId;
    this.warehouseCity = warehouseCity;
    // Each warehouse has its OWN consumer group
    this.consumer = kafka.consumer({
      groupId: `warehouse-${warehouseId}`,
      sessionTimeout: 30000,
      heartbeatInterval: 3000,
      rebalanceTimeout: 60000,
    });
    this.inventory = new Map();  // In-memory (use DB in production)
  }

  async start() {
    await this.consumer.connect();

    await this.consumer.subscribe({
      topics: ['order-events'],
      fromBeginning: false,
    });

    // Handle rebalancing events
    this.consumer.on('consumer.rebalancing', () => {
      console.log(`🔄 [${this.warehouseCity}] Rebalancing...`);
    });

    this.consumer.on('consumer.group_join', ({ payload }) => {
      console.log(`✅ [${this.warehouseCity}] Joined group. Assigned partitions:`,
        payload.memberAssignment['order-events']);
    });

    await this.consumer.run({
      partitionsConsumedConcurrently: 3,
      eachMessage: async ({ topic, partition, message, heartbeat }) => {
        const event = JSON.parse(message.value.toString());

        console.log(`📥 [${this.warehouseCity}] P${partition}:${message.offset} → ${event.eventType}`);

        try {
          await this.handleEvent(event);
          await heartbeat();
        } catch (err) {
          console.error(`❌ [${this.warehouseCity}] Error:`, err.message);
          await this.sendToDeadLetter(message, err);
        }
      },
    });

    console.log(`🏭 Warehouse ${this.warehouseCity} consumer started`);
  }

  async handleEvent(event) {
    switch (event.eventType) {
      case 'ORDER_CREATED':
        await this.processOrder(event.data);
        break;
      case 'ORDER_CANCELLED':
        await this.restoreInventory(event.data);
        break;
    }
  }

  async processOrder(orderData) {
    for (const item of orderData.items) {
      // Only process if this item is from OUR warehouse
      if (item.warehouseId !== this.warehouseId) continue;

      const current = this.inventory.get(item.productId) || 100;
      const updated = current - item.quantity;
      this.inventory.set(item.productId, updated);

      console.log(`📦 [${this.warehouseCity}] ${item.productId}: ${current} → ${updated} (-${item.quantity})`);

      if (updated < 10) {
        console.warn(`⚠️ [${this.warehouseCity}] LOW STOCK: ${item.productId} = ${updated}`);
      }
    }
  }

  async restoreInventory(orderData) {
    for (const item of orderData.items) {
      if (item.warehouseId !== this.warehouseId) continue;
      const current = this.inventory.get(item.productId) || 0;
      this.inventory.set(item.productId, current + item.quantity);
      console.log(`🔄 [${this.warehouseCity}] RESTORED: ${item.productId} +${item.quantity}`);
    }
  }

  async sendToDeadLetter(message, error) {
    const dlProducer = kafka.producer();
    await dlProducer.connect();
    await dlProducer.send({
      topic: 'order-events.dead-letter',
      messages: [{
        key: message.key,
        value: message.value,
        headers: {
          'original-topic': 'order-events',
          'error': error.message,
          'warehouse': this.warehouseId,
          'failed-at': new Date().toISOString(),
        },
      }],
    });
    await dlProducer.disconnect();
  }

  async stop() {
    await this.consumer.disconnect();
  }
}

module.exports = WarehouseConsumer;
```

---

## 🚀 Running Everything

```javascript
// index.js — Start all consumers + demo producer
const WarehouseConsumer = require('./consumers/warehouseConsumer');
const orderProducer = require('./producer/orderProducer');

async function main() {
  // Start 3 warehouse consumers (each reads ALL events independently)
  const mumbai = new WarehouseConsumer('WH-MUM', 'Mumbai');
  const delhi = new WarehouseConsumer('WH-DEL', 'Delhi');
  const blr = new WarehouseConsumer('WH-BLR', 'Bangalore');

  await Promise.all([
    mumbai.start(),
    delhi.start(),
    blr.start(),
  ]);

  // Simulate orders after consumers are ready
  setTimeout(async () => {
    console.log('\n--- Simulating Orders ---\n');

    await orderProducer.publishOrderCreated({
      id: 'ORD-001',
      userId: 'USER-42',
      items: [
        { productId: 'PHONE-X', quantity: 2, warehouseId: 'WH-MUM' },
        { productId: 'CASE-Y', quantity: 1, warehouseId: 'WH-DEL' },
      ],
      total: 45000,
    });

    await orderProducer.publishOrderCreated({
      id: 'ORD-002',
      userId: 'USER-99',
      items: [
        { productId: 'LAPTOP-Z', quantity: 1, warehouseId: 'WH-BLR' },
      ],
      total: 89000,
    });
  }, 3000);

  // Graceful shutdown
  process.on('SIGTERM', async () => {
    await Promise.all([mumbai.stop(), delhi.stop(), blr.stop()]);
    await orderProducer.disconnect();
    process.exit(0);
  });
}

main().catch(console.error);
```

**Expected output:**
```
🏭 Warehouse Mumbai consumer started
🏭 Warehouse Delhi consumer started
🏭 Warehouse Bangalore consumer started

--- Simulating Orders ---

📤 ORDER_CREATED → partition 2, offset 0
📥 [Mumbai] P2:0 → ORDER_CREATED
📦 [Mumbai] PHONE-X: 100 → 98 (-2)
📥 [Delhi] P2:0 → ORDER_CREATED
📦 [Delhi] CASE-Y: 100 → 99 (-1)
📥 [Bangalore] P2:0 → ORDER_CREATED
  (no items for Bangalore — skipped)

📤 ORDER_CREATED → partition 4, offset 0
📥 [Mumbai] P4:0 → ORDER_CREATED
📥 [Delhi] P4:0 → ORDER_CREATED
📥 [Bangalore] P4:0 → ORDER_CREATED
📦 [Bangalore] LAPTOP-Z: 100 → 99 (-1)
```

**Key Insight:** All 3 warehouses received BOTH events (different consumer groups). Each only processed items assigned to their warehouse.

---

## 🔁 Lag Monitoring — Are Consumers Keeping Up?

```javascript
// scripts/check-lag.js
const kafka = require('../lib/kafka');

async function checkLag() {
  const admin = kafka.admin();
  await admin.connect();

  const groups = ['warehouse-WH-MUM', 'warehouse-WH-DEL', 'warehouse-WH-BLR'];

  for (const groupId of groups) {
    const offsets = await admin.fetchOffsets({ groupId, topics: ['order-events'] });
    const topicOffsets = await admin.fetchTopicOffsets('order-events');

    let totalLag = 0;
    for (const partition of offsets) {
      const latest = topicOffsets.find(t => t.partition === partition.partition);
      const lag = parseInt(latest.offset) - parseInt(partition.offset);
      totalLag += lag;
    }

    console.log(`📊 ${groupId}: lag = ${totalLag} messages`);
  }

  await admin.disconnect();
}

checkLag().catch(console.error);
```

---

| [← Docker Compose](01-Docker-Compose-Multi-Service.md) | [Dashboard](../00-Dashboard.md) | [RabbitMQ Hands-On →](03-RabbitMQ-Hands-On-NodeJS.md) |
|:--|:--:|--:|
