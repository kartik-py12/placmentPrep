# 🌐 Computer Networks — Interview Essentials

---

## 1. OSI Model (7 Layers)

```mermaid
flowchart TD
    L7["7. Application<br/>HTTP, FTP, SMTP, DNS"] --> L6["6. Presentation<br/>Encryption, Compression"]
    L6 --> L5["5. Session<br/>Session management"]
    L5 --> L4["4. Transport<br/>TCP, UDP — Segments"]
    L4 --> L3["3. Network<br/>IP, ICMP — Packets"]
    L3 --> L2["2. Data Link<br/>Ethernet, MAC — Frames"]
    L2 --> L1["1. Physical<br/>Cables, Signals — Bits"]
    
    style L7 fill:#dc2626,color:#fff
    style L4 fill:#3b82f6,color:#fff
    style L3 fill:#22c55e,color:#000
    style L1 fill:#6b7280,color:#fff
```

**Mnemonic: "All People Seem To Need Data Processing"** (Application → Physical)

---

## 2. TCP/IP Model (4 Layers)

| TCP/IP Layer | OSI Equivalent | Protocols |
|---|---|---|
| Application | 5, 6, 7 | HTTP, HTTPS, FTP, SMTP, DNS, SSH |
| Transport | 4 | TCP, UDP |
| Internet | 3 | IP, ICMP, ARP |
| Network Access | 1, 2 | Ethernet, Wi-Fi |

---

## 3. TCP vs UDP

| Feature | TCP | UDP |
|---------|-----|-----|
| Connection | Connection-oriented | Connectionless |
| Reliability | Guaranteed delivery (ACK) | No guarantee |
| Ordering | In-order delivery | No ordering |
| Speed | Slower (overhead) | Faster |
| Header size | 20 bytes | 8 bytes |
| Flow control | Yes (sliding window) | No |
| Use cases | HTTP, FTP, Email, SSH | DNS, Video streaming, Gaming, VoIP |

### TCP 3-Way Handshake
```
Client → SYN → Server
Client ← SYN-ACK ← Server
Client → ACK → Server
Connection established!
```

### TCP 4-Way Termination
```
Client → FIN → Server
Client ← ACK ← Server
Client ← FIN ← Server
Client → ACK → Server
```

---

## 4. HTTP/HTTPS

### HTTP Methods
| Method | Purpose | Idempotent? | Safe? |
|--------|---------|-------------|-------|
| GET | Read | Yes | Yes |
| POST | Create | No | No |
| PUT | Replace | Yes | No |
| PATCH | Partial update | No | No |
| DELETE | Delete | Yes | No |

### HTTP Status Codes
```
1xx — Informational
2xx — Success (200 OK, 201 Created, 204 No Content)
3xx — Redirect (301 Moved Permanently, 302 Found, 304 Not Modified)
4xx — Client Error (400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 429 Too Many)
5xx — Server Error (500 Internal, 502 Bad Gateway, 503 Unavailable)
```

### HTTP/1.1 vs HTTP/2 vs HTTP/3
| Feature | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---------|----------|--------|--------|
| Protocol | TCP | TCP | QUIC (UDP) |
| Multiplexing | No (one req per connection) | Yes | Yes |
| Header compression | No | HPACK | QPACK |
| Server push | No | Yes | Yes |
| Head-of-line blocking | Yes | Partially solved | Solved |

### HTTPS
HTTP + **TLS/SSL** encryption. Uses **certificates** (CA-signed) + asymmetric key exchange → symmetric encryption for data.

---

## 5. DNS (Domain Name System)

```mermaid
flowchart LR
    B["Browser"] --> C["Local Cache"]
    C -->|Miss| R["Recursive Resolver<br/>(ISP)"]
    R --> ROOT["Root Server<br/>(.)"]
    ROOT --> TLD["TLD Server<br/>(.com)"]
    TLD --> AUTH["Authoritative<br/>(google.com)"]
    AUTH -->|"IP: 142.250.x.x"| R
    R --> B
    
    style B fill:#3b82f6,color:#fff
    style AUTH fill:#22c55e,color:#000
```

### DNS Record Types
| Type | Purpose | Example |
|------|---------|---------|
| A | Domain → IPv4 | google.com → 142.250.72.14 |
| AAAA | Domain → IPv6 | |
| CNAME | Alias → another domain | www → google.com |
| MX | Mail server | |
| NS | Nameserver | |
| TXT | Arbitrary text (SPF, DKIM) | |

---

## 6. What Happens When You Type google.com?

1. **Browser cache** check → OS DNS cache → Router cache
2. **DNS resolution** → IP address
3. **TCP 3-way handshake** with server
4. **TLS handshake** (HTTPS)
5. **HTTP GET /** request
6. **Server** processes, returns HTML
7. **Browser** renders: Parse HTML → Build DOM → CSSOM → Render Tree → Layout → Paint
8. **JS execution**, async resource loading

---

## 7. Key Concepts

### IP Addressing
- **IPv4**: 32 bits (4 octets). `192.168.1.1`. ~4.3 billion addresses.
- **IPv6**: 128 bits. `2001:0db8:85a3::8a2e:0370:7334`.
- **Subnetting**: Divide network. `192.168.1.0/24` = 256 addresses.

### MAC Address
- 48-bit hardware address. Unique. Used in Layer 2 (data link).
- ARP: Maps IP → MAC.

### Ports
- 0-1023: Well-known (HTTP=80, HTTPS=443, SSH=22, FTP=21, SMTP=25, DNS=53)
- 1024-49151: Registered
- 49152-65535: Dynamic/ephemeral

### Sockets
`IP:Port` pair. A socket connection = `(src_ip, src_port, dst_ip, dst_port)`.

### Cookies vs Sessions vs Tokens
| | Cookies | Sessions | JWT |
|---|---|---|---|
| Stored | Client (browser) | Server (memory/DB) | Client |
| Size | 4KB limit | Unlimited (server) | ~1KB |
| Stateful? | Yes | Yes | No (stateless) |
| Secure | httpOnly, secure flags | Session ID in cookie | Signed, optionally encrypted |

---

## 8. WebSockets

Full-duplex communication over single TCP connection. Unlike HTTP (request-response), data flows both ways.

```
Client → HTTP Upgrade request → Server
Server → 101 Switching Protocols → Client
← Full-duplex communication →
```

Use cases: Chat, live feeds, gaming, collaborative editing.

---

## Quick Answer Bank

| Question | Answer |
|----------|--------|
| Hub vs Switch vs Router? | Hub: broadcast all ports (L1). Switch: forward to specific MAC (L2). Router: route between networks (L3). |
| Firewall? | Monitors/filters network traffic based on rules. Packet filtering, stateful inspection, proxy. |
| Load Balancer? | Distributes traffic across servers. Round-robin, least connections, IP hash. L4 (TCP) or L7 (HTTP). |
| CDN? | Content Delivery Network. Caches content at edge servers close to users. Reduces latency. |
| Proxy vs Reverse Proxy? | Proxy: client-side, hides client from server. Reverse proxy: server-side, hides server from client (Nginx). |
| REST vs GraphQL? | REST: Multiple endpoints, over/under-fetching. GraphQL: Single endpoint, client specifies exactly what data it needs. |

---

#cn #computer-networks #placement-arsenal
