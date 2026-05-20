# System Design Interview Prep

A structured, FAANG-ready collection of system design interview preparation materials. Organized as a progressive learning path — from foundational networking concepts through architecture patterns to real-world system design case studies asked at Google, Meta, Amazon, Netflix, and Uber.

---

## Learning Roadmap

Follow the numbered path. Each section builds on the previous one.

```
                        YOUR SYSTEM DESIGN JOURNEY
 ┌──────────────────────────────────────────────────────────────────┐
 │                                                                  │
 │  START HERE                                                      │
 │  ▼                                                               │
 │  ┌──────────────┐    ┌──────────────┐    ┌──────────────────┐   │
 │  │ 01 Foundations├───►│ 02 Networking├───►│ 03 Web & APIs    │   │
 │  │ Client-Server │    │ DNS, TCP/UDP │    │ REST, CORS,      │   │
 │  │ Serialization │    │ HTTP, IP     │    │ WebSockets       │   │
 │  └──────────────┘    └──────────────┘    └────────┬─────────┘   │
 │                                                    │             │
 │  ┌──────────────────────────────────────┐         │             │
 │  │ 04 Architecture Patterns             │◄────────┘             │
 │  │ Microservices · Multi-Tier · Event-Driven                    │
 │  └────────────────────┬─────────────────┘                       │
 │                       │                                          │
 │  ┌────────────────────▼─────────────────┐                       │
 │  │ 05 Networking Infrastructure         │                       │
 │  │ Load Balancer · CDN · API Gateway · Proxy                    │
 │  └────────────────────┬─────────────────┘                       │
 │                       │                                          │
 │       ┌───────────────┼───────────────┐                         │
 │       ▼               ▼               ▼                         │
 │  ┌─────────┐    ┌──────────┐    ┌──────────┐                   │
 │  │06 Scale │    │07 Storage│    │08 Perf   │                   │
 │  │Horiz/   │    │SQL/NoSQL │    │Caching   │                   │
 │  │Vert/Auto│    │Files/Obj │    │Queues    │                   │
 │  └────┬────┘    └────┬─────┘    └────┬─────┘                   │
 │       │              │               │                          │
 │       └───────────────┼───────────────┘                         │
 │                       ▼                                          │
 │       ┌───────────────────────────────┐                         │
 │       │ 09 Reliability  ·  10 Security│                         │
 │       │ HA · Failover · Auth · Crypto │                         │
 │       └───────────────┬───────────────┘                         │
 │                       ▼                                          │
 │       ┌───────────────────────────────┐                         │
 │       │ 11 System Design Blueprint    │                         │
 │       │ The Framework for ANY Question│                         │
 │       └───────────────┬───────────────┘                         │
 │                       ▼                                          │
 │  ┌────────────────────────────────────────────────────────┐     │
 │  │ 12 Applied System Designs — Real Interview Questions   │     │
 │  │                                                        │     │
 │  │  URL Shortener · Ticketing · News Feed · Chat          │     │
 │  │  Notifications · Auctions · Cloud Storage              │     │
 │  │  Video Sharing · Search Engine · E-Commerce            │     │
 │  │  Ride-Sharing · Collaborative Docs                     │     │
 │  └────────────────────────────────────────────────────────┘     │
 │                                                                  │
 │  FINISH — You're ready for the interview.                       │
 └──────────────────────────────────────────────────────────────────┘
```

---

## How to Use This Repo

```
For each section:
  1. READ the slides first          → builds the mental model
  2. STUDY the interview Q&A PDFs   → tests and deepens understanding
  3. PRACTICE explaining out loud   → what the interview actually tests
  4. DRAW the diagrams from memory  → proves you truly understand
```

> **FAANG Interview Tip:** System design interviews are conversations, not exams. Interviewers want to see how you think through trade-offs, not just that you memorized the "right" architecture. Practice explaining your reasoning out loud.

---

## Table of Contents

### 01 — Foundations
> *Start here. These concepts appear in every single system design discussion.*

| Resource | What You'll Learn |
|----------|------------------|
| [Slides: Section 1 — Introduction](01-foundations/slides-section-1.pdf) | Overview of system design thinking |
| [Client-Server Model — Q&A](01-foundations/client-server-model-interview-questions-and-answers.pdf) | Request/response patterns, stateless vs stateful |
| [Serialization — Q&A](01-foundations/serialization-detailed-interview-answers.pdf) | JSON, Protobuf, Avro, and when to use each |

<details>
<summary><b>Check Yourself</b></summary>

- What's the difference between stateless and stateful protocols? Why does it matter for scaling?
- When would you choose Protobuf over JSON?
- What is idempotency and why is it critical in distributed systems?
</details>

**Read more:**
- [Designing Data-Intensive Applications (Martin Kleppmann)](https://dataintensive.net/) — the gold standard textbook
- [System Design Primer (GitHub)](https://github.com/donnemartin/system-design-primer) — free, comprehensive reference
- [ByteByteGo (YouTube)](https://www.youtube.com/@ByteByteGo) — excellent visual explanations

---

### 02 — Networking
> *You'll be asked "what happens when you type a URL in your browser" at least once. Know it cold.*

```
User types URL
    │
    ▼
┌─────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│  DNS    │────►│  TCP     │────►│  TLS     │────►│  HTTP    │
│ Resolve │     │ Handshake│     │ Handshake│     │ Request  │
│ (53)    │     │ (SYN/ACK)│     │ (if HTTPS)│    │ (GET/POST)│
└─────────┘     └──────────┘     └──────────┘     └──────────┘
```

| Resource | What You'll Learn |
|----------|------------------|
| [DNS — Q&A](02-networking/dns-interview-questions-and-answers.pdf) | Resolution flow, caching, TTL, DNS load balancing |
| [HTTP — Q&A](02-networking/http-interview-questions.pdf) | Methods, status codes, headers, HTTP/2, HTTP/3 |
| [IP Addresses — Q&A](02-networking/interview-questions-ip-addresses.pdf) | IPv4/IPv6, subnetting, NAT, CIDR |
| [TCP and UDP — Q&A](02-networking/interview-questions-tcp-and-udp.pdf) | Reliability vs speed, when to use each |

<details>
<summary><b>Check Yourself</b></summary>

- Explain the full lifecycle of an HTTPS request from browser to server.
- When would you choose UDP over TCP? Give three real-world examples.
- What's the difference between HTTP/1.1, HTTP/2, and HTTP/3?
</details>

**Read more:**
- [High Performance Browser Networking (Ilya Grigorik)](https://hpbn.co/) — free online book
- [How DNS Works (comic)](https://howdns.works/) — visual DNS explanation
- [HTTP/3 Explained (Daniel Stenberg)](https://http3-explained.haxx.se/)

---

### 03 — Web Concepts and APIs
> *REST is the baseline. Know what comes after it.*

```
API Styles Comparison:

REST          GraphQL         gRPC           WebSocket
────          ───────         ────           ─────────
HTTP/JSON     HTTP/JSON       HTTP/2+Proto   TCP/Frames
Multiple      Single          Single         Persistent
endpoints     endpoint        endpoint       connection
Cacheable     Complex         Very fast      Real-time
              caching         (binary)       bidirectional

Use when:     Use when:       Use when:      Use when:
CRUD, public  Flexible        Internal       Chat, live
APIs, simple  queries,        microservice   feeds, gaming,
resources     mobile apps     comms          collaboration
```

| Resource | What You'll Learn |
|----------|------------------|
| [Slides: Section 5 — Web Concepts](03-web-concepts-and-apis/slides-section-5-web-concepts.pdf) | Web architecture overview |
| [CORS and Web Security — Q&A](03-web-concepts-and-apis/cors-and-web-security-interview-questions-and-answers.pdf) | Same-origin policy, CORS headers, CSRF, XSS |
| [Web Sessions — Q&A](03-web-concepts-and-apis/web-sessions-important-interview-questions.pdf) | Cookies, tokens, session management |
| [REST & RESTful Design — Q&A](03-web-concepts-and-apis/interview-questions-and-answers-on-rest-and-restful-api-design-principles.pdf) | Resource design, HTTP methods, status codes, HATEOAS |
| [Beyond REST — Q&A](03-web-concepts-and-apis/interview-questions-beyond-rest.pdf) | GraphQL, gRPC, WebSockets |

<details>
<summary><b>Check Yourself</b></summary>

- Design a RESTful API for a Twitter-like service. What are your endpoints?
- When would you choose gRPC over REST for microservice communication?
- How does a JWT token work? Draw the authentication flow.
</details>

**Read more:**
- [RESTful API Design Best Practices (Microsoft)](https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-design)
- [GraphQL vs REST (Apollo)](https://www.apollographql.com/blog/graphql-vs-rest)
- [gRPC Documentation](https://grpc.io/docs/)

---

### 04 — Architecture Patterns
> *This is where you learn to think in systems, not just components.*

```
MONOLITH vs MICROSERVICES vs EVENT-DRIVEN

┌──────────────┐    ┌───┐ ┌───┐ ┌───┐    ┌───┐    ┌───┐
│              │    │ A │ │ B │ │ C │    │ A │    │ B │
│  Everything  │    └─┬─┘ └─┬─┘ └─┬─┘    └─┬─┘    └─┬─┘
│  in one box  │      │     │     │        │  Event  │
│              │    ──┬┴─────┴─────┴──    ──┴──Bus───┴──
└──────────────┘      │  API Gateway  │        ║
                      └───────────────┘    ════╩════
   Simple but         Independent but      Decoupled but
   hard to scale      complex to manage    eventually consistent
```

| Resource | What You'll Learn |
|----------|------------------|
| [Slides: Sections 2–4 — Mastering System Design](04-architecture-patterns/mastering-system-design-section-2.pdf) | Architecture fundamentals |
| [Multi-Tier Architecture — Q&A](04-architecture-patterns/multi-tier-architecture-interview-questions-and-answers.pdf) | Presentation, business, data tiers |
| [Microservices — Q&A](04-architecture-patterns/microservices-architecture-interview-questions-and-answers.pdf) | Service boundaries, communication, data ownership |
| [Architecture Patterns — Q&A](04-architecture-patterns/interview-questions-software-architecture-patterns-and-styles.pdf) | MVC, CQRS, hexagonal, layered |
| [Event-Driven Architecture — Q&A](04-architecture-patterns/interview-questions-event-driven-architecture.pdf) | Pub/sub, event sourcing, CQRS |

<details>
<summary><b>Check Yourself</b></summary>

- When would you choose a monolith over microservices? (Yes, sometimes monoliths win.)
- What is event sourcing and when is it worth the complexity?
- Explain CQRS. What problem does it solve?
</details>

> **FAANG Interview Tip:** Amazon famously asks "How would you decompose this monolith into microservices?" Be ready to identify bounded contexts, define service boundaries, and discuss data ownership per service.

**Read more:**
- [Microservices (Martin Fowler)](https://martinfowler.com/articles/microservices.html) — the original article
- [Event-Driven Architecture (AWS)](https://aws.amazon.com/event-driven-architecture/)
- [Patterns of Enterprise Application Architecture](https://martinfowler.com/books/eaa.html)

---

### 05 — Networking Infrastructure
> *The invisible layer that makes everything fast and reliable.*

```
                        Internet
                           │
                    ┌──────▼──────┐
                    │   CDN Edge  │  ← Static content served here
                    │   (Akamai/  │
                    │  CloudFront)│
                    └──────┬──────┘
                           │ (cache miss)
                    ┌──────▼──────┐
                    │ Load        │  ← Distributes across servers
                    │ Balancer    │     Round-robin / least-conn /
                    │ (L4/L7)    │     consistent hashing
                    └──────┬──────┘
                           │
              ┌────────────┼────────────┐
              ▼            ▼            ▼
         ┌────────┐  ┌────────┐  ┌────────┐
         │Server 1│  │Server 2│  │Server 3│
         └────────┘  └────────┘  └────────┘

    Reverse Proxy = sits in front of servers (Nginx, HAProxy)
    Forward Proxy = sits in front of clients (VPN, corporate proxy)
    API Gateway   = reverse proxy + auth + rate limit + routing
```

| Resource | What You'll Learn |
|----------|------------------|
| [API Gateway — Q&A](05-networking-infrastructure/api-gateway-interview-questions-and-detailed-answers.pdf) | Routing, rate limiting, auth, aggregation |
| [Forward vs Reverse Proxy — Q&A](05-networking-infrastructure/interview-questions-and-answers-forward-proxy-vs-reverse-proxy.pdf) | When and why to use each |
| [CDN — Q&A](05-networking-infrastructure/cdn-system-design-interview-questions-and-answers.pdf) | Edge caching, invalidation, push vs pull |
| [Load Balancing — Q&A](05-networking-infrastructure/interview-questions-and-answers-on-load-balancing.pdf) | Algorithms, L4 vs L7, health checks |

<details>
<summary><b>Check Yourself</b></summary>

- What's the difference between L4 and L7 load balancing? When do you need L7?
- How does consistent hashing help when adding/removing servers?
- Design a CDN invalidation strategy for a news website.
</details>

**Read more:**
- [Load Balancing (Nginx docs)](https://docs.nginx.com/nginx/admin-guide/load-balancer/http-load-balancer/)
- [What is a CDN? (Cloudflare)](https://www.cloudflare.com/learning/cdn/what-is-a-cdn/)
- [API Gateway Pattern (Microsoft)](https://learn.microsoft.com/en-us/azure/architecture/microservices/design/gateway)

---

### 06 — Scalability
> *"How would you scale this to 10x users?" — every FAANG interviewer, ever.*

```
SCALING STRATEGIES

Vertical Scaling          Horizontal Scaling         Auto-Scaling
(Scale UP)                (Scale OUT)                (Scale SMART)
                                                     
┌──────────┐              ┌────┐ ┌────┐ ┌────┐      ┌────┐     ┌────┐
│          │              │    │ │    │ │    │      │    │ ... │    │
│  BIGGER  │              │ S1 │ │ S2 │ │ S3 │      │ S1 │     │ Sn │
│  SERVER  │              │    │ │    │ │    │      │    │     │    │
│          │              └────┘ └────┘ └────┘      └────┘     └────┘
│ More CPU │                                              ▲
│ More RAM │              + Load Balancer            Scales based on
│ More Disk│                                        CPU / traffic /
└──────────┘              Harder to manage          queue depth
                          but virtually unlimited
Easier but has            
a ceiling                 
```

| Resource | What You'll Learn |
|----------|------------------|
| [Slides: Section 6 — Scalability](06-scalability/slides-section-6-scalability.pdf) | Scaling principles and strategies |
| [Scalability — Q&A](06-scalability/interview-questions-scalability.pdf) | Horizontal vs vertical, stateless design |
| [Scaling Strategies — Q&A](06-scalability/interview-questions-scaling-strategies.pdf) | Sharding, replication, partitioning |
| [Autoscaling & Cloud — Q&A](06-scalability/interview-questions-autoscaling-and-cloud-best-practices.pdf) | AWS/GCP autoscaling, cost optimization |
| [Concurrency & Parallelism — Q&A](06-scalability/interview-questions-concurrency-and-parallelism.pdf) | Threading, async patterns, race conditions |

<details>
<summary><b>Check Yourself</b></summary>

- Your database is the bottleneck at 50K reads/sec. Walk through your options.
- What is database sharding? What are the trade-offs of different sharding strategies?
- Explain the CAP theorem. Give a real-world example for each pair (CP, AP, CA).
</details>

> **FAANG Interview Tip:** Google loves asking "How would you scale this from 1K to 1M to 1B users?" Start with the simplest architecture and evolve it step by step. Show you know when each optimization becomes necessary.

**Read more:**
- [Scalability for Dummies (LeCloud)](https://web.archive.org/web/2221024/https://www.lecloud.net/tagged/scalability)
- [CAP Theorem Explained (DynamoDB paper)](https://www.allthingsdistributed.com/2012/01/amazon-dynamo-the-next-generation.html)
- [Database Sharding (MongoDB)](https://www.mongodb.com/resources/products/capabilities/database-sharding-explained)

---

### 07 — Storage and Databases
> *The biggest section — because data is the heart of every system.*

```
CHOOSING THE RIGHT DATABASE

                    Structured data?
                    ┌─── YES ──────────────────── NO ───┐
                    ▼                                    ▼
             Need ACID?                          What shape?
         ┌── YES ──┴── NO ──┐            ┌──────┬───────┬──────┐
         ▼                   ▼            ▼      ▼       ▼      ▼
    ┌─────────┐      ┌──────────┐    Key-Val  Document  Column  Graph
    │SQL (RDBMS)│    │ NewSQL   │    Redis   MongoDB   Cassandra Neo4j
    │PostgreSQL│     │CockroachDB│   DynamoDB          HBase
    │MySQL     │     │TiDB      │
    └─────────┘     └──────────┘
    
    Use for:         Use for:        Use for:
    Banking,         Scale +         Caching, content,
    inventory,       ACID needed     time-series,
    relationships                    social graphs
```

| Resource | What You'll Learn |
|----------|------------------|
| [Slides: Section 7 — Storage](07-storage-and-databases/slides-section-7-storage.pdf) | Storage landscape overview |
| [Intro to Storage — Q&A](07-storage-and-databases/interview-qna-introduction-to-storage-in-system-design.pdf) | SQL vs NoSQL, when to use what |
| [DB Performance — Q&A](07-storage-and-databases/interview-questions-database-performance-optimization-techniques.pdf) | Indexing, query optimization, connection pooling |
| [Advanced DB Topics — Q&A](07-storage-and-databases/interview-questions-advanced-database-topics.pdf) | Replication, partitioning, consensus |
| [Advanced DB — Answers](07-storage-and-databases/interview-questions-answers-advanced-database-topics.pdf) | Detailed answer guide |
| [Caching — Q&A](07-storage-and-databases/interview-questions-caching-for-speed-optimization.pdf) | Cache strategies, invalidation, Redis, Memcached |
| [Object Storage — Q&A](07-storage-and-databases/interview-questions-object-storage-in-modern-systems.pdf) | S3, blob storage, CDN integration |
| [Distributed Storage — Q&A](07-storage-and-databases/interview-questions-file-systems-and-distributed-storage.pdf) | HDFS, GFS, distributed file systems |

<details>
<summary><b>Check Yourself</b></summary>

- Explain write-ahead logging (WAL). Why is it essential for crash recovery?
- Compare cache-aside, write-through, and write-behind caching patterns. When would you use each?
- What is a B+ tree index? How does it differ from a hash index?
- You need to store 1 billion user profiles. Walk through your storage choices.
</details>

> **Real Interview Scenario (Meta):** "Design the data model for Facebook's News Feed. Users can post text, images, and videos. Posts can be liked, commented on, and shared. How do you store this? How do you query it efficiently for a user's feed?"

**Read more:**
- [Use The Index, Luke (SQL Indexing)](https://use-the-index-luke.com/) — the best SQL indexing resource
- [Redis Documentation](https://redis.io/docs/)
- [Caching Strategies (AWS)](https://aws.amazon.com/caching/best-practices/)
- [Designing Data-Intensive Applications — Ch. 3-6](https://dataintensive.net/)

---

### 08 — Performance
> *Fast is a feature. Users leave after 3 seconds of waiting.*

```
CACHING HIERARCHY

                    ┌─────────────────┐
                    │ Browser Cache    │  ~0ms (fastest)
                    └────────┬────────┘
                             ▼
                    ┌─────────────────┐
                    │ CDN Edge Cache  │  ~10-50ms
                    └────────┬────────┘
                             ▼
                    ┌─────────────────┐
                    │ API Gateway     │  ~1-5ms
                    │ Cache           │
                    └────────┬────────┘
                             ▼
                    ┌─────────────────┐
                    │ Application     │  ~1ms
                    │ Cache (Redis)   │
                    └────────┬────────┘
                             ▼
                    ┌─────────────────┐
                    │ Database Query  │  ~5-100ms (slowest)
                    │ Cache           │
                    └─────────────────┘
```

| Resource | What You'll Learn |
|----------|------------------|
| [Slides: Section 8 — Performance](08-performance/slides-section-8-performance.pdf) | Performance principles |
| [System Performance — Q&A](08-performance/interview-questions-with-detailed-answers-system-performance.pdf) | Latency, throughput, bottleneck analysis |
| [Messaging & Queues — Q&A](08-performance/interview-questions-messaging-and-queues-for-decoupling.pdf) | Kafka, RabbitMQ, SQS, async processing |
| [Real-Time Communication — Q&A](08-performance/interview-questions-real-time-communication.pdf) | WebSockets, SSE, polling, long-polling |
| [Big Data — Q&A](08-performance/interview-questions-big-data.pdf) | MapReduce, Spark, stream processing |

<details>
<summary><b>Check Yourself</b></summary>

- When would you use a message queue vs a direct API call?
- Compare Kafka and RabbitMQ. When would you choose each?
- How does back-pressure work in streaming systems?
</details>

**Read more:**
- [Kafka Documentation](https://kafka.apache.org/documentation/)
- [Latency Numbers Every Programmer Should Know](https://gist.github.com/jboner/2841832)
- [Understanding Message Queues (AWS)](https://aws.amazon.com/message-queue/)

---

### 09 — Reliability
> *Everything fails. The question is: does your system survive it?*

```
RELIABILITY PATTERNS

           Normal              Failure Detected        Recovery
         ┌────────┐           ┌────────────────┐     ┌──────────┐
         │Primary │──X──►     │  Failover to   │────►│ Primary  │
         │ Server │  failure  │  Standby/       │     │ restored │
         └────────┘           │  Secondary      │     └──────────┘
         ┌────────┐           └────────────────┘
         │Standby │  (hot/warm/cold)
         │ Server │
         └────────┘

   SLA Targets:
   ┌────────────┬────────────────┬──────────────────────┐
   │ Uptime     │ Downtime/year  │ Example              │
   ├────────────┼────────────────┼──────────────────────┤
   │ 99%        │ 3.65 days      │ Internal tools       │
   │ 99.9%      │ 8.77 hours     │ SaaS applications    │
   │ 99.99%     │ 52.6 minutes   │ Payment systems      │
   │ 99.999%    │ 5.26 minutes   │ AWS S3, telecom      │
   └────────────┴────────────────┴──────────────────────┘
```

| Resource | What You'll Learn |
|----------|------------------|
| [Slides: Section 9 — Reliability](09-reliability/slides-section-9-reliability.pdf) | Reliability engineering fundamentals |
| [System Reliability — Q&A](09-reliability/interview-questions-system-reliability.pdf) | SLAs, SLOs, SLIs, error budgets |
| [HA, Fault Tolerance, Failover — Q&A](09-reliability/interview-questions-on-high-availability-fault-tolerance-and-failover.pdf) | Active-passive, active-active, leader election |
| [Backup & Recovery — Q&A](09-reliability/interview-questions-backup-and-recovery-strategies.pdf) | RPO, RTO, backup strategies |
| [Disaster Recovery — Q&A](09-reliability/interview-questions-disaster-recovery-in-practice.pdf) | Multi-region, chaos engineering |

<details>
<summary><b>Check Yourself</b></summary>

- What's the difference between RPO and RTO? Calculate them for a banking system.
- Explain the difference between active-passive and active-active failover.
- How does Netflix's Chaos Monkey approach improve reliability?
</details>

> **FAANG Interview Tip:** Netflix pioneered chaos engineering. Be ready to discuss how you'd test failure scenarios proactively — not just handle them reactively.

**Read more:**
- [AWS Well-Architected — Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)
- [Google SRE Book (free online)](https://sre.google/sre-book/table-of-contents/)
- [Chaos Engineering (Principles)](https://principlesofchaos.org/)

---

### 10 — Security
> *Security is not optional. Every system design answer should address it.*

```
SECURITY LAYERS (Defense in Depth)

┌──────────────────────────────────────────┐
│                 Network                   │  Firewall, WAF, DDoS protection
│  ┌────────────────────────────────────┐  │
│  │            Transport               │  │  TLS/HTTPS, mTLS
│  │  ┌──────────────────────────────┐  │  │
│  │  │         Application          │  │  │  Auth, input validation, CORS
│  │  │  ┌────────────────────────┐  │  │  │
│  │  │  │        Data            │  │  │  │  Encryption at rest, masking
│  │  │  │  ┌──────────────────┐  │  │  │  │
│  │  │  │  │    Identity      │  │  │  │  │  RBAC, least privilege
│  │  │  │  └──────────────────┘  │  │  │  │
│  │  │  └────────────────────────┘  │  │  │
│  │  └──────────────────────────────┘  │  │
│  └────────────────────────────────────┘  │
└──────────────────────────────────────────┘
```

| Resource | What You'll Learn |
|----------|------------------|
| [Slides: Section 10 — Security](10-security/slides-section-10-security.pdf) | Security architecture overview |
| [Auth & Authorization — Q&A](10-security/interview-questions-authentication-and-authorization.pdf) | OAuth 2.0, JWT, SSO, RBAC vs ABAC |
| [Data Protection — Q&A](10-security/interview-questions-data-protection-and-secure-communication.pdf) | Encryption, TLS, key management |
| [Network Security — Q&A](10-security/interview-questions-network-and-infrastructure-security.pdf) | Firewalls, VPNs, zero trust |
| [Security (Focused) — Q&A](10-security/interview-questions-security-focused.pdf) | OWASP Top 10, SQL injection, XSS, CSRF |

<details>
<summary><b>Check Yourself</b></summary>

- Walk through the OAuth 2.0 authorization code flow step by step.
- How does TLS work? What happens during the handshake?
- What is the principle of least privilege and how do you apply it?
</details>

**Read more:**
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OAuth 2.0 Simplified (Aaron Parecki)](https://www.oauth.com/)
- [Zero Trust Architecture (NIST)](https://csrc.nist.gov/publications/detail/sp/800-207/final)

---

### 11 — System Design Blueprint
> *The framework that structures ANY system design answer.*

```
THE 4-STEP FRAMEWORK (use this in every interview)

Step 1: REQUIREMENTS (3-5 min)
├── Functional: "What should the system do?"
├── Non-functional: "How fast? How available? How consistent?"
├── Scale: "How many users? How much data? Read-heavy or write-heavy?"
└── Constraints: "Budget? Timeline? Existing infrastructure?"

Step 2: HIGH-LEVEL DESIGN (10-15 min)
├── Draw the main components (boxes and arrows)
├── Identify the data flow
├── Choose between monolith vs microservices
└── Pick databases, caches, queues at a high level

Step 3: DEEP DIVE (15-20 min)
├── Database schema design
├── API design (endpoints, request/response)
├── Dive into the most critical component
├── Discuss trade-offs of your choices
└── Handle edge cases

Step 4: WRAP UP (3-5 min)
├── Identify bottlenecks
├── Discuss how to scale
├── Mention monitoring and alerting
└── Suggest future improvements
```

| Resource | What You'll Learn |
|----------|------------------|
| [Slides: Section 11 — Blueprint](11-system-design-blueprint/slides-section-11-blueprint.pdf) | The systematic approach to any question |

**Read more:**
- [System Design Interview — An Insider's Guide (Alex Xu)](https://bytebytego.com/courses/system-design-interview) — THE book for FAANG prep
- [Grokking the System Design Interview](https://www.designgurus.io/course/grokking-the-system-design-interview) — structured course
- [Gaurav Sen System Design (YouTube)](https://www.youtube.com/@gaborage) — great video walkthroughs

---

### 12 — Applied System Designs
> *These are the actual questions asked at FAANG companies. Practice all of them.*

```
DIFFICULTY PROGRESSION

  Easy          Medium              Hard              Expert
  ─────         ──────              ────              ──────
  URL           Ticketing           Chat System       Search Engine
  Shortener     News Feed           Cloud Storage     E-Commerce
                Notifications       Video Sharing     Taxi App
                                    Auctions          Collab Docs
```

| # | System | Resource | Key Concepts Tested |
|---|--------|----------|-------------------|
| 12 | **URL Shortener** | [Slides](12-applied-system-designs/slides-section-12-url-shortener.pdf) | Hashing, base62 encoding, read-heavy design |
| 13 | **Ticketing System** | [Slides](12-applied-system-designs/slide-deck-section-13-ticketing.pdf) | Concurrency, seat locking, ACID transactions |
| 14 | **News Feed** | [Slides](12-applied-system-designs/slide-deck-section-14-newsfeed.pdf) | Fan-out, ranking algorithms, caching |
| 15 | **Notification System** | [Slides](12-applied-system-designs/slide-deck-section-15-notification.pdf) | Push vs pull, priority queues, rate limiting |
| 16 | **Chat System** | [Slides](12-applied-system-designs/slide-deck-section-16-chat.pdf) | WebSockets, message ordering, presence |
| 17 | **Auction Platform** | [Slides](12-applied-system-designs/slides-section-17-auctions.pdf) | Real-time bidding, consistency, time-sensitive |
| 18 | **Rental Platform** | [Slides](12-applied-system-designs/slide-deck-section-18-rental.pdf) | Search, booking, availability management |
| 19 | **Cloud Storage** | [Slides](12-applied-system-designs/slides-section-19-cloud-storage.pdf) | Chunking, dedup, sync, conflict resolution |
| 20 | **Video Sharing** | [Slides](12-applied-system-designs/slides-section-20-video-sharing.pdf) | Transcoding, adaptive streaming, CDN |
| 21 | **Search Engine** | [Slides](12-applied-system-designs/slides-section-21-search-engine.pdf) | Inverted index, ranking, crawling |
| 22 | **E-Commerce** | [Slides](12-applied-system-designs/slides-section-22-ecommerce.pdf) | Inventory, payments, order processing |
| 23 | **Taxi / Ride-Sharing** | [Slides](12-applied-system-designs/slides-section-23-taxi-app.pdf) | Geospatial indexing, real-time matching |
| 24 | **Collaborative Docs** | [Slides](12-applied-system-designs/slides-section-24-docs.pdf) | OT/CRDT, real-time sync, conflict resolution |
| 25 | **Final Review** | [Slides](12-applied-system-designs/slides-section-25-final.pdf) | Comprehensive review |

> **FAANG Interview Tip:** Don't just study the architecture — practice drawing it on a whiteboard (or virtual whiteboard) while explaining your reasoning out loud. The interview tests communication as much as knowledge.

**Read more:**
- [ByteByteGo — System Design Case Studies](https://bytebytego.com/)
- [System Design Interview (YouTube playlist — Gaurav Sen)](https://www.youtube.com/playlist?list=PLMCXHnjXnTnvo6alSjVkgxV-VH6EPyvoX)
- [Educative — Grokking System Design](https://www.designgurus.io/course/grokking-the-system-design-interview)

---

## Study Plan

| Week | Focus | Goal |
|------|-------|------|
| **1** | Sections 01–03 | Nail the fundamentals — you'll reference these in every answer |
| **2** | Sections 04–05 | Understand architecture patterns and infrastructure |
| **3** | Sections 06–07 | Master scalability and storage — the core of system design |
| **4** | Sections 08–10 | Performance, reliability, and security — the non-functional requirements |
| **5** | Section 11 | Internalize the blueprint framework — practice with a timer |
| **6-8** | Section 12 | Do 2 designs per day — start easy (URL shortener), end hard (search engine) |

---

## Companion Repos

| Repo | Focus |
|------|-------|
| [Core Java Interview Prep](https://github.com/phoenixtype/core-java-interview-prep) | OOP, Collections, Streams, Concurrency, Modern Java |
| [Spring Boot Interview Prep](https://github.com/phoenixtype/spring-boot-interview-prep) | DI, JPA, Security, Testing, Microservices |
| [AI Engineering Interview Prep](https://github.com/phoenixtype/ai-engineering-interview-prep) | ML/DL, Transformers, LLMs, RAG, Agents, MLOps |
