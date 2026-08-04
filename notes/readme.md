# System Design Notes – Fundamentals (Detailed)

## 1. INTRODUCTION

### Definition – What is System Design?

System Design is the process of defining the architecture, components, modules, interfaces, and data flow of a system to satisfy given requirements. It answers the question: "How do we build a system that works at scale and doesn't break?"

### Goals of System Design

- **Scalability** – handle growth in users/data
- **Reliability** – correct results even during failures
- **Availability** – system stays up and running
- **Maintainability** – easy to update, debug, extend
- **Efficiency** – low latency, high throughput

### How to Approach System Design (Step-by-Step)

1. **Clarify Requirements**
   - Functional: What should the system do? (e.g., users can post tweets)
   - Non-functional: Scale, latency, availability, consistency needs

2. **Back-of-Envelope Estimation**
   - Users, QPS (queries/sec), storage needed, bandwidth
   - Example: 1M requests/day ≈ 12 QPS

3. **High-Level Design**
   - Draw main components: clients → load balancer → servers → DB
   - Define APIs

4. **Deep Dive**
   - Database schema, caching, sharding strategy
   - Discuss trade-offs of each choice

5. **Identify Bottlenecks & Failure Points**
   - Single points of failure (SPOF), monitoring, disaster recovery

---

## 2. PERFORMANCE vs SCALABILITY

### Definitions

- **Performance**: How fast the system responds to a request under current load. Measured by response time.
- **Scalability**: The system's ability to maintain performance as load increases (more users, more data).

### Key Differences

| Aspect | Performance | Scalability |
| --- | --- | --- |
| Question it answers | "How fast is it?" | "Can it grow?" |
| Problem sign | Slow response for 1 user | Slows down as users grow |
| Fixed by | Code optimization, caching, indexing | Adding resources, re-architecting |
| Measured by | Latency, response time | Throughput vs resources curve |

### Types of Scaling

- **Vertical (Scale-Up)**: Add more CPU/RAM to one machine → simple, but has a hardware limit + SPOF
- **Horizontal (Scale-Out)**: Add more machines → unlimited growth, needs load balancer, more complex

> ⚠️ A system can be performant but not scalable (fast for 100 users, crashes at 10,000).

---

## 3. LATENCY vs THROUGHPUT

### Definitions

- **Latency**: The time taken for one single request to complete (client → server → back). Measured in milliseconds.
- **Throughput**: The number of requests a system can handle per unit of time. Measured in requests/sec (QPS).

### Analogy 🚗

- Highway with fast cars = low latency
- Highway with many lanes = high throughput

### Key Points

| | Latency | Throughput |
| --- | --- | --- |
| Measures | Speed of ONE request | Volume of MANY requests |
| Unit | ms | req/sec |
| Improved by | Caching, CDN, fast DB, less network hops | Parallelism, more servers, queues |

- Ideal system: Low latency + High throughput
- Trade-off exists: batching increases throughput but adds latency per request
- Tail latency matters: p99 latency (slowest 1%) often hurts user experience more than average

---

## 4. AVAILABILITY vs CONSISTENCY

### Definitions

- **Availability**: Every request receives a response (success or failure) — the system never refuses to answer. No guarantee the data is the latest.
- **Consistency**: Every read returns the most recent write — all nodes see the same data at the same time.

### The Conflict

In a distributed system, when nodes can't talk to each other (network partition), you must choose:

- Keep answering with possibly stale data → choose **Availability**
- Refuse requests until nodes sync → choose **Consistency**

### Examples

| Choose Availability (AP) | Choose Consistency (CP) |
| --- | --- |
| Social media likes/feeds | Bank account balance |
| Product catalog | Ticket booking (seat selection) |
| DNS | Inventory during checkout |

---

## 5. CAP THEOREM

### Definition

CAP Theorem states that a distributed system can guarantee only 2 out of 3 properties simultaneously:

- **C – Consistency**: All nodes see the same data at the same time
- **A – Availability**: Every request gets a non-error response
- **P – Partition Tolerance**: System continues to work despite network failures between nodes

### Why only 2 of 3?

- Network partitions will happen in distributed systems → **P is mandatory**
- So the real choice during a partition is: **CP or AP**

### The Three Combinations

| Type | Guarantees | Behavior During Partition | Examples |
| --- | --- | --- | --- |
| CP | Consistency + Partition tolerance | Rejects/blocks requests to stay consistent | MongoDB, HBase, Redis, Zookeeper |
| AP | Availability + Partition tolerance | Responds with possibly stale data | Cassandra, DynamoDB, CouchDB |
| CA | Consistency + Availability | Works only with NO partitions → only possible in single-node systems | Traditional single-server RDBMS |

### Real-World Note

- **PACELC theorem** (extension): Partition → A vs C; Else (normal) → Latency vs Consistency

---

## 6. CONSISTENCY PATTERNS

### Definition

Consistency patterns define how and when data updates become visible to readers across a distributed system.

### The Three Patterns

#### a) Strong Consistency

- **Definition**: Any read is guaranteed to return the most recent write. All replicas are synced before responding.
- **How**: Synchronous replication — write succeeds only after ALL replicas confirm
- **Cost**: Higher latency, lower availability
- **Use cases**: Banking, payments, ticket booking, passwords

#### b) Weak Consistency

- **Definition**: Reads may or may not return the latest data; no guarantees at all.
- **How**: Fire-and-forget writes, async everything
- **Cost**: Fastest, but data may be stale/lost
- **Use cases**: Video streaming, live gaming, VoIP (real-time data where losing a bit is OK)

#### c) Eventual Consistency

- **Definition**: If no new writes occur, all replicas will eventually converge to the same value.
- **How**: Asynchronous replication; updates propagate in background
- **Cost**: Temporary inconsistency, conflict resolution needed
- **Use cases**: DNS, social media feeds, likes/comments, Cassandra

### Comparison

| Pattern | Guarantee | Latency | Availability |
| --- | --- | --- | --- |
| Strong | Always latest | High | Lower |
| Eventual | Latest eventually | Low | High |
| Weak | None | Lowest | Highest |

---

## 7. AVAILABILITY PATTERNS

### Definition

Availability patterns are techniques to keep a system operational even when components fail — achieved mainly through redundancy (duplicate components).

### A) Fail-Over

**Definition**: Automatically switching to a standby/backup component when the active one fails.

#### Active-Active

- Both servers run and handle traffic simultaneously
- If one fails → the other handles 100% of load
- Needs a load balancer to split traffic
- ✅ No downtime, ✅ better resource use

#### Active-Passive

- Primary (active) handles all traffic; secondary (passive) is on standby
- Heartbeat signal monitors the primary
- If primary fails → passive is promoted (takes some seconds)
- ✅ Simpler, ❌ failover delay, ❌ idle resource

### B) Replication

**Definition**: Keeping copies of the same data on multiple machines so data survives failures.

#### Master-Slave

- All writes go to master; master replicates to slaves
- Reads can go to slaves → read scaling
- If master dies → a slave is promoted (manual or automatic)
- ❌ Write bottleneck at master

#### Master-Master

- Multiple nodes accept both reads and writes
- ✅ No write bottleneck, ✅ high availability
- ❌ Conflict resolution needed (two masters may write same record)
- ❌ Consistency risks

### C) Availability in Numbers

**Definition**: Availability % = (Uptime / Total time) × 100

| Availability | Name | Downtime/Year | Downtime/Day |
| --- | --- | --- | --- |
| 99% | two 9s | 3.65 days | ~14 min |
| 99.9% | three 9s | ~8.7 hours | ~86 sec |
| 99.99% | four 9s | ~52 minutes | ~8.6 sec |
| 99.999% | five 9s | ~5 minutes | <1 sec |

### D) Availability in Sequence vs Parallel

**Sequence** (components in series) — ALL must work:

Total Availability = A₁ × A₂ × ... × Aₙ

Example: Web (99.9%) + DB (99.9%) → 0.999 × 0.999 = 99.8% (worse!)

**Parallel** (redundant components) — ANY one works:

Total Availability = 1 − (1−A₁)(1−A₂)...(1−Aₙ)

Example: Two servers at 99% each → 1 − (0.01)(0.01) = 99.99% (better!)

> 💡 Key insight: Add redundancy (parallel) to increase availability; every serial dependency decreases it.

---

## 8. BACKGROUND JOBS

### Definition

Background jobs are tasks executed asynchronously (outside the main request-response cycle) so the user doesn't wait for slow/heavy operations.

### Why Use Them?

- Slow tasks (video encoding, email sending) would block the user
- Improves response time of the main API
- Enables retry, scheduling, and decoupling via queues

### A) Event-Driven

**Definition**: Jobs triggered by an event/action in the system.

**Flow**: Event occurs → message pushed to queue → worker picks it up → executes

**Examples**:

- User signs up → send welcome email
- Image uploaded → generate thumbnails
- Order placed → update inventory, notify warehouse

### B) Schedule-Driven

**Definition**: Jobs that run at fixed times/intervals (cron-based).

**Examples**:

- Nightly DB backup
- Daily report generation at 6 AM
- Cleanup of expired sessions every hour

**Tools**: cron, Quartz, AWS EventBridge, Kubernetes CronJobs

### C) Returning Results

**Definition**: Since the job runs async, we need a mechanism to deliver the result back to the client.

| Method | How It Works | Pros | Cons |
| --- | --- | --- | --- |
| Polling | Client periodically asks "is it done?" using a job ID | Simple | Wasted requests, delay |
| Callback / Webhook | Job POSTs the result to a URL the client provided | Instant, efficient | Client must expose an endpoint |
| Message Queue | Result pushed to a result queue; consumer reads it | Decoupled, reliable | More infra complexity |
| Status in DB/Cache | Job writes status/result to DB; client queries it | Persistent, simple | Extra DB reads |

### Best Practices

- ✅ **Idempotency**: Job can run multiple times safely (useful for retries)
- ✅ **Retries with backoff**: Retry failed jobs with increasing delays
- ✅ **Dead-Letter Queue (DLQ)**: Store permanently failed jobs for inspection
- ✅ **Monitoring**: Track queue length, job duration, failure rates

---

## 1. CONTENT DELIVERY NETWORK (CDN)

### Definition

A CDN is a geographically distributed network of servers that caches and delivers static content (images, videos, CSS, JS, HTML) from servers closest to the user, reducing latency and load on the origin server.

### Why Use a CDN?

- ✅ **Low latency** – content served from nearest edge server
- ✅ **Reduces origin server load** – fewer requests hit your servers
- ✅ **High availability** – if one edge fails, another serves content
- ✅ **Handles traffic spikes** – absorbs sudden surges
- ✅ **DDoS protection** – absorbs attacks at the edge

### How It Works

1. User requests `image.jpg`
2. DNS routes request to the nearest CDN edge server
3. **Cache HIT** → edge server returns content immediately
4. **Cache MISS** → edge fetches from origin server, caches it, then serves it
5. Content stays cached until TTL (Time-To-Live) expires

### A) Push CDNs

**Definition**: You (the developer) manually upload content to the CDN. The CDN doesn't fetch anything itself.

- **How**: Upload files → CDN distributes them to edge servers
- **You control**: What content is on the CDN and when it updates
- ✅ No wasted cache space (only what you push)
- ✅ Good for large files that change rarely
- ❌ You're responsible for keeping content updated
- **Best for**: Large static files, software downloads, infrequently changing content
- **Example flow**: Upload video → push to CDN → users download from edge

### B) Pull CDNs

**Definition**: The CDN automatically fetches (pulls) content from your origin server when a user first requests it, then caches it.

- **How**: First request → edge fetches from origin → caches → subsequent requests served from cache
- ✅ No manual uploads needed
- ✅ Content stays fresh automatically (TTL-based refresh)
- ❌ First request per region is slow (cache miss)
- ❌ Risk of stale content if TTL is long
- **Best for**: Frequently updated sites, blogs, e-commerce product images
- **Example flow**: User in Japan requests image → Tokyo edge pulls from US origin → caches for future Japanese users

### Push vs Pull – Comparison

| Aspect | Push CDN | Pull CDN |
| --- | --- | --- |
| Who uploads content | You (manually) | CDN (automatically) |
| First request speed | Fast (already cached) | Slow (fetches from origin) |
| Content freshness | You manage it | TTL-based, automatic |
| Cache space usage | Only what you push | Everything requested |
| Best for | Large, rarely-changing files | Frequently updated content |

**Popular CDNs**: Cloudflare, AWS CloudFront, Akamai, Fastly, Google Cloud CDN

---

## 2. LOAD BALANCERS

### Definition

A Load Balancer is a component that distributes incoming network traffic across multiple servers to ensure no single server is overwhelmed, improving availability, reliability, and responsiveness.

### Why Use a Load Balancer?

- ✅ **Distributes load** – no single server gets overloaded
- ✅ **High availability** – routes traffic away from failed servers (health checks)
- ✅ **Horizontal scaling** – just add more servers behind the LB
- ✅ **Zero-downtime deployments** – drain one server, update it, bring it back
- ✅ **SSL termination** – handles encryption/decryption so servers don't have to

### Key Features

- **Health checks**: Periodically pings servers; stops sending traffic to unhealthy ones
- **Session persistence (sticky sessions)**: Routes a user's requests to the same server (if needed)
- **SSL termination**: Decrypts HTTPS at LB; internal traffic can be plain HTTP

### A) Horizontal Scaling

**Definition**: Adding more servers (machines) to handle increased load, instead of upgrading a single machine. Load balancers make this possible.

**How it works with LB**:

```
Users → Load Balancer → [Server 1, Server 2, Server 3, ... Server N]
```

- **Requirement**: Servers should be **stateless** (no local session data) — store sessions in Redis/DB so any server can handle any request
- ✅ Nearly unlimited scaling
- ✅ No single point of failure (with redundant LBs)
- ❌ More complex architecture, data consistency challenges

| Vertical Scaling | Horizontal Scaling |
| --- | --- |
| Bigger machine | More machines |
| Hardware limit | Nearly unlimited |
| Single point of failure | Fault tolerant |
| No LB needed | Requires LB |
| Simple | Complex |

### B) Load Balancing Algorithms

#### 1. Round Robin

**Definition**: Requests are distributed to servers sequentially in rotation (1→2→3→1→2→3...)

- ✅ Simple, even distribution
- ❌ Ignores server load/capacity
- **Best for**: Servers with equal capacity, stateless apps

#### 2. Weighted Round Robin

**Definition**: Like round robin, but servers with higher capacity get more requests (based on assigned weights)

- **Example**: Server A (weight 3), Server B (weight 1) → A gets 75% of traffic
- **Best for**: Servers with different hardware specs

#### 3. Least Connections

**Definition**: Sends the request to the server with the fewest active connections

- ✅ Adapts to real-time load
- **Best for**: Long-lived connections (WebSockets, DB connections), uneven request durations

#### 4. Least Response Time

**Definition**: Routes to the server with the fastest response time (and fewest connections)

- ✅ Optimizes user experience
- **Best for**: Latency-sensitive applications

#### 5. IP Hash

**Definition**: A hash of the client's IP determines which server handles the request — same client always goes to same server

- ✅ Natural session persistence (sticky sessions)
- ❌ Uneven distribution if IPs cluster
- **Best for**: Apps needing session affinity without external session store

#### 6. Random

**Definition**: Picks a server at random

- Simple; works surprisingly well at scale

| Algorithm | Decides Based On | Best Use Case |
| --- | --- | --- |
| Round Robin | Rotation order | Equal servers, stateless |
| Weighted RR | Assigned weights | Mixed-capacity servers |
| Least Connections | Active connections | Long/uneven requests |
| Least Response Time | Speed + connections | Latency-sensitive apps |
| IP Hash | Client IP | Session stickiness |

### C) Layer 4 Load Balancing (Transport Layer)

**Definition**: Routes traffic based on network-level info — IP address and TCP/UDP port — without inspecting the actual content of the request.

- **Data used**: Source IP, destination IP, port, protocol (TCP/UDP)
- ✅ Fast — minimal processing, just forwards packets
- ✅ Protocol-agnostic (works with any TCP/UDP traffic)
- ❌ No content awareness — can't route based on URL, headers, cookies
- ❌ Can't do smart routing (e.g., `/images` → image servers)
- **Examples**: AWS NLB (Network Load Balancer), HAProxy (L4 mode)

### D) Layer 7 Load Balancing (Application Layer)

**Definition**: Routes traffic based on application-level content — URL path, HTTP headers, cookies, hostname.

- **Data used**: URL (`/api`, `/images`), headers, cookies, query params
- ✅ Smart routing: `/api/users` → user service, `/api/orders` → order service (microservices!)
- ✅ Can do SSL termination, caching, compression, auth at LB level
- ✅ Cookie-based sticky sessions
- ❌ Slower — must inspect full request content
- ❌ More CPU-intensive
- **Examples**: AWS ALB (Application Load Balancer), Nginx, HAProxy (L7 mode)

### Layer 4 vs Layer 7 – Comparison

| Aspect | Layer 4 | Layer 7 |
| --- | --- | --- |
| OSI Layer | Transport (TCP/UDP) | Application (HTTP) |
| Routing based on | IP + Port | URL, headers, cookies |
| Speed | Faster | Slower (inspects content) |
| Smart routing | ❌ No | ✅ Yes |
| SSL termination | ❌ No | ✅ Yes |
| Use case | Raw speed, simple | Microservices, API routing |

### E) Load Balancer vs Reverse Proxy

#### Reverse Proxy – Definition

A reverse proxy is a server that sits in front of backend servers and forwards client requests to them, hiding the backend from clients. (Clients think they're talking to the proxy.)

> Forward proxy = hides the client (VPN) | Reverse proxy = hides the server

#### Key Insight

Every load balancer is a reverse proxy, but not every reverse proxy is a load balancer.

- A reverse proxy with one backend server = just a proxy
- A reverse proxy distributing across multiple servers = load balancer

| Aspect | Load Balancer | Reverse Proxy |
| --- | --- | --- |
| Primary purpose | Distribute traffic across servers | Intermediary between clients & servers |
| Multiple backends | Required (2+) | Optional (can be 1) |
| Other functions | Health checks, failover | Caching, SSL, compression, security |
| Examples | AWS ELB, HAProxy | Nginx, Cloudflare |

#### Reverse Proxy Extra Benefits

- **Security**: Hides internal server IPs/structure
- **Caching**: Can cache responses
- **SSL termination**: Handles HTTPS
- **Compression**: Gzips responses
- **Single entry point**: One public IP for many services

### Typical Architecture

```
        Users
          │
        [CDN]  ← static content (images, videos)
          │
   [Load Balancer]  ← L7 routing, SSL termination
       /    |    \
  [App1] [App2] [App3]  ← stateless servers
       \    |    /
      [Database / Cache]
```

---

# System Design Notes – CACHING

### Definition

Caching is the technique of storing copies of frequently accessed data in a fast storage layer (usually RAM) so future requests are served faster without hitting the slower source (database, disk, network).

### Why Cache?

- ✅ **Reduces latency** – RAM access (100ns) vs DB disk read (ms) → 1000x faster
- ✅ **Reduces DB load** – fewer queries hit the database
- ✅ **Improves throughput** – system handles more requests
- ✅ **Cost saving** – fewer DB reads = smaller DB needed

### Key Concepts

- **Cache Hit**: Data found in cache → served immediately ✅
- **Cache Miss**: Data NOT in cache → fetch from DB → store in cache → serve ❌ (slow first time)
- **Hit Ratio** = Hits / (Hits + Misses) → higher is better (aim >90%)
- **TTL (Time-To-Live)**: How long data stays in cache before expiring
- **Eviction**: Removing data when cache is full

### Eviction Policies (when cache is full)

| Policy | Removes |
| --- | --- |
| LRU (Least Recently Used) | Oldest accessed item — most common |
| LFU (Least Frequently Used) | Least accessed item |
| FIFO | First inserted item |
| Random | Random item |

---

## CACHING STRATEGIES (How Cache & DB Interact)

### 1. Cache Aside (Lazy Loading) ⭐ Most Common

**Definition**: The application is responsible for managing the cache. Data is loaded into cache only when requested (on a miss).

**Read Flow**:
1. App checks cache
2. HIT → return data
3. MISS → read from DB → write to cache → return data

**Write Flow**: Write directly to DB, then invalidate (delete) the cache entry

- ✅ Only requested data is cached (no wasted space)
- ✅ Cache failure doesn't break the system (falls back to DB)
- ❌ First request is slow (cache miss penalty)
- ❌ Risk of stale data if DB is updated directly by others
- **Used by**: Memcached, Redis (typical usage)

### 2. Write-Through

**Definition**: Every write goes to the cache AND the database simultaneously (synchronously) before confirming success.

**Flow**: Write → Cache → DB → confirm to client

- ✅ Cache is always consistent with DB (no stale reads)
- ✅ Reads are always fast (data always in cache)
- ❌ Slower writes (two writes per operation — write latency ↑)
- ❌ Cache may hold data that's never read (wasted space)
- **Best for**: Read-heavy apps needing strong consistency (e.g., banking balances)

### 3. Write-Behind (Write-Back)

**Definition**: Writes go only to the cache first (fast!), and the cache asynchronously writes to the DB later (in batches/intervals).

**Flow**:
```
Write → Cache → confirm immediately ✅
                  ↓ (async, later)
                  DB
```

- ✅ Very fast writes — client doesn't wait for DB
- ✅ Batched DB writes reduce DB load (combine multiple updates)
- ❌ Data loss risk — if cache crashes before syncing to DB, data is gone
- ❌ More complex to implement
- **Best for**: Write-heavy apps tolerating slight data loss (analytics, counters, likes)

### 4. Refresh Ahead

**Definition**: The cache proactively refreshes popular data BEFORE it expires (before TTL ends), so users never hit a cache miss.

**Flow**: If TTL = 60 min → at ~55 min, cache auto-fetches fresh data from DB for hot keys

- ✅ Users never experience a miss on hot data → consistently low latency
- ❌ May refresh data that's no longer needed (wasted work)
- ❌ Need to predict which keys are "hot"
- **Best for**: Predictable hot data (homepage, trending items, config values)

### Strategies Comparison

| Strategy | Read Speed | Write Speed | Consistency | Data Loss Risk |
| --- | --- | --- | --- | --- |
| Cache Aside | Fast (after 1st miss) | Fast | Eventual | Low |
| Write-Through | Fast | Slow | Strong | None |
| Write-Behind | Fast | Fastest | Eventual | High |
| Refresh Ahead | Fastest (no misses) | Normal | Eventual | Low |

---

## TYPES OF CACHING (Where to Cache)

Caching can happen at every layer of the system:

```
[Client] → [CDN] → [Web Server] → [Application] → [Database]
   🟡        🟡         🟡             🟡            🟡
```

### 1. Client Caching (Browser/Mobile)

**Definition**: Data cached on the user's device — browser cache, localStorage, app storage.

- **What's cached**: Images, CSS, JS, API responses
- **Controlled by**: HTTP headers — `Cache-Control`, `ETag`, `Expires`
- ✅ Fastest possible — zero network calls
- ✅ Reduces server load massively
- ❌ You can't easily invalidate it (user holds the data)
- **Example**: Browser caches a website's logo; doesn't re-download on every visit

### 2. CDN Caching

**Definition**: Static content cached on geographically distributed edge servers close to users.

- **What's cached**: Images, videos, static files, even full HTML pages
- ✅ Low latency worldwide
- ✅ Shields origin server from traffic
- ❌ Only good for static/public content
- **Example**: Cloudflare, CloudFront serving images from nearest edge location

### 3. Web Server Caching

**Definition**: The web server (Nginx, Apache) caches responses so it doesn't forward every request to the app server.

- **What's cached**: Full HTTP responses, rendered pages, reverse-proxy cache
- ✅ Reduces load on application servers
- ✅ Very fast (served before app logic runs)
- **Example**: Nginx caching API responses for 5 minutes; Varnish cache

### 4. Application Caching

**Definition**: Data cached inside the application layer — either in the app's own memory (in-process) or an external cache like Redis/Memcached.

- **What's cached**: DB query results, computed values, session data, expensive calculations

**Two forms**:

- **Local (in-memory)**: Stored in app process RAM → super fast, but not shared between servers & lost on restart
- **Distributed (Redis/Memcached)**: Shared external cache → all servers see same data, survives app restarts

- ✅ Most flexible — cache anything
- ✅ Redis: supports TTL, pub/sub, data structures
- **Example**: Cache user profile in Redis with key `user:123`, TTL 1 hour

### 5. Database Caching

**Definition**: The database itself caches query results, data pages, and indexes in its own memory buffers.

- **What's cached**: Frequently read data pages, query results, execution plans

**Examples**:

- MySQL InnoDB Buffer Pool (caches data/index pages in RAM)
- PostgreSQL shared_buffers
- Database query cache

- ✅ Automatic — no app changes needed
- ✅ Big performance boost for repeated queries
- ❌ Limited to DB's own memory; not controllable like Redis
- **Tip**: Allocate enough RAM to DB so hot data fits in memory

### Types Comparison

| Type | Location | Speed | Scope | Control |
| --- | --- | --- | --- | --- |
| Client | User's device | ⚡ Fastest | Per user | Low |
| CDN | Edge servers | Very fast | Per region | Medium |
| Web Server | Nginx/Apache | Very fast | Per server | Medium |
| Application | Redis/App RAM | Fast | Global (shared) | High |
| Database | DB memory | Fast | DB-level | Low (automatic) |

### Common Caching Tools

| Tool | Notes |
| --- | --- |
| Redis | Most popular; in-memory, TTL, data structures, persistence option |
| Memcached | Simple, fast, pure key-value (no persistence) |
| Varnish | HTTP/web server caching |
| CDN | Cloudflare, CloudFront, Akamai |

### Key Challenges in Caching

- **Cache invalidation** – "There are only two hard things in CS: cache invalidation and naming things" 😄
- **Stale data** – TTL too long = old data served
- **Thundering herd** – many requests miss cache simultaneously → all hit DB (fix: request coalescing, locks)
- **Cache stampede on expiry** – hot key expires → spike to DB (fix: refresh ahead, jittered TTLs)
