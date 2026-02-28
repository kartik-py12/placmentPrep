# Deep Dive: gRPC with Node.js ⚡

> *"REST is great for external APIs. But for internal service-to-service calls where you control both ends? gRPC is 7-10x faster, type-safe, and generates client/server code automatically."*

---

## 🧠 gRPC vs REST — When to Use Which

<table style="width:100%; border-collapse: collapse;">
<tr style="background: rgba(139,92,246,0.2);">
<th style="padding: 12px;">Aspect</th>
<th style="padding: 12px;">REST</th>
<th style="padding: 12px;">gRPC</th>
</tr>
<tr style="background: rgba(34,197,94,0.1);">
<td style="padding: 10px;"><b>Protocol</b></td>
<td style="padding: 10px;">HTTP/1.1 (text-based JSON)</td>
<td style="padding: 10px;">HTTP/2 (binary Protobuf)</td>
</tr>
<tr style="background: rgba(239,68,68,0.1);">
<td style="padding: 10px;"><b>Speed</b></td>
<td style="padding: 10px;">Slower (JSON parse/serialize)</td>
<td style="padding: 10px;">7-10x faster (binary serialization)</td>
</tr>
<tr style="background: rgba(34,197,94,0.1);">
<td style="padding: 10px;"><b>Type Safety</b></td>
<td style="padding: 10px;">None (pray the JSON matches)</td>
<td style="padding: 10px;">Strong (Protobuf schema enforced)</td>
</tr>
<tr style="background: rgba(239,68,68,0.1);">
<td style="padding: 10px;"><b>Streaming</b></td>
<td style="padding: 10px;">Workarounds (SSE, WebSocket)</td>
<td style="padding: 10px;">Built-in (4 types of streaming)</td>
</tr>
<tr style="background: rgba(34,197,94,0.1);">
<td style="padding: 10px;"><b>Code Gen</b></td>
<td style="padding: 10px;">Manual client code</td>
<td style="padding: 10px;">Auto-generated from .proto</td>
</tr>
<tr style="background: rgba(239,68,68,0.1);">
<td style="padding: 10px;"><b>Browser Support</b></td>
<td style="padding: 10px;">✅ Native</td>
<td style="padding: 10px;">❌ Needs grpc-web proxy</td>
</tr>
<tr style="background: rgba(34,197,94,0.1);">
<td style="padding: 10px;"><b>Use For</b></td>
<td style="padding: 10px;">External/public APIs</td>
<td style="padding: 10px;">Internal service-to-service</td>
</tr>
</table>

---

## 📦 Setup

```bash
npm install @grpc/grpc-js @grpc/proto-loader
```

---

## 📝 Define the Contract — Proto Files

```protobuf
// proto/product.proto
syntax = "proto3";

package shopkart.product;

// Service definition — like a REST controller
service ProductService {
  // Unary: one request → one response (like GET /products/:id)
  rpc GetProduct (GetProductRequest) returns (ProductResponse);

  // Unary: like POST /products
  rpc CreateProduct (CreateProductRequest) returns (ProductResponse);

  // Server streaming: one request → stream of responses
  rpc ListProducts (ListProductsRequest) returns (stream ProductResponse);

  // Client streaming: stream of requests → one response
  rpc BulkUpdatePrices (stream PriceUpdate) returns (BulkUpdateResponse);

  // Bidirectional streaming: stream ↔ stream
  rpc LiveInventory (stream InventoryQuery) returns (stream InventoryUpdate);
}

// Messages (data structures)
message GetProductRequest {
  string product_id = 1;
}

message CreateProductRequest {
  string name = 1;
  string description = 2;
  double price = 3;
  int32 stock = 4;
  string category = 5;
}

message ProductResponse {
  string id = 1;
  string name = 2;
  string description = 3;
  double price = 4;
  int32 stock = 5;
  string category = 6;
  string created_at = 7;
  bool in_stock = 8;
}

message ListProductsRequest {
  string category = 1;
  int32 limit = 2;
  int32 offset = 3;
}

message PriceUpdate {
  string product_id = 1;
  double new_price = 2;
}

message BulkUpdateResponse {
  int32 updated_count = 1;
  repeated string failed_ids = 2;
}

message InventoryQuery {
  string product_id = 1;
}

message InventoryUpdate {
  string product_id = 1;
  int32 current_stock = 2;
  string warehouse = 3;
  string updated_at = 4;
}
```

```protobuf
// proto/order.proto
syntax = "proto3";

package shopkart.order;

service OrderService {
  rpc CreateOrder (CreateOrderRequest) returns (OrderResponse);
  rpc GetOrder (GetOrderRequest) returns (OrderResponse);
  rpc GetUserOrders (GetUserOrdersRequest) returns (stream OrderResponse);
}

message CreateOrderRequest {
  string user_id = 1;
  repeated OrderItem items = 2;
  string payment_method = 3;
}

message OrderItem {
  string product_id = 1;
  int32 quantity = 2;
}

message OrderResponse {
  string id = 1;
  string user_id = 2;
  repeated OrderItem items = 3;
  double total = 4;
  string status = 5;
  string created_at = 6;
}

message GetOrderRequest {
  string order_id = 1;
}

message GetUserOrdersRequest {
  string user_id = 1;
  int32 limit = 2;
}
```

---

## 🖥️ gRPC Server

```javascript
// grpc-server/productServer.js
const grpc = require('@grpc/grpc-js');
const protoLoader = require('@grpc/proto-loader');
const path = require('path');

// Load proto file
const PROTO_PATH = path.join(__dirname, '../proto/product.proto');
const packageDef = protoLoader.loadSync(PROTO_PATH, {
  keepCase: true,     // Don't convert to camelCase
  longs: String,
  enums: String,
  defaults: true,
  oneofs: true,
});

const proto = grpc.loadPackageDefinition(packageDef).shopkart.product;

// In-memory database (replace with real DB)
const products = new Map();
products.set('PROD-1', {
  id: 'PROD-1', name: 'iPhone 15', description: 'Latest iPhone',
  price: 79999, stock: 150, category: 'electronics', created_at: new Date().toISOString(),
});
products.set('PROD-2', {
  id: 'PROD-2', name: 'Nike Air Max', description: 'Running shoes',
  price: 12999, stock: 300, category: 'footwear', created_at: new Date().toISOString(),
});
products.set('PROD-3', {
  id: 'PROD-3', name: 'MacBook Pro', description: 'M3 chip',
  price: 249999, stock: 50, category: 'electronics', created_at: new Date().toISOString(),
});

// Service implementation
const productService = {
  // Unary RPC
  GetProduct(call, callback) {
    const product = products.get(call.request.product_id);
    
    if (!product) {
      return callback({
        code: grpc.status.NOT_FOUND,
        message: `Product ${call.request.product_id} not found`,
      });
    }

    callback(null, {
      ...product,
      in_stock: product.stock > 0,
    });
  },

  // Unary RPC
  CreateProduct(call, callback) {
    const id = `PROD-${Date.now()}`;
    const product = {
      id,
      ...call.request,
      created_at: new Date().toISOString(),
    };
    products.set(id, product);

    callback(null, { ...product, in_stock: product.stock > 0 });
  },

  // Server streaming RPC
  ListProducts(call) {
    const { category, limit, offset } = call.request;
    let items = Array.from(products.values());

    if (category) {
      items = items.filter(p => p.category === category);
    }

    const sliced = items.slice(offset || 0, (offset || 0) + (limit || 100));

    for (const product of sliced) {
      call.write({ ...product, in_stock: product.stock > 0 });
    }

    call.end();
  },

  // Client streaming RPC
  BulkUpdatePrices(call, callback) {
    let updatedCount = 0;
    const failedIds = [];

    call.on('data', (update) => {
      const product = products.get(update.product_id);
      if (product) {
        product.price = update.new_price;
        products.set(update.product_id, product);
        updatedCount++;
        console.log(`💰 Updated price: ${update.product_id} → ₹${update.new_price}`);
      } else {
        failedIds.push(update.product_id);
      }
    });

    call.on('end', () => {
      callback(null, { updated_count: updatedCount, failed_ids: failedIds });
    });

    call.on('error', (err) => {
      console.error('Stream error:', err.message);
    });
  },

  // Bidirectional streaming RPC
  LiveInventory(call) {
    call.on('data', (query) => {
      const product = products.get(query.product_id);
      if (product) {
        call.write({
          product_id: product.id,
          current_stock: product.stock,
          warehouse: 'WH-MUM',
          updated_at: new Date().toISOString(),
        });
      }
    });

    call.on('end', () => {
      call.end();
    });
  },
};

// Start gRPC server
function startGrpcServer(port = 50051) {
  const server = new grpc.Server();
  server.addService(proto.ProductService.service, productService);

  server.bindAsync(
    `0.0.0.0:${port}`,
    grpc.ServerCredentials.createInsecure(),
    (err, boundPort) => {
      if (err) {
        console.error('Failed to start gRPC server:', err);
        return;
      }
      console.log(`⚡ gRPC ProductService running on port ${boundPort}`);
    }
  );

  return server;
}

module.exports = { startGrpcServer };
```

---

## 📡 gRPC Client

```javascript
// grpc-client/productClient.js
const grpc = require('@grpc/grpc-js');
const protoLoader = require('@grpc/proto-loader');
const path = require('path');

const PROTO_PATH = path.join(__dirname, '../proto/product.proto');
const packageDef = protoLoader.loadSync(PROTO_PATH, {
  keepCase: true, longs: String, enums: String, defaults: true, oneofs: true,
});
const proto = grpc.loadPackageDefinition(packageDef).shopkart.product;

class ProductClient {
  constructor(address = 'localhost:50051') {
    this.client = new proto.ProductService(
      address,
      grpc.credentials.createInsecure(),
      {
        'grpc.keepalive_time_ms': 10000,
        'grpc.keepalive_timeout_ms': 5000,
      }
    );
  }

  // Unary call (promisified)
  getProduct(productId) {
    return new Promise((resolve, reject) => {
      this.client.GetProduct({ product_id: productId }, (err, response) => {
        if (err) reject(err);
        else resolve(response);
      });
    });
  }

  createProduct(data) {
    return new Promise((resolve, reject) => {
      this.client.CreateProduct(data, (err, response) => {
        if (err) reject(err);
        else resolve(response);
      });
    });
  }

  // Server streaming (returns async iterable)
  async *listProducts(filters = {}) {
    const call = this.client.ListProducts(filters);

    for await (const product of call) {
      yield product;
    }
  }

  // Client streaming
  bulkUpdatePrices(updates) {
    return new Promise((resolve, reject) => {
      const call = this.client.BulkUpdatePrices((err, response) => {
        if (err) reject(err);
        else resolve(response);
      });

      for (const update of updates) {
        call.write(update);
      }
      call.end();
    });
  }

  // Bidirectional streaming
  liveInventory() {
    const call = this.client.LiveInventory();
    return call;
  }
}

module.exports = new ProductClient();
```

---

## 🧪 Demo — Using the Client

```javascript
// demo.js
const { startGrpcServer } = require('./grpc-server/productServer');
const productClient = require('./grpc-client/productClient');

async function demo() {
  // Start server
  startGrpcServer(50051);
  await new Promise(r => setTimeout(r, 1000)); // Wait for server

  console.log('\n=== Unary: Get Product ===');
  const product = await productClient.getProduct('PROD-1');
  console.log('Product:', product);

  console.log('\n=== Unary: Create Product ===');
  const newProduct = await productClient.createProduct({
    name: 'Wireless Mouse',
    description: 'Bluetooth ergonomic',
    price: 1999,
    stock: 500,
    category: 'electronics',
  });
  console.log('Created:', newProduct);

  console.log('\n=== Server Streaming: List Electronics ===');
  for await (const p of productClient.listProducts({ category: 'electronics' })) {
    console.log(`  - ${p.name}: ₹${p.price} (stock: ${p.stock})`);
  }

  console.log('\n=== Client Streaming: Bulk Price Update ===');
  const result = await productClient.bulkUpdatePrices([
    { product_id: 'PROD-1', new_price: 74999 },
    { product_id: 'PROD-2', new_price: 11999 },
    { product_id: 'PROD-999', new_price: 100 },  // Doesn't exist
  ]);
  console.log('Updated:', result.updated_count, 'Failed:', result.failed_ids);

  console.log('\n=== Bidirectional: Live Inventory ===');
  const stream = productClient.liveInventory();
  
  stream.on('data', (update) => {
    console.log(`  📦 ${update.product_id}: ${update.current_stock} units @ ${update.warehouse}`);
  });

  stream.write({ product_id: 'PROD-1' });
  stream.write({ product_id: 'PROD-2' });
  stream.write({ product_id: 'PROD-3' });

  setTimeout(() => {
    stream.end();
    console.log('\n✅ Demo complete');
    process.exit(0);
  }, 1000);
}

demo().catch(console.error);
```

---

## 🔌 Using gRPC Inside Express (REST Gateway to gRPC)

```javascript
// api-gateway/routes/products.js
const productClient = require('../grpc-clients/productClient');

// REST endpoint that calls gRPC internally
router.get('/:id', async (req, res) => {
  try {
    const product = await productClient.getProduct(req.params.id);
    res.json(product);
  } catch (err) {
    if (err.code === 5) {  // grpc.status.NOT_FOUND
      return res.status(404).json({ error: 'Product not found' });
    }
    res.status(500).json({ error: err.message });
  }
});

// Stream products as JSON array
router.get('/', async (req, res) => {
  const products = [];
  for await (const product of productClient.listProducts({
    category: req.query.category,
    limit: parseInt(req.query.limit) || 50,
  })) {
    products.push(product);
  }
  res.json(products);
});
```

> [!info] 🗣️ Interview Answer
> "We use gRPC for internal service-to-service communication at ShopKart. The API Gateway exposes REST endpoints for browsers/mobile apps, but internally proxies to gRPC services. This gives us type safety through Protobuf contracts, 7-10x better performance from binary serialization and HTTP/2, and built-in streaming for real-time features like live inventory updates. For the public API, we keep REST because browsers support it natively."

---

| [← Saga Pattern](04-Saga-Pattern-Implementation.md) | [Dashboard](../00-Dashboard.md) | [Auth in Microservices →](06-Auth-In-Microservices.md) |
|:--|:--:|--:|
