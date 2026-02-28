# 01 — Protocol Buffers (Protobuf)

> **Pre-req:** Read [00-API-Communication-Fundamentals.md](./00-API-Communication-Fundamentals.md) — JSON vs binary.  
> **Goal:** Master `.proto` files — the schema language behind gRPC.

---

## 1 — What is Protocol Buffers?

**Protobuf** (Protocol Buffers) is Google's language-neutral, platform-neutral mechanism for serializing structured data. Think of it as **JSON but binary, smaller, faster, and with a schema**.

```
┌─────────────┐         ┌───────────────┐        ┌─────────────┐
│  .proto file │ ──────→ │  protoc       │ ──────→│ Generated   │
│  (Schema)    │  write  │  (Compiler)   │ compile│ Code (JS,   │
│              │         │               │        │ Go, Java..) │
└─────────────┘         └───────────────┘        └─────────────┘
```

### 1.1 — The Key Insight

> You define your data structure **once** in a `.proto` file, then protoc generates code for **any language** — JavaScript, Go, Java, Python, C++, Rust...

```
                    .proto
                      │
         ┌────────────┼────────────┐
         ▼            ▼            ▼
    user_pb.js   user.pb.go   User.java
    (Node.js)    (Go)         (Java)
```

All three languages can now serialize/deserialize the **same data** with zero ambiguity.

---

## 2 — Your First .proto File

### 2.1 — Syntax

```protobuf
// user.proto

syntax = "proto3";             // Always use proto3 (latest)

package shopkart.users;       // Namespace to avoid conflicts

// A message is like a struct/class/interface
message User {
  int32  id    = 1;            // Field number 1
  string name  = 2;            // Field number 2
  string email = 3;            // Field number 3
  bool   is_active = 4;        // Field number 4
}
```

### 2.2 — What Each Part Means

| Part | Purpose |
|------|---------|
| `syntax = "proto3"` | Use Protocol Buffers version 3 (default for gRPC) |
| `package` | Namespace — prevents naming conflicts between .proto files |
| `message` | Defines a data structure (like a class or interface) |
| `int32`, `string`, `bool` | Field types (see full list below) |
| `= 1`, `= 2` | **Field numbers** — NOT default values! Used for binary encoding |

### 2.3 — Field Numbers Are Critical

```protobuf
message User {
  string name  = 1;   // Encoded as: field 1, type string
  string email = 2;   // Encoded as: field 2, type string
}
```

<table><tr><td style="background:#ef444430; padding:12px;">
<strong>🔴 Field numbers are NOT values — they are wire identifiers!</strong><br/>
<code>= 1</code> means "this field is encoded as tag 1 on the wire."<br/>
Once assigned, <strong>NEVER change or reuse</strong> a field number — it breaks backward compatibility.
</td></tr></table>

**Field number rules:**
- Range: 1 to 536,870,911
- Numbers 1-15 use 1 byte to encode → use for **frequently used fields**
- Numbers 16-2047 use 2 bytes
- 19000-19999 are reserved by protobuf

---

## 3 — Scalar Types

### 3.1 — Complete Type Reference

| Proto Type | Default Value | Go | JavaScript | Java | Notes |
|-----------|:---:|:---:|:---:|:---:|-------|
| `int32` | 0 | int32 | number | int | Standard integer |
| `int64` | 0 | int64 | number/Long | long | Large integer |
| `uint32` | 0 | uint32 | number | int | Unsigned |
| `uint64` | 0 | uint64 | number/Long | long | Unsigned large |
| `sint32` | 0 | int32 | number | int | Efficient for negative numbers |
| `sint64` | 0 | int64 | number/Long | long | Efficient for negative numbers |
| `float` | 0.0 | float32 | number | float | 32-bit floating point |
| `double` | 0.0 | float64 | number | double | 64-bit floating point |
| `bool` | false | bool | boolean | boolean | True/false |
| `string` | "" | string | string | String | UTF-8 text |
| `bytes` | empty | []byte | Buffer | ByteString | Raw binary |

### 3.2 — Which Number Type to Use?

```
Positive only, small:  uint32
Positive only, large:  uint64
Can be negative:       sint32 / sint64  (NOT int32!)
General purpose:       int32 / int64
Money/prices:          int64 (store cents, not dollars)
Coordinates/science:   double
```

> [!warning] Don't use float/double for money!
> `float` can't represent 19.99 exactly. Store prices in **cents as int64**: 1999 = ₹19.99

---

## 4 — Complex Types

### 4.1 — Enums

```protobuf
enum OrderStatus {
  ORDER_STATUS_UNSPECIFIED = 0;  // Always have a 0 value
  ORDER_STATUS_PENDING     = 1;
  ORDER_STATUS_CONFIRMED   = 2;
  ORDER_STATUS_SHIPPED     = 3;
  ORDER_STATUS_DELIVERED   = 4;
  ORDER_STATUS_CANCELLED   = 5;
}

message Order {
  int64       id     = 1;
  OrderStatus status = 2;   // Uses the enum
}
```

<table><tr><td style="background:#f59e0b30; padding:12px;">
<strong>⚠️ Enum Rules</strong><br/>
1. First value MUST be 0 (it's the default)<br/>
2. Name it <code>UNSPECIFIED</code> or <code>UNKNOWN</code> — don't give 0 a real meaning<br/>
3. Prefix values with enum name: <code>ORDER_STATUS_PENDING</code> not just <code>PENDING</code>
</td></tr></table>

### 4.2 — Nested Messages

```protobuf
message Address {
  string street  = 1;
  string city    = 2;
  string state   = 3;
  string pincode = 4;
}

message User {
  int32   id      = 1;
  string  name    = 2;
  Address address = 3;    // Nested message as a field type
}
```

### 4.3 — Repeated Fields (Arrays/Lists)

```protobuf
message Order {
  int64          id    = 1;
  string         buyer = 2;
  repeated Item  items = 3;    // List of items
  repeated string tags = 4;    // List of strings
}

message Item {
  string name     = 1;
  int32  quantity = 2;
  int64  price_cents = 3;
}
```

### 4.4 — Maps

```protobuf
message Product {
  int64              id         = 1;
  string             name       = 2;
  map<string, string> metadata  = 3;  // key-value pairs
  map<string, int32>  inventory = 4;  // warehouse_id → stock count
}
```

**Map limitations:**
- Keys can only be integer or string types
- Values can be any type except another map
- Maps cannot be `repeated`

### 4.5 — Oneof (Exactly One Of)

```protobuf
message Payment {
  int64 order_id = 1;
  int64 amount_cents = 2;

  oneof payment_method {
    CreditCard  credit_card  = 3;
    UPI         upi          = 4;
    NetBanking  net_banking  = 5;
  }
}

message CreditCard {
  string number   = 1;
  string expiry   = 2;
  string cvv      = 3;
}

message UPI {
  string vpa = 1;   // amit@upi
}

message NetBanking {
  string bank_code  = 1;
  string account_id = 2;
}
```

> Only ONE of `credit_card`, `upi`, or `net_banking` can be set at a time. Setting one clears the others.

---

## 5 — Well-Known Types (Google's Standard Library)

```protobuf
import "google/protobuf/timestamp.proto";
import "google/protobuf/duration.proto";
import "google/protobuf/empty.proto";
import "google/protobuf/wrappers.proto";

message Order {
  int64                     id         = 1;
  google.protobuf.Timestamp created_at = 2;   // Date/time
  google.protobuf.Duration  eta        = 3;   // Time duration
}

// For nullable values (proto3 scalars can't be null)
message UserUpdate {
  google.protobuf.StringValue name  = 1;  // null = not provided
  google.protobuf.Int32Value  age   = 2;  // null = not provided
}
```

| Type | Use For |
|------|---------|
| `Timestamp` | Points in time (created_at, updated_at) |
| `Duration` | Time spans (timeout, ETA) |
| `Empty` | RPCs that return nothing |
| `StringValue`, `Int32Value`, etc. | Nullable scalar fields |
| `FieldMask` | Partial updates (PATCH-like) |
| `Any` | Dynamic types (avoid if possible) |

---

## 6 — Defining Services (The gRPC Part)

```protobuf
// shopkart/user_service.proto

syntax = "proto3";
package shopkart.users;

service UserService {
  // Unary: one request → one response (like REST)
  rpc GetUser (GetUserRequest) returns (GetUserResponse);
  
  // Unary: create
  rpc CreateUser (CreateUserRequest) returns (CreateUserResponse);
  
  // Server streaming: one request → stream of responses
  rpc ListUsers (ListUsersRequest) returns (stream User);
  
  // Client streaming: stream of requests → one response
  rpc UploadProfilePhotos (stream PhotoChunk) returns (UploadResult);
  
  // Bi-directional streaming
  rpc Chat (stream ChatMessage) returns (stream ChatMessage);
}

// Request/Response messages
message GetUserRequest {
  int32 id = 1;
}

message GetUserResponse {
  User user = 1;
}

message CreateUserRequest {
  string name  = 1;
  string email = 2;
}

message CreateUserResponse {
  User user = 1;
}

message ListUsersRequest {
  int32 page_size = 1;
  string page_token = 2;
}

message User {
  int32  id       = 1;
  string name     = 2;
  string email    = 3;
  bool   is_active = 4;
}
```

### 6.1 — Service Definition Rules

| Rule | Why |
|------|-----|
| Separate Request/Response messages | Don't reuse — each RPC may evolve independently |
| Name: `rpc GetUser (GetUserRequest) returns (GetUserResponse)` | Clear naming convention |
| Use `stream` keyword for streaming | `stream` before parameter = client streaming, before return = server streaming |

---

## 7 — Schema Evolution (Backward Compatibility)

### 7.1 — Safe Changes ✅

```protobuf
// Version 1
message User {
  int32  id   = 1;
  string name = 2;
}

// Version 2 — SAFE additions
message User {
  int32  id    = 1;
  string name  = 2;
  string email = 3;    // ✅ New field with NEW number
  bool   active = 4;   // ✅ New field with NEW number
}
```

Old clients simply **ignore** fields 3 and 4. New clients see 3 and 4 as defaults ("", false) when talking to old servers.

### 7.2 — Breaking Changes ❌

```protobuf
// ❌ NEVER DO THESE:

// 1. Don't change field numbers
message User {
  int32  id   = 2;   // ❌ Was 1, now 2 — BREAKS everything
  string name = 1;   // ❌ Was 2, now 1
}

// 2. Don't change field types
message User {
  string id  = 1;    // ❌ Was int32, now string — BREAKS
}

// 3. Don't reuse deleted field numbers
message User {
  // removed: string name = 2;
  string full_name = 2;  // ❌ Reusing field 2 — BREAKS old clients
}
```

### 7.3 — The `reserved` Keyword

```protobuf
message User {
  reserved 2, 5;                   // These field numbers can NEVER be reused
  reserved "name", "nickname";     // These names can NEVER be reused

  int32  id         = 1;
  string full_name  = 3;           // Use new number instead
  string email      = 4;
}
```

### 7.4 — Evolution Cheatsheet

<table>
<tr><td style="background:#22c55e20; padding:12px;">
<strong>✅ SAFE</strong><br/>
• Add new fields (with new numbers)<br/>
• Add new enum values<br/>
• Add new RPCs to a service<br/>
• Remove a field (but reserve its number!)<br/>
• Rename a field (number stays same)
</td></tr>
<tr><td style="background:#ef444430; padding:12px;">
<strong>❌ BREAKING</strong><br/>
• Change a field number<br/>
• Change a field type<br/>
• Reuse a deleted field number<br/>
• Change <code>repeated</code> to scalar or vice versa<br/>
• Rename an enum value
</td></tr>
</table>

---

## 8 — Code Generation

### 8.1 — Installing protoc

```bash
# macOS
brew install protobuf

# Linux
apt install -y protobuf-compiler

# Windows
choco install protoc

# Verify
protoc --version
```

### 8.2 — Generating JavaScript Code

```bash
# Install grpc-tools (includes protoc plugin for Node.js)
npm install grpc-tools @grpc/proto-loader

# Generate JS code
npx grpc_tools_node_protoc \
  --js_out=import_style=commonjs,binary:./generated \
  --grpc_out=grpc_js:./generated \
  --proto_path=./protos \
  ./protos/user_service.proto
```

### 8.3 — Dynamic Loading (Simpler for Node.js)

```js
// Instead of code generation, Node.js can load .proto at runtime
const grpc = require('@grpc/grpc-js');
const protoLoader = require('@grpc/proto-loader');

const packageDefinition = protoLoader.loadSync('./protos/user_service.proto', {
  keepCase: true,        // Don't convert to camelCase
  longs: String,         // int64 as strings (JS can't handle large ints)
  enums: String,         // Enums as string names
  defaults: true,        // Include default values
  oneofs: true           // Include virtual oneof properties
});

const proto = grpc.loadPackageDefinition(packageDefinition);
const userService = proto.shopkart.users;

// Now you can use userService.UserService for client/server
```

> [!tip] For Node.js
> Dynamic loading (`@grpc/proto-loader`) is simpler than code generation. Most Node.js projects use this approach. Code generation is more common in Go/Java.

---

## 9 — Proto File Organization (Real Projects)

```
protos/
├── shopkart/
│   ├── common/
│   │   ├── money.proto          # Shared Money type
│   │   ├── pagination.proto     # PageRequest/PageResponse
│   │   └── address.proto        # Shared Address type
│   ├── users/
│   │   └── user_service.proto   # UserService + messages
│   ├── orders/
│   │   └── order_service.proto  # OrderService + messages
│   ├── inventory/
│   │   └── inventory_service.proto
│   └── payments/
│       └── payment_service.proto
```

### Importing Shared Types

```protobuf
// order_service.proto
syntax = "proto3";
package shopkart.orders;

import "shopkart/common/money.proto";
import "shopkart/common/address.proto";

message Order {
  int64                id              = 1;
  shopkart.common.Money total_amount   = 2;
  shopkart.common.Address ship_address = 3;
}
```

---

## 10 — Protobuf vs JSON vs XML — Final Comparison

| Feature | Protobuf | JSON | XML |
|---------|:---:|:---:|:---:|
| Format | Binary | Text | Text |
| Size | **Smallest** | Medium | Largest |
| Speed | **Fastest** | Medium | Slowest |
| Schema | Required (.proto) | Optional (JSON Schema) | Optional (XSD) |
| Human-readable | ❌ | ✅ | ✅ |
| Type safety | ✅ Compile-time | ❌ Runtime | ⚠️ With XSD |
| Code generation | ✅ Built-in | ⚠️ 3rd party | ⚠️ 3rd party |
| Backward compatible | ✅ By design | ⚠️ Manual | ⚠️ Manual |
| Browser support | ❌ | ✅ Native | ✅ Native |

---

## Self-Check

- [ ] I can write a .proto file from scratch with messages and fields
- [ ] I understand field numbers and why they must never change
- [ ] I know when to use int32 vs sint32 vs uint32
- [ ] I can use enums, nested messages, repeated, maps, and oneof
- [ ] I know the well-known types (Timestamp, Duration, Empty, wrappers)
- [ ] I can define a gRPC service with different RPC types
- [ ] I understand backward-compatible vs breaking schema changes
- [ ] I know how to use `reserved` for safe field removal
- [ ] I can load .proto files dynamically in Node.js

---

**Next →** [02-gRPC-Core-Concepts.md](./02-gRPC-Core-Concepts.md) — The 4 RPC types, channels, metadata, deadlines, and error handling
