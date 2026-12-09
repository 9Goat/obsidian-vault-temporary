---
title: "SOA & Microservices — Master Exam Cheatsheet (All-in-One)"
type: cheatsheet
course: SOA
status: to-study
sources:
  - "AI Resources to read/SOA/Chapter4_Microservices_raw.md"
  - "AI Resources to read/SOA/Chapitre 5-Architecture SOA_2026-1_raw.md"
  - "AI Resources to read/SOA/Chapter6_Core_Architectural_Building_Blocks_raw.md"
  - "AI Resources to read/SOA/Communication_Patterns_Between_Services_raw.md"
  - "AI Resources to read/SOA/Keycloak_OAuth2_Course_raw.md"
tags:
  - exam-prep
  - soa
  - cheat-sheet
---

# SOA & Microservices — Master Exam Cheatsheet

**Course:** SOA & Microservices Architecture — Mme Najla Allouche, ISET Bizerte (2026/2027)
**Scope:** Everything from Chapter 4 (Microservices), Chapter 5 (SRP & DDD), Chapter 6 (Service Discovery + API Gateway), Communication Patterns (Sync/Async + Choreography/Orchestration) and the Keycloak/OAuth2 security document.

## Table of Contents

1. [[#1. Architecture Landscape — Monolith → Microservices]]
2. [[#2. Microservices Mindset, Teams & DevOps]]
3. [[#3. Functional Design — SRP & DDD]]
4. [[#4. Service Discovery]]
5. [[#5. API Gateway & Edge Services]]
6. [[#6. Synchronous & Asynchronous Communication]]
7. [[#7. Coordination — Choreography vs Orchestration]]
8. [[#8. Web Security — Auth Models, Crypto & JWT]]
9. [[#9. CSRF, CORS, OAuth2 & OIDC]]
10. [[#10. Master Decision Matrices]]
11. [[#11. Top 30 Exam Traps (Memorize These)]]
12. [[#12. Exam Questions & Answers Bank]]

---

## 1. Architecture Landscape — Monolith → Microservices

### 1.1 Core Definitions

| Term | One-line definition |
| :--- | :--- |
| **Microservice** | A small, independently deployable service performing a specific business function, communicating over a network. |
| **Monolith** | A single application doing everything, deployed as one unit. |
| **Modular Monolith** | A well-structured monolith with internal modules (contracts / implementation / tests) — still deployed as one unit. |
| **SOA** | Enterprise-wide integration architecture using coarse-grained services, usually an ESB, SOAP/XML, centralized governance. |

**Key phrase to quote:** *"Small, focused, and independently deployable."*

### 1.2 The Four Core Properties of a Microservice

1. Independent deployment
2. Scalability per service
3. Failure isolation
4. Technology flexibility (polyglot)

### 1.3 Key Characteristics

- Independently deployable
- Loosely coupled, highly cohesive
- Organized around **business capabilities**
- Technology-independent
- Resilient and scalable
- Communicates via **lightweight protocols** (HTTP/REST, gRPC, messaging)

### 1.4 Monolith vs Microservices

| Aspect | Monolith | Microservices |
| :--- | :--- | :--- |
| Codebase | Single | Many independent services |
| Deployment | Whole app redeployed for any change | Each service deployed independently |
| Scaling | Replicate the entire application | Scale only the service that needs it |
| Failure | One bug/failure can kill the system | Failure isolated per service |
| Tech stack | Uniform | Polyglot (per-service choice) |
| Data | One shared database | Database-per-service |

### 1.5 Granularity Ladder

| Architecture | Granularity |
| :--- | :--- |
| Monolithic | Single unit |
| SOA | Coarse granularity |
| Microservices | Fine granularity |

### 1.6 SOA vs Microservices (High-Yield Exam Table)

| Criterion | SOA | Microservices |
| :--- | :--- | :--- |
| **Goal** | Enterprise-wide integration | Application-level modularity + speed |
| **Protocols** | Heavy: SOAP/XML | Light: REST, gRPC, message queues |
| **Governance** | Centralized | Decentralized, team autonomy |
| **Granularity** | Coarse-grained | Fine-grained |
| **Integration** | **ESB** orchestrates | **Smart endpoints, simple pipes** (no ESB) |
| **Services** | Larger, shared infrastructure | Small, business capability each |

### 1.7 Architecture Evolution (4 Steps)

1. **Monolithic application** — single codebase, one deployment unit
2. **Modular monolith** — better internal structure, still one unit
3. **SOA** — services with well-defined interfaces + shared infrastructure (ESB)
4. **Microservices** — small independent services, loosely coupled, independently deployed

**Benefits of the evolution:** Scalability · Resilience · Agility · Technology freedom.

### 1.8 Technology Independence

- Any **language**: Java, Python, Go, Node.js, F#, C#…
- Any **database**: SQL, NoSQL → **polyglot persistence**
- Any **framework**: Spring Boot, Express.js, ASP.NET Core…

> **Golden rule:** *Bounded Contexts determine the technology choices, not the other way around.* First define the business boundary, **then** pick the best tool.

Resulting properties: freedom of choice · technology decoupling · faster innovation · easier evolution.

### 1.9 Advantages of Microservices

| Advantage | What it gives you |
| :--- | :--- |
| **Scalability** | Scale individual services under specific load |
| **Deployability** | Independent deploys → less downtime, frequent releases |
| **Team autonomy** | Teams own services, minimal coordination |
| **Failure isolation** | One failing service ≠ whole system down |

### 1.10 Challenges of Microservices

| Challenge | Description |
| :--- | :--- |
| **Complexity** | More components to architect, manage, develop |
| **Distributed data** | Consistency across many databases is hard |
| **Observability** | Needs advanced monitoring/tracing tooling |
| **Operational overhead** | Deploy, version, discover → strong DevOps required |

### 1.11 When to Use / Not Use

| Use Microservices when… | Avoid Microservices when… |
| :--- | :--- |
| Large, complex, multi-domain app with frequent updates | Small app with few features |
| Fast-growing teams needing independent ownership | Tight deadline |
| Specific components need independent scaling | Limited resources (no DevOps / distributed-systems expertise) |

**Shortcut table:**

| Choice | When |
| :--- | :--- |
| Microservices | Need scalability, flexibility, independent growth |
| Monolith | Need simplicity, speed, low cost |

---

## 2. Microservices Mindset, Teams & DevOps

### 2.1 Why Mindset Matters

> **Technology makes microservices possible. Mindset makes them perform.**

Mindset influences: **Boundaries · Responsibility · Communication · Trust · Delivery speed · Continuous improvement**.

### 2.2 Defining Service Boundaries

- Align services with **business domains** (DDD Bounded Contexts).
- **Never** split by technical layer (UI service / business service / DB service).
- **Independent service = independent team.**
- Formula: `1 Bounded Context = 1 Service + its own DB + 1 independent team`.

### 2.3 Cross-Functional vs Functional Teams

| Functional (bad for microservices) | Cross-Functional (good) |
| :--- | :--- |
| Separate silos: analysts, testers, developers | One mixed team: Dev + QA + Ops + Product |
| Hand-offs at every stage | End-to-end delivery, no hand-offs |
| Slow, coordination-heavy | Faster cycles, true ownership |

**Team requirements:** cross-functional · own the full lifecycle (`build → run`) · able to deploy independently.

### 2.4 DevOps Culture

> **"You build it, you run it."**

- The same team deploys, monitors, scales its service.
- Automation and tooling become essential.
- Cultural shift: from *"throw it over the wall"* → **ownership**.

**Infinity loop:** `Plan → Code → Build → Test → Publish → Deploy → Operate → Monitor → (back to Plan)`.

**Benefits:** faster delivery · increased reliability · better scalability · empowered teams.

### 2.5 CI/CD Properties

| Property | Meaning |
| :--- | :--- |
| **Fast** | Faster delivery of value |
| **Safe** | Automated tests & quality checks |
| **Independent** | Teams deploy with confidence |
| **Resilient** | Easy rollback + canary deployments |

### 2.6 Infrastructure Ownership

Each team owns:

| Area | Covers |
| :--- | :--- |
| **Deployment pipelines** | Automate, publish, manage deployments |
| **Infrastructure definitions** | IaC, containers, consistent environments |
| **Monitoring & alerting** | Availability, performance, fast detection |

**Result:** faster delivery · reliable systems · accountability · better performance.

---

## 3. Functional Design — SRP & DDD

### 3.1 Single Responsibility Principle (SRP)

> **Definition:** A module, class or function should have **only one reason to change**.

- It is about **separation of concerns**.
- **Why it matters:** better maintainability · easier testing · reduced coupling · clear code ownership.

### 3.2 SRP Refactoring Example

| Before (violates SRP) | After (SRP applied) |
| :--- | :--- |
| `UserManager` does 3 jobs: manage input, process business logic, access DB | `userInputHandler` → `BusinessLogicProcessor` → `DBaseSeRepository` |

### 3.3 Why SRP Matters for Service Boundaries

- Helps decide how to split a system into modules/services.
- Clear boundaries → fewer overlapping responsibilities, easier debugging, better scaling, faster dev.
- Lays the groundwork for **DDD**.

**Monolith → services along responsibility lines:**

| Function extracted | Resulting service |
| :--- | :--- |
| User management | `USERS SERVICE` |
| Order processing | `ORDERS SERVICE` |
| Stock tracking | `INVENTORY SERVICE` |
| Payment management | `PAYMENTS SERVICE` |

### 3.4 Why DDD?

- Software complexity mirrors business complexity.
- DDD emphasizes: **collaboration with domain experts**, **modeling business domains**, **defining boundaries**.
- Key philosophy: **ubiquitous language** + **contextual models**.

### 3.5 Tactical DDD Building Blocks (Must Memorize)

| Building Block | Definition | E-commerce Example |
| :--- | :--- | :--- |
| **Entity** | Object with a unique **identity** | `Order`, `User` |
| **Value Object** | **Immutable**, defined by attributes, **no identity** | `Address`, `Money` |
| **Aggregate** | Cluster of entities/VOs treated as one unit | `Order` (root) + `OrderItem` + `Money` |
| **Repository** | Abstraction to access aggregates | `OrderRepository` |
| **Domain Service** | Operation that doesn't fit an entity/VO | `PricingService` |
| **Domain Event** | Something that **has happened** | `OrderCreated`, `OrderShipped` |

### 3.6 Strategic DDD — Subdomain Types

| Type | Meaning | Invest |
| :--- | :--- | :--- |
| **Core Domain** | Key differentiator / competitive advantage (e.g., pricing engine) | **Maximum custom effort** |
| **Supporting Domain** | Supports the core but not differentiating (e.g., inventory, shipping) | Build/maintain as needed |
| **Generic Domain** | Off-the-shelf commodity (e.g., auth, email, notifications) | **Buy / reuse** |

**Nested picture:** Generic (outer) → Supporting (middle) → Core (inner).

### 3.7 Bounded Context & Context Mapping

> **Bounded Context:** An explicit boundary within which a domain model and its ubiquitous language apply and stay consistent. Different contexts may use the same word with different meanings.

> **Context Mapping:** Documents how bounded contexts relate and communicate (Shared Kernel, Customer/Supplier, Published Language, Open Host Service).

**Example map (e-commerce):**

| Context | Owns |
| :--- | :--- |
| Order Context | Orders + customers |
| Payment Context | Payments + transactions |
| Shipping Context | Shipments + deliveries |
| Inventory Context | Stock + availability |

**Relationship types (from the course):**

- Order ↔ Payment → **Shared Kernel**
- Payment → Shipping → **Published Language**
- Shipping → Inventory → **Open Host Service**

### 3.8 SRP + DDD = Service Boundaries

```
SRP (one responsibility, one reason to change)
  + DDD (bounded contexts, natural domain boundaries)
  = Clear service boundaries (aligned, scalable, maintainable)
```

**E-commerce example:**

| Team | Bounded Context | Service | Responsibilities |
| :--- | :--- | :--- | :--- |
| Orders Team | Orders | Order Service | Validate order · calculate price · save order |
| Payments Team | Payments | Payment Service | Process payment · validate · update order service |
| Shipping Team | Shipping | Shipping Service | Schedule delivery · track shipment · update stock |

### 3.9 Chapter Flow (memorize the chain)

`SRP → Tactical DDD (Entities/VOs/Aggregates) → Strategic DDD (Subdomains/Bounded Contexts) → Define service boundaries → Scalable, business-aligned systems`

---

## 4. Service Discovery

### 4.1 Why It Matters

- Containers/cloud: instances are **created, stopped, scaled constantly**.
- **Hard-coded IPs break** as soon as an instance moves.

**Benefits:**

| Benefit | Meaning |
| :--- | :--- |
| **Location transparency** | Services don't know where others are |
| **Dynamic scaling** | New instances auto-discovered |
| **Fault tolerance** | Traffic routed only to healthy instances |

### 4.2 Key Concepts

| Concept | Role |
| :--- | :--- |
| **Service Registry** | Central DB of available, healthy instances (IP/port) |
| **Service Provider** | Registers itself |
| **Service Consumer** | Looks up the target service |
| **Health Check** | Heartbeat; registry keeps only healthy nodes |

### 4.3 The 5-Step Registration Flow

1. Provider (**Service B**) **registers** with the registry (Consul / Eureka).
2. Provider sends **heartbeats** (health checks).
3. Consumer (**Service A**) **looks up** Service B.
4. Registry returns **IP:port** (e.g., `10.0.0.2:8080`).
5. Consumer calls that address **directly**.

**If heartbeat stops:** instance marked **unhealthy** → **evicted** → lookups return only healthy nodes.

### 4.4 Client-Side Discovery

> The **client** queries the registry and **chooses** an instance (client-side load balancing). *"The client is smart."*

| Advantages | Disadvantages |
| :--- | :--- |
| No extra network hop | Client must know registry logic |
| Direct control over load balancing | Must update every client (worse in polyglot) |

**Tools:** Netflix Eureka, DNS-based.

### 4.5 Server-Side Discovery

> The client calls a **Load Balancer / API Gateway**, which queries the registry and forwards the request.

| Advantages | Disadvantages |
| :--- | :--- |
| Clients stay simple | Extra network hop |
| Centralized routing, retries, policy, security, observability | LB is a new dependency |

**Tools:** AWS ELB, NGINX, HAProxy.

### 4.6 Client-Side vs Server-Side

| Criterion | Client-Side | Server-Side |
| :--- | :--- | :--- |
| **Responsibility** | Client handles discovery | Middleware (LB/Gateway) handles discovery |
| **Load balancing** | In the client | Centralized |
| **Complexity** | More client logic/config | Simplified client |

> **Exam trap:** In **both** patterns services **still register** with the registry. The **only** difference is **who queries it and picks the instance**.

### 4.7 DNS-Based Discovery

- Uses standard DNS records; common in containers.
- **Kubernetes:** `kube-dns` / `CoreDNS` → e.g., `service-b.default.svc.cluster.local`.
- Flow: query service name → DNS returns IPs → call via API Gateway.
- **+** Works with standard libraries, no discovery code.
- **−** Limited TTL control, **no native health-check integration** (unless extended) → possible stale IPs.

### 4.8 Decision Tree

| Question | Answer | Result |
| :--- | :--- | :--- |
| Do you control all clients? | No | **Server-Side** |
| Do you control all clients? | Yes → next | — |
| Need centralized routing control? | Yes | **Server-Side** |
| Need centralized routing control? | No | **Client-Side** |

### 4.9 Tools Cheat Sheet

| Category | Tools |
| :--- | :--- |
| Client-side | Netflix Eureka, Consul |
| Server-side | AWS ELB, NGINX, HAProxy |
| DNS-based | CoreDNS (K8s), AWS Route 53 |
| Kubernetes | DNS-based internally, automatic registration/routing |

### 4.10 Summary Benefits

Better scalability · high availability · resilient systems.

---

## 5. API Gateway & Edge Services

### 5.1 Definition

> **API Gateway:** A **single entry point** for client requests to multiple backend services. It handles **cross-cutting concerns** and offloads them from backends.

**Why use one:** centralized security/policy · better performance/scalability · observability · simpler client integrations.

### 5.2 The 5 Core Roles (memorize in order)

1. **Routing** — send requests to the right service (often + service discovery).
2. **Rate Limiting** — protect against abuse/overload.
3. **Authentication & Authorization** — validate identity and rights.
4. **Protocol Translation** — e.g., HTTP → gRPC.
5. **Caching** — cache frequent responses.

### 5.3 API Gateway vs BFF

| Aspect | Single API Gateway | Backend-for-Frontend (BFF) |
| :--- | :--- | :--- |
| Structure | One gateway for all clients | Per-client gateways (Web BFF, Mobile BFF) |
| Focus | Generic cross-cutting concerns | Tailored APIs, optimized UX/payload |
| Use when | Simplicity + shared needs | Clients have unique requirements |

**BFF adopters:** Netflix, Airbnb.

### 5.4 The 4 Gateway Anti-Patterns

| # | Anti-pattern | Description | Impact |
| :--- | :--- | :--- | :--- |
| 01 | **Gateway as a Monolith** | Too much **business logic** in the gateway | Tight coupling, slow releases, hard debugging |
| 02 | **Overloaded Gateway** | Too many responsibilities → bottleneck | Performance drop, **SPOF** |
| 03 | **Ignoring Security** | No auth/authz at the edge | Unauthorized access, leaks, compliance issues |
| 04 | **Poor Scalability** | Not built to scale with traffic | Latency, failures, bad UX |

> **Rule:** Let the gateway **route, secure, observe** — **not** run business logic.

### 5.5 Request Flow (4 Steps + Status Codes)

1. Client sends request to gateway (`/api/resource`).
2. Gateway **authenticates** (Auth Service). Fail → **`401 Unauthorized`**.
3. Gateway checks **rate limit**. Exceeded → **`429 Too Many Requests`**.
4. Gateway **routes** to backend → backend responds through gateway.

> Auth is checked **before** rate limiting in the course flow.

### 5.6 Benefits of Edge Services

1. Centralized control over API traffic
2. Improved security & compliance
3. Simplifies clients (offload common logic)
4. Protocol & data transformation
5. Monitoring & analytics at the edge

**Tools:** Kong, NGINX, AWS API Gateway, Apigee, Envoy.

---

## 6. Synchronous & Asynchronous Communication

### 6.1 Synchronous Communication

> Client **waits** for the response; calling thread is **blocked**.

- **Examples:** REST over HTTP, gRPC.
- **Properties:** direct & simple · strong coupling · potential latency · predictable.
- **Use cases:** real-time requests, simple request-response workflows.

### 6.2 Spring HTTP Clients

| Client | Style | Blocking? | Notes |
| :--- | :--- | :--- | :--- |
| **`FeignClient`** | Declarative (interface + annotations) | Yes | Eureka/LoadBalancer integration, less boilerplate |
| **`RestTemplate`** | Imperative (`getForObject`) | Yes | **Deprecated in Spring Framework 7** |
| **`RestClient`** | Imperative/fluent | Yes | Modern replacement for `RestTemplate` (sync) |
| **`WebClient`** | Reactive (WebFlux) | **No** | Non-blocking, high concurrency |

**FeignClient example:**

```java
@FeignClient(name = "CLIENT-SERVICE")
public interface ClientClient {
    @GetMapping("/clients/{id}")
    Client getClient(@PathVariable Long id);
}
```

**Feign cycle:** `Java method → Feign proxy → HTTP GET → JSON response → Client object`.

**Feign limits:** blocking by default · Spring Cloud dependency · not for WebFlux · configure timeouts/errors.
**Best practice:** define timeouts, handle errors, avoid long call chains.

**`RestTemplate` limits:** blocks threads · boilerplate · poor for high concurrency · deprecated in Spring 7.

### 6.3 Asynchronous Communication

> Caller **does not wait**; it sends a message/event and continues immediately.

- **Examples:** event-driven systems, message queues (Kafka, RabbitMQ).
- **Properties:** loose coupling · improved scalability · high resilience · better performance · handles spikes.
- **Use cases:** event processing, notifications, background/batch tasks.

### 6.4 Request-Response vs Fire-and-Forget

| Criterion | Request-Response (sync) | Fire-and-Forget (async) |
| :--- | :--- | :--- |
| **Reliability** | Easier error handling | Requires reliable messaging |
| **Complexity** | Simpler | More components |
| **Latency** | Higher (waiting) | Lower, non-blocking |

### 6.5 Request/Response vs Publish-Subscribe

| Model | Nature | Coupling | Ideal for |
| :--- | :--- | :--- | :--- |
| **Request/Response** | Sync, blocking, immediate reply | Strong | Web API calls, payments |
| **Publish/Subscribe** | Async, non-blocking, via broker/topics | Loose | Notifications, IoT ingestion, decoupled systems |

### 6.6 Three Topology Patterns

1. **Point-to-Point** — direct two-service call. *Simple real-time.*
2. **Publish-Subscribe (Event Bus)** — producer → bus → many consumers. *Scalability + loose coupling.*
3. **Brokered Messaging** — producer → broker → consumer. *Reliability + decoupling.*

### 6.7 HTTP vs Apache Kafka

| Feature | HTTP (sync standard) | Kafka (async pub/sub) |
| :--- | :--- | :--- |
| **Model** | Request/Response, stateless, point-to-point | Pub/Sub, topics + consumer groups |
| **Persistence** | Transient | **Persistent** (events on disk) |
| **Throughput** | Limited by sync waiting | **High throughput** |
| **Use cases** | Web apps, REST APIs, immediate validation | Event-driven, real-time pipelines, large integrations |

### 6.8 JMS vs RabbitMQ vs Kafka

| Criterion | JMS | RabbitMQ | Kafka |
| :--- | :--- | :--- | :--- |
| **Model** | P2P + Pub/Sub (per impl.) | P2P + Pub/Sub (exchanges) | Pub/Sub distributed logs + partitions |
| **Message type** | Java messages | Text (AMQP) | Binary (format-independent) |
| **Performance** | Good, less scalable | Very good, horizontal | Very high throughput |
| **Reliability** | High (tx, ACK) | High (ACK, replication, quorum) | Very high (replication, partitions, recovery) |
| **Ecosystem** | Broad (Java EE, Spring) | Broad (AMQP, plugins) | Very broad (Connect, Streams, Big Data) |
| **Ease of use** | Medium | Easy | Complex (partitions, offsets) |
| **Typical use** | Java EE, enterprise integration | Microservices, task queues | Streaming, logs, analytics, Big Data |

**One-liners:**
- **JMS:** Java standard, reliable, enterprise integration.
- **RabbitMQ:** simple, flexible, performant → microservices queues.
- **Kafka:** high-volume streaming, logs, analytics.

### 6.9 Decision Flowchart (Slide 11)

```
Is low latency required?
 ├─ No  → Asynchronous Event-Driven
 └─ Yes → Is strong coupling acceptable?
           ├─ Yes → Synchronous (REST, gRPC)
           └─ No  → Is high reliability necessary?
                     ├─ Yes → Asynchronous with Message Queue
                     └─ No  → Asynchronous Event-Driven
```

### 6.10 Immediate Feedback Tree (Slide 12)

```
Do you need immediate feedback?
 ├─ Yes → Request/Response
 └─ No  → Many consumers?
           ├─ Yes → Publish/Subscribe
           └─ No  → Request/Response
```

### 6.11 Hybrid Architectures (Ground Reality)

Most real systems mix both:
- **HTTP (sync)** to validate cart / take payment (immediacy).
- **Pub/Sub (async)** to notify shipping / analytics (decoupling).

---

## 7. Coordination — Choreography vs Orchestration

### 7.1 The Problem

A business task spans many services (`order → payment → stock → shipping`). **How do we coordinate it and keep consistency under failure?**

Two answers: **Choreography** (decentralized) vs **Orchestration** (centralized).

### 7.2 Choreography

> **Event-driven, no central controller.** Each service listens for relevant events, reacts, and emits its own events (via Pub/Sub: Kafka, RabbitMQ).

**Metaphor:** *dancers reacting to the music — no conductor.*

| ✓ Advantages | ✗ Disadvantages |
| :--- | :--- |
| Highly scalable | Hard to debug / trace overall flow |
| Fully decoupled, easy to add components | Risk of **event storms** |

### 7.3 Orchestration

> A **central Orchestrator** drives the workflow: makes decisions, calls services (sync or async), handles responses.

**Principle:** Services act **only on explicit instruction**.

| ✓ Advantages | ✗ Disadvantages |
| :--- | :--- |
| Full visibility of business flow | Strong coupling to orchestrator |
| Simplified debugging | Orchestrator = **SPOF** |
| Easy complex transactions & **compensations (rollback)** | Potential scaling bottleneck |

### 7.4 Same Process, Two Approaches

| Choreographed | Orchestrated |
| :--- | :--- |
| Order emits `OrderCreated` → Inventory updates + emits `StockUpdated` → Shipping emits `ShipmentDispatched` → Notification reacts | Orchestrator calls Order → Payment → Inventory → Shipping in sequence |
| Flow **emerges** from interactions | Flow **statically defined** by one entity |

### 7.5 Decision Rules

| Favor **Orchestration** when… | Favor **Choreography** when… |
| :--- | :--- |
| Absolute need for central control/monitorability | Maximum flexibility & scalability wanted |
| Complex flows needing **compensating transactions (rollback)** | Flows are simple or purely reactive |
| — | Different teams manage services independently |

> **Exam trap:** "Choreography is always better because it's decoupled" is **false** — complex rollback workflows favor **Orchestration**.

---

## 8. Web Security — Auth Models, Crypto & JWT

### 8.1 Monolith vs Distributed Security

**Monolith (session/cookie based, Spring Security + Thymeleaf):**
- Secure cookie management (vs **XSS**)
- CSRF protection
- Session security (expiration, secure storage)
- Authorization (roles)
- Brute-force protection (attempt limits)
- HTTPS everywhere

**Distributed SOA/microservices:**
- Clients → single **API Gateway** (REST)
- Authentication centralized in a dedicated **Authentication Server** (OAuth2, OIDC, JWT) with its own DB
- Each microservice has its own DB
- Asynchronous comms via a **broker** (Kafka, ActiveMQ, RabbitMQ)

### 8.2 SSO & Authentication Servers

> **SSO (Single Sign-On):** One identifier + password grants access to multiple applications. Simplifies identity management, improves UX and security.

| Solution | Ideal for |
| :--- | :--- |
| **Keycloak** | Open-source, self-hosted, flexible, customizable |
| Okta | Large enterprises, robust cloud, easy integration |
| AWS Cognito | AWS ecosystem, integrated low-cost IAM |
| ForgeRock | Advanced IAM, big budgets |
| Azure AD | Microsoft ecosystem |

**Why Keycloak:** full control over infra/data · customizable · free, open-source, no cloud lock-in.

### 8.3 Stateful vs Stateless Authentication

| Feature | Stateful | Stateless (JWT) |
| :--- | :--- | :--- |
| **Session lives** | On auth server (`Sessions` table: `S_ID`, `S_Val`) | In a signed **JWT** held by the client |
| **Client storage** | Cookie (`sessionID = 123`) | Local Storage |
| **Request header** | `Cookie: sessionID = 123` | `Authorization: JWT` |
| **Server validation** | `getSession(123)` + authz check | Verify JWT **signature** + restore session + authz check |

> Stateless scales better: any service verifies locally with the public key — **no shared session store**.

### 8.4 JWT Generation & Verification

1. User → `login(username, password)` to **Auth Service**.
2. Auth Service validates credentials.
3. `jwt.sign()`: `payload (userId) + Private Key = JWT`.
4. JWT returned to user, stored.
5. User sends `request + JWT` to **Another Service**.
6. `jwt.verify()`: `JWT + Public Key = payload` — **without calling Auth Service**.

### 8.5 Asymmetric Cryptography (RSA)

| Goal | Operation | Keys |
| :--- | :--- | :--- |
| **Authenticity / integrity (Signature)** | Sign with **Private Key**, verify with **Public Key** | *"Only Anne could have written this."* |
| **Confidentiality (Encryption)** | Encrypt with **Public Key**, decrypt with **Private Key** | *"Only Anne can read this."* |

> **Classic trap:** never invert these two.

### 8.6 Hashing (RSA vs HMAC)

> **Hashing:** one-way transformation into a fixed-length **fingerprint/hash**. **Impossible to recover** the original.

**Asymmetric (RSA signature):**
- *Sign:* `Data → Hash → Fingerprint → Encrypt with Private Key → Signature`
- *Verify:* hash received data → Fingerprint 1; decrypt signature with Public Key → Fingerprint 2; if equal → valid.

**Symmetric (HMAC):**
- Bob & Alice share the **same secret key**.
- Bob sends `Data + HMAC-SHA256(Data, secret)`.
- Alice recomputes and compares.

### 8.7 Encoding & Base64

> **Encoding:** convert binary → ASCII text (URLs, emails, protocols). **Reversible — zero security.**

**Base64 mini-example (`ASD` → `QVNE`):**

| Step | 1 | 2 | 3 | 4 |
| :--- | :--- | :--- | :--- | :--- |
| Text | A | S | D | — |
| Binary (8-bit) | 01000001 | 01010011 | 01000100 | — |
| 6-bit groups | 010000 | 010101 | 001101 | 000100 |
| Base64 | Q | V | N | E |

*(3 bytes = 24 bits → four 6-bit groups → four Base64 chars.)*

### 8.8 JWT Anatomy

Format: **`xxx.yyy.zzz`** = `Header.Payload.Signature` (RFC 7519, compact, self-contained, digitally signed).

**1. Header**

```json
{ "alg": "HS256", "typ": "JWT" }
```

**2. Payload** (claims + custom data)

```json
{
  "sub": "1234567890",
  "iss": "http://localhost:8080/auth",
  "aud": ["Web Front End", "Mobile App"],
  "exp": 54789005,
  "nbf": null,
  "iat": 49865432,
  "jti": "idr56543ftu8909876",
  "name": "med",
  "roles": ["admin", "author"]
}
```

**3. Signature**

```
HMACSHA256(base64UrlEncode(header) + "." + base64UrlEncode(payload), secret)
```
(or RSA: hash + encrypt with Private Key)

### 8.9 The 7 Registered Claims

| Claim | Meaning |
| :--- | :--- |
| `iss` | **Issuer** — who created the token |
| `sub` | **Subject** — main subject (user/client) |
| `aud` | **Audience** — intended recipient(s) |
| `exp` | **Expiration** — token invalid after this time |
| `nbf` | **Not Before** — invalid before this time |
| `iat` | **Issued At** — creation timestamp |
| `jti` | **JWT ID** — unique ID (prevents replay/reuse) |

**Claim categories:** Registered (standard) · Public (`role`, `name`) · Private (custom, e.g., `user_id`, `permissions`).

> **Critical trap:** JWT payload is **encoded, NOT encrypted**. Anyone can Base64URL-decode and read it. The signature guarantees **integrity/authenticity**, **not confidentiality** — never put secrets in a JWT.

---

## 9. CSRF, CORS, OAuth2 & OIDC

### 9.1 CSRF (Cross-Site Request Forgery)

> **Definition:** An attacker tricks an **already-authenticated user** into executing a **forged HTTP request** on a trusted site, using the victim's own rights, without their awareness.

**Why it works:**
1. User logs in → gets `Set-Cookie: sessionID=123`.
2. Attacker sends a malicious link/email.
3. Victim clicks → browser sends `POST /virement`.
4. **Browser auto-attaches the cookie** → server sees a valid session → executes.

### 9.2 CSRF Defense — Synchronizer Token (primary)

1. Client requests form (`GET /form` with cookie).
2. Server generates a **CSRF token** and stores it in the server session.
3. Server returns HTML form with a **hidden input** containing the token.
4. Client submits form with cookie **and** hidden token.
5. Server verifies: *form token must match session token* → else **403 Forbidden**.

> Works because the attacker's forged request **cannot know** the session-bound token.

**Additional defenses:**
- Avoid `GET` for state changes (stops link attacks, **not** JS `POST`).
- Ask for user confirmation on critical actions.
- Re-authenticate (old password) / confirm by email or SMS.
- **Referer check** on sensitive pages.

### 9.3 CORS (Cross-Origin Resource Sharing)

Cross-origin Ajax (e.g., `frontend.com` → `POST /tasks` on `backend.com`) triggers a **preflight** `OPTIONS` request.

**Flow:**
1. Client → `OPTIONS /tasks` to backend (preflight).
2. Backend responds: `Access-Control-Allow-Origin`, `Access-Control-Allow-Headers`, `Access-Control-Expose-Headers`.
3. Client → real `POST /tasks`.
4. Backend → response.

> `OPTIONS` = "ask permission before cross-origin call" (allowed methods/headers/origins).

### 9.4 OAuth2

> **Definition:** An **authorization delegation** framework with a three-party architecture: **Client**, **Resource Server**, **Authorization Server** (+ **Resource Owner** = user).

**Flows:**

| Flow | How it works | Note |
| :--- | :--- | :--- |
| **Implicit** | Auth server sends the **token directly** in the redirect | Legacy, exposes token in URL |
| **Authorization Code** | Auth server sends an **ephemeral code**; Resource Server exchanges it for the token over a **back channel** | Secure: browser never sees the real token |
| **Authorization Code + PKCE** | Extension of auth code with a proof key | Modern recommendation (marked `?` in slides) |

**Authorization-Code sequence:**
`/Resource → redirect to Auth Server → /authenticate → login form → {code} → Resource Server → back-channel token request → Auth Token → SessionID → /Resource → resource`.

### 9.5 OIDC (OpenID Connect)

> **Definition:** A protocol **on top of OAuth2** for **identity/authentication**. Introduces the **ID Token** (a JWT).

**Three tokens:**

| Token | Purpose |
| :--- | :--- |
| **ID Token** (JWT) | User identity |
| **Access Token** | Authorization to access resources |
| **Refresh Token** | Obtain new access tokens |

**OIDC + JWT verification:**
1. Auth-code exchange → Auth Server returns **`Auth Token JWT`**.
2. Resource Server → requests the **Public Key** from Auth Server (once).
3. Performs **local signature verification** on subsequent requests (no repeated calls to Auth Server).

> **Critical trap:** **OAuth2 = authorization only.** **OIDC = authentication/identity layer** on top, via the **ID Token**.

---

## 10. Master Decision Matrices

### 10.1 Architecture Choice

| If you need… | Choose |
| :--- | :--- |
| Simplicity, speed, low cost, small team | Monolith |
| Clean internal structure but simple deployment | Modular Monolith |
| Enterprise-wide integration, legacy systems, centralized governance | SOA (ESB) |
| Scalability, fine-grained autonomy, independent deployment | Microservices |

### 10.2 Discovery Choice

| Situation | Choice |
| :--- | :--- |
| You control all clients AND don't need centralized routing | Client-Side |
| Otherwise (uncontrolled clients or centralized control) | Server-Side |
| Container/K8s with standard DNS | DNS-Based (CoreDNS) |

### 10.3 Communication Choice

| Situation | Choice |
| :--- | :--- |
| Immediate feedback, short-lived, ordered | Sync (REST/gRPC) |
| Broadcast to many consumers, decoupling | Pub/Sub (Kafka/RabbitMQ) |
| Reliable background task | Message Queue (RabbitMQ) |
| High-volume streaming, replay, analytics | Kafka |
| Java EE enterprise integration | JMS |

### 10.4 Coordination Choice

| Situation | Choice |
| :--- | :--- |
| Central control, audit, complex rollbacks | Orchestration |
| Flexibility, scalability, simple reactive flows | Choreography |

### 10.5 Auth & Security Choice

| Situation | Choice |
| :--- | :--- |
| Monolith with server sessions | Stateful (cookie) |
| Microservices, horizontal scaling | Stateless (JWT) |
| Need identity/auth on top of OAuth2 | OIDC (ID Token) |
| Need authorization delegation | OAuth2 |
| Cross-origin browser API | CORS preflight |
| Cookie-based auth + forms | CSRF Synchronizer Token |

---

## 11. Top 30 Exam Traps (Memorize These)

1. **Microservice** = small, focused, **independently deployable**.
2. **Modular Monolith** ≠ independent deploy — **still one unit**.
3. **SOA = coarse + ESB + SOAP/XML + centralized**; **Microservices = fine + smart endpoints + lightweight + decentralized**.
4. **Granularity:** Monolith (single) → SOA (coarse) → Microservices (fine).
5. **Bounded Contexts determine technology**, not the reverse.
6. **Never split by technical layer** — split by **business capability**.
7. **1 Bounded Context = 1 service + 1 DB + 1 team**.
8. **SRP** = one reason to change.
9. **Entity = identity**; **Value Object = immutable, no identity**.
10. **Aggregate Root** controls access + invariants to the cluster.
11. **Domain Service** = logic spanning entities/VOs.
12. **Core Domain** gets maximum investment; **Generic** is bought/reused.
13. **Bounded Context** = boundary of a consistent model/language.
14. **Context Mapping** documents integration types (Shared Kernel, Published Language, Open Host Service).
15. In **both** discovery patterns, services **register**; only the **querier differs**.
16. **Client-Side** = no extra hop, smart client; **Server-Side** = simple client, centralized control, extra hop.
17. **DNS discovery** lacks native health checks & TTL control.
18. **Gateway roles:** Routing, Rate Limiting, Auth, Protocol Translation, Caching.
19. **BFF** = per-client backends (Netflix, Airbnb); Gateway = one for all.
20. **Gateway as a Monolith** = business logic in the gateway (bad).
21. Gateway flow: **Auth → 401**, then **Rate Limit → 429**.
22. **`RestTemplate` deprecated in Spring 7** → use `RestClient` (sync) / `WebClient` (reactive).
23. **`FeignClient` = declarative, blocking**; integrates Eureka.
24. **Sync = strong coupling + latency**; **Async = loose coupling + resilience**.
25. **Kafka** = persistent log, topics, consumer groups, high throughput; **RabbitMQ** = task queues; **JMS** = Java EE.
26. **Choreography** = no central controller, event storms risk; **Orchestration** = central, SPOF, easy rollbacks.
27. **Stateful** = session on server, cookie; **Stateless** = JWT on client, verify with public key.
28. **Sign with Private, verify with Public** (authenticity); **Encrypt with Public, decrypt with Private** (confidentiality).
29. **Base64/encoding = zero security**; **JWT payload is encoded, NOT encrypted**.
30. **OAuth2 = authorization**; **OIDC = authentication** (ID Token). **CSRF** → Synchronizer Token; **CORS** → `OPTIONS` preflight.

---

## 12. Exam Questions & Answers Bank

### Part A — Short Answer / Definitions

**Q1. Define a microservice and list its four core properties.**
A microservice is a small, independently deployable service that performs a specific business function and communicates over a network. Properties: (1) independent deployment, (2) scalability per service, (3) failure isolation, (4) technology flexibility.

**Q2. Why is a modular monolith still a monolith?**
It has clean internal modules with contracts and tests, but it is **packaged and deployed as a single unit** — modules cannot be deployed or scaled independently.

**Q3. Contrast SOA and microservices on granularity, protocols, governance and integration.**
SOA: coarse-grained, SOAP/XML, centralized governance, **ESB**. Microservices: fine-grained, REST/gRPC/messaging, decentralized governance, **smart endpoints and simple pipes** (no ESB).

**Q4. What are the four main challenges of microservices?**
Complexity, distributed data consistency, observability, operational overhead (DevOps).

**Q5. When should you NOT use microservices?**
Small applications, tight deadlines, and limited resources (no distributed-systems/DevOps expertise).

**Q6. State the SRP and explain its relevance to service boundaries.**
A module/class/function should have **only one reason to change**. Applied to services, each service owns one business capability, so a change in one feature doesn't ripple across unrelated services.

**Q7. Distinguish Entity vs Value Object with an example.**
An **Entity** is defined by a unique **identity** that persists through changes (`Order` with `orderId`). A **Value Object** is **immutable**, has **no identity**, and is equal when all attributes match (`Money(10,"EUR")`, `Address`).

**Q8. What is an Aggregate Root?**
The primary entity that controls access to a cluster of entities/value objects and enforces business invariants (e.g., `Order` as root over `OrderItem` and `Money`).

**Q9. Define Core, Supporting and Generic subdomains.**
**Core:** competitive differentiator → maximum investment. **Supporting:** complements core, not differentiating → build as needed. **Generic:** commodity (auth, email) → buy/reuse.

**Q10. What is a Bounded Context?**
An explicit boundary within which a specific domain model and ubiquitous language are consistent. Different contexts may define the same concept differently.

**Q11. What is Context Mapping and name three relationship types.**
It documents how Bounded Contexts relate and integrate. Types: **Shared Kernel**, **Customer/Supplier**, **Published Language**, **Open Host Service**.

**Q12. How do SRP and DDD combine to define service boundaries?**
SRP ensures one responsibility per service (one reason to change); DDD groups responsibilities around real business capabilities (Bounded Contexts) rather than technical layers → clear, autonomous, maintainable boundaries.

**Q13. Why does hard-coding service IPs fail in microservices?**
Instances are created, stopped and scaled dynamically; IPs change, so static config breaks. A registry enables dynamic lookup, scaling and fault tolerance.

**Q14. Describe the 5-step service registration/lookup flow.**
Provider registers → sends heartbeats → consumer looks up → registry returns IP:port → consumer calls directly.

**Q15. What happens when a service stops sending heartbeats?**
Health check fails → registry marks it **unhealthy** and **evicts** it → lookups return only healthy instances.

**Q16. Explain Client-Side vs Server-Side discovery.**
Client-Side: the **client** queries the registry and picks an instance (client-side LB). Server-Side: the client calls an **LB/API Gateway** which queries the registry and routes. In both, services still register.

**Q17. Why is DNS-based discovery sometimes insufficient?**
Limited **TTL control** (clients cache stale IPs) and **no native health-check integration** unless an orchestrator (Kubernetes) extends it.

**Q18. Which discovery approach do you choose if you don't control all clients?**
**Server-Side discovery** (decision tree: uncontrolled clients → server-side).

**Q19. List the five core roles of an API Gateway.**
Routing, Rate Limiting, Authentication & Authorization, Protocol Translation, Caching.

**Q20. Differentiate API Gateway and BFF.**
A single API Gateway handles generic cross-cutting concerns for all clients. A **BFF** provides **client-specific** backend layers (Web BFF, Mobile BFF) that optimize payloads and UX (Netflix, Airbnb).

**Q21. Name the four gateway anti-patterns.**
Gateway as a Monolith, Overloaded Gateway, Ignoring Security, Poor Scalability.

**Q22. In the gateway request flow, what status codes appear and when?**
Auth failure → **401 Unauthorized**; valid auth but exceeded quota → **429 Too Many Requests**; auth is checked **before** rate limiting.

**Q23. Define synchronous vs asynchronous communication.**
Sync: caller **blocks** waiting for the response (REST, gRPC). Async: caller sends a message/event and continues immediately (Kafka, RabbitMQ).

**Q24. Compare `FeignClient` and `RestTemplate`; what replaces `RestTemplate`?**
`FeignClient` is **declarative** (annotated interface, proxy generated, Eureka integration). `RestTemplate` is **imperative** (`getForObject`). Both blocking. `RestTemplate` is **deprecated in Spring Framework 7** → use **`RestClient`** (sync) or **`WebClient`** (reactive).

**Q25. When choose RabbitMQ vs Kafka?**
RabbitMQ: task queues, simple API, AMQP routing, moderate volume. Kafka: high throughput, persistent log, real-time analytics, Big Data, multiple consumer groups.

**Q26. Compare Request/Response and Publish/Subscribe.**
Request/Response: sync, blocking, strong coupling, immediate reply (payments, web APIs). Pub/Sub: async, non-blocking, broker/topics, loose coupling, fan-out (notifications, IoT).

**Q27. What are the main benefits and risks of Choreography?**
Benefits: highly scalable, fully decoupled, easy to add components. Risks: hard debugging/tracing, **event storms**.

**Q28. What are the main benefits and risks of Orchestration?**
Benefits: full flow visibility, simplified debugging, easy compensations/rollbacks. Risks: **strong coupling**, **SPOF**, scaling bottleneck.

**Q29. When is Orchestration preferred over Choreography?**
When central control/monitorability is required and flows are complex with **compensating transactions (rollbacks)**.

**Q30. Define SSO and explain why Keycloak is often chosen.**
SSO = one login grants access to many apps. Keycloak: open-source, self-hosted, flexible/customizable, full control over infrastructure and user data, no cloud lock-in.

**Q31. Compare stateful and stateless authentication.**
Stateful: session stored on server (`Sessions` table), client holds a `sessionID` cookie; server calls `getSession()`. Stateless: signed **JWT** held by the client in Local Storage, sent via `Authorization: JWT`; server verifies the signature and restores identity/roles.

**Q32. Why does stateless auth scale better in microservices?**
Any service can verify the JWT locally with the Auth Server's **public key** — no shared session store or per-request call to the Auth Server.

**Q33. Explain signing vs encryption with asymmetric keys.**
**Signing:** sign with **Private Key**, verify with **Public Key** → authenticity/integrity. **Encryption:** encrypt with **Public Key**, decrypt with **Private Key** → confidentiality.

**Q34. What is hashing? Distinguish RSA vs HMAC signature.**
Hashing = one-way transformation to a fixed-length fingerprint, irreversible. **RSA (asymmetric):** hash → encrypt with Private Key → verify by decrypting with Public Key. **HMAC (symmetric):** both parties share one secret key and recompute the MAC.

**Q35. Does Base64 provide security? Why?**
No. It is **reversible encoding** (binary → ASCII text) used for transport (URLs, emails, protocols) — it provides **zero confidentiality**.

**Q36. Name the three JWT parts and their contents.**
**Header** (algorithm + type), **Payload** (claims: registered/public/private), **Signature** (`xxx.yyy.zzz`).

**Q37. List the 7 registered JWT claims and explain `nbf` and `jti`.**
`iss`, `sub`, `aud`, `exp`, `nbf`, `iat`, `jti`. **`nbf` (Not Before):** token must not be accepted before that time. **`jti` (JWT ID):** unique identifier preventing replay/reuse.

**Q38. Why must you never put secrets in a JWT payload?**
The payload is **Base64URL-encoded, not encrypted** — anyone can decode and read it. The signature guarantees integrity/authenticity, not confidentiality.

**Q39. Explain the CSRF attack and the Synchronizer Token defense.**
Attack: victim's browser auto-attaches session cookies to a forged cross-site request. Defense: server generates a session-bound token, embeds it as a hidden form field, and rejects submissions whose token doesn't match the session (→ 403).

**Q40. Why is avoiding `GET` for state changes insufficient against CSRF?**
It blocks simple hyperlink attacks, but malicious JavaScript can still forge `POST` requests with the victim's cookies.

**Q41. What triggers a CORS preflight, and what does the server return?**
A cross-origin Ajax call triggers an `OPTIONS` request. The server returns `Access-Control-Allow-Origin`, `Access-Control-Allow-Headers`, `Access-Control-Expose-Headers`.

**Q42. Define OAuth2 and name its architecture roles.**
An **authorization delegation** framework with roles: **Resource Owner** (user), **Client**, **Resource Server**, **Authorization Server**.

**Q43. Compare Implicit vs Authorization-Code flow.**
Implicit: token returned directly in the redirect (exposes it in browser). Authorization Code: browser only receives an **ephemeral code**; the Resource Server exchanges it for the token over a **back channel** (secure).

**Q44. What does OIDC add on top of OAuth2?**
An **authentication/identity layer** via the **ID Token (JWT)**, alongside the **Access Token** and **Refresh Token**.

**Q45. How does a Resource Server validate JWTs locally under OIDC?**
It fetches the Authorization Server's **Public Key** once, then performs **signature verification** locally for each request — no per-request call to the Auth Server.

---

### Part B — Scenario / Applied Questions

**Q46. A startup of 4 developers has 6 weeks to launch a bakery MVP. A teammate proposes 5 microservices with separate DBs and Kubernetes. Advise.**
**No — use a Monolith or Modular Monolith.** Reasons: small app/low complexity → monolith cheaper; tight deadline → microservices slow initial delivery; limited resources → no DevOps/distributed-systems expertise. A modular monolith gives clean internal contracts while remaining a single deployment unit.

**Q47. A company split into 4 microservices but kept Frontend/Backend/QA/Ops silos; releases still take 3 weeks of hand-offs. Diagnose and fix.**
They adopted microservices **technically** but not the **mindset** (Conway's Law, functional silos). Fix: (1) reorganize into **cross-functional autonomous teams** aligned 1-to-1 with Bounded Contexts; (2) adopt DevOps **"you build it, you run it"**; (3) give teams ownership of **CI/CD pipelines, IaC, monitoring/alerting**.

**Q48. Classify: (a) dynamic AI pricing engine, (b) warehouse stock tracking, (c) email/SMS notifications.**
(a) **Core Domain** (competitive differentiator). (b) **Supporting Domain** (supports core). (c) **Generic Domain** (commodity → buy/reuse).

**Q49. Classify: `Order` + `OrderItem` + `Money`; and `ShippingAddress`.**
`Order`+`OrderItem`+`Money` = **Aggregate** with `Order` as **Aggregate Root** (Entity), `Money` a **Value Object**. `ShippingAddress` = **Value Object**.

**Q50. A polyglot platform (Python/Java/Go) exposes services to mobile, third parties and internal apps; you need centralized retries and security. Which discovery?**
**Server-Side discovery.** You don't control all clients (mobile/third-party) → decision tree says server-side; centralized routing/retries/security is exactly what an LB/API Gateway (NGINX, AWS ELB, HAProxy) provides; avoids re-implementing registry logic in every language.

**Q51. During load testing, a mobile client gets `401` on some requests and `429` on others, but backend logs show no traffic. Explain.**
Both are generated **at the gateway**: `401` = auth service rejected the token (step 2, auth failed); `429` = token valid but the **rate limiter** blocked the quota. The gateway shields the backend from unauthorized and abusive traffic.

**Q52. Design communication for checkout: (1) immediate card validation, (2) email receipt, (3) broadcast order-completed to Analytics + Inventory.**
(1) **Sync Request/Response** (FeignClient/RestClient) — immediate feedback, ordered. (2) **Async Fire-and-Forget / Message Queue** (RabbitMQ) — reliable background task. (3) **Async Pub/Sub** (Kafka/event bus) — multiple independent consumers, non-blocking.

**Q53. Follow the Slide 11 flowchart: low latency required, strong coupling NOT acceptable.**
Then check high reliability: **Yes → Asynchronous with Message Queue**; **No → Asynchronous Event-Driven**.

**Q54. Why do real systems use hybrid communication architectures?**
Different interactions have different needs: user-facing actions need **immediate feedback** (sync HTTP), while background side effects and multi-consumer broadcasts need **asynchronous Pub/Sub** (decoupling, resilience).

**Q55. A bank loan workflow spans 5 services; a hold must be rolled back on failure and regulators need end-to-end visibility. Choose coordination.**
**Orchestration.** Central control/monitorability (regulatory visibility) + complex **compensating transactions (rollback)** — both favor a central orchestrator.

**Q56. A user tampers with a JWT: changes `"roles":["user"]` to `["admin"]`, re-encodes Base64URL, resends with the original signature. What happens?**
The service **rejects it (401 Unauthorized)**: the signature was computed over the original header+payload; verification (HMAC recompute or RSA decrypt-and-compare) fails against the modified payload.

**Q57. Explain how stateless auth lets a microservice verify a user without calling the Auth Service each time.**
The Auth Service signs the JWT with its **Private Key**; the microservice caches the **Public Key** once and verifies each token locally (`jwt.verify()`), extracting `sub`/`roles` without network calls.

**Q58. Distinguish Encoding (Base64), Hashing and Asymmetric Encryption.**
**Encoding:** reversible binary→text, no security. **Hashing:** one-way fingerprint, irreversible. **Asymmetric encryption:** encrypt with Public, decrypt with Private → confidentiality.

**Q59. A web app at `frontend.com` calls `backend.com` via Ajax. What happens before the real request, and why?**
The browser sends a CORS **preflight `OPTIONS /tasks`** to `backend.com` to check allowed origins/methods/headers. Only if the backend authorizes it does the browser send the actual `POST`.

**Q60. Why doesn't the Authorization Server return the Access/ID token directly in the browser redirect, and how are later API calls validated?**
Because the **Authorization-Code flow** keeps the real token out of the browser: the browser gets only an **ephemeral code**, exchanged for the token over a secure **back channel**. Later, the Resource Server fetches the **Public Key once** and verifies each **JWT signature locally**.

---

### Part C — Rapid Fire (one-line answers)

| Question | Answer |
| :--- | :--- |
| Microservice in 3 words? | Small, focused, independently deployable |
| Modular monolith deployed how? | As a single unit |
| SOA integration bus? | ESB (Enterprise Service Bus) |
| Microservices alternative to ESB? | Smart endpoints, simple pipes |
| SRP in one line? | One reason to change |
| Entity defined by? | Unique identity |
| Value Object defined by? | Immutable attributes, no identity |
| Aggregate example? | Order (root) + OrderItem + Money |
| Core domain investment? | Maximum |
| Generic domain strategy? | Buy / reuse |
| Who queries the registry in client-side? | The client |
| Who queries the registry in server-side? | LB / API Gateway |
| K8s DNS component? | CoreDNS (kube-dns) |
| Five gateway roles? | Routing, rate limiting, auth, protocol translation, caching |
| Gateway auth failure code? | 401 Unauthorized |
| Gateway rate limit code? | 429 Too Many Requests |
| `FeignClient` style? | Declarative, blocking |
| `RestTemplate` status? | Deprecated in Spring 7 |
| `RestTemplate` replacements? | `RestClient` (sync), `WebClient` (reactive) |
| Choreography metaphor? | Dancers reacting to music |
| Orchestration risk? | SPOF + coupling |
| Async fan-out tool? | Kafka / Pub-Sub |
| Java enterprise messaging standard? | JMS |
| Session stored where in stateful? | Server (`Sessions` table) |
| Token stored where in stateless? | Client (Local Storage) |
| Sign with which key? | Private |
| Verify with which key? | Public |
| Encrypt with which key? | Public |
| Decrypt with which key? | Private |
| Hashing direction? | One-way (irreversible) |
| Base64 security? | None (reversible encoding) |
| JWT format? | `Header.Payload.Signature` |
| JWT 7 claims? | `iss sub aud exp nbf iat jti` |
| JWT payload encrypted? | No — only encoded |
| CSRF primary defense? | Synchronizer Token |
| CORS preflight method? | `OPTIONS` |
| OAuth2 purpose? | Authorization delegation |
| OIDC purpose? | Authentication / identity |
| OIDC identity token? | ID Token (JWT) |
| Refresh token use? | Get new access tokens |

---

## Final Revision Checklist

- [ ] Draw the monolith → SOA → microservices granularity ladder from memory.
- [ ] Recite the SOA vs Microservices table (5 criteria).
- [ ] Write the 6 Tactical DDD blocks with examples.
- [ ] Explain Core/Supporting/Generic + Bounded Context + Context Mapping.
- [ ] Draw the 5-step service registration flow and the health-check eviction.
- [ ] Recite the discovery decision tree.
- [ ] Recite the 5 gateway roles + 4 anti-patterns + 401/429 flow.
- [ ] Compare `FeignClient` / `RestTemplate` / `RestClient` / `WebClient`.
- [ ] Recite JMS vs RabbitMQ vs Kafka in 3 sentences.
- [ ] Draw the communication decision flowchart.
- [ ] Recite Choreography vs Orchestration table + decision rules.
- [ ] Recite stateful vs stateless table.
- [ ] Recite sign/verify vs encrypt/decrypt key rules.
- [ ] Recite the 7 JWT claims + why payload isn't secret.
- [ ] Trace CSRF attack + Synchronizer Token defense.
- [ ] Trace CORS preflight.
- [ ] Trace Authorization-Code + OIDC sequence.
- [ ] Do Part C rapid-fire **without looking**, then Part A/B.
