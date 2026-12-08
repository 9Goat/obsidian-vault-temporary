---
title: "10: SOA and Microservices Exam Review, Cheat Sheet, and Q&A Bank"
type: exam-note
course: SOA
module: Exam Preparation & Review
status: to-study
confidence: low
source: "Chapter4_Microservices_raw.md, Chapitre 5-Architecture SOA_2026-1_raw.md, Chapter6_Core_Architectural_Building_Blocks_raw.md, Communication_Patterns_Between_Services_raw.md, Keycloak_OAuth2_Course_raw.md"
tags:
  - exam-prep
  - soa
  - cheat-sheet
  - active-recall
---

# 10: SOA and Microservices Exam Review, Cheat Sheet, and Q&A Bank

**Course:** SOA & Microservices Architecture — Mme Najla Allouche, ISET Bizerte (2026/2027)  
**Overview:** This high-yield revision note acts as a master summary and exam cheat sheet across all five course topics, followed by a comprehensive bank of 20 exam-style Questions and Answers with collapsed solutions for active recall.

## Quick Navigation
- [[#1 High-Yield Architecture & Evolution Cheat Sheet]]
- [[#2 DDD & Service Boundaries Cheat Sheet]]
- [[#3 Service Discovery & API Gateway Cheat Sheet]]
- [[#4 Communication & Coordination Decision Matrix]]
- [[#5 Web Security, Cryptography & Auth Cheat Sheet]]
- [[#6 Common Exam Pitfalls & Traps]]
- [[#7 Master Active Recall Q&A Bank (20 Questions)]]

---

## 1 High-Yield Architecture & Evolution Cheat Sheet

| Architecture Style | Deployment Unit | Granularity | Infrastructure / Coupling | Data Storage | Best Suited For |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Traditional Monolith** | Single artifact (`.war`, `.jar`, `.dll`) | Single block | Tightly coupled internal layers; uniform tech stack | Single shared database | Small apps, tight deadlines, small teams, low complexity |
| **Modular Monolith** | **Single artifact** | Coherent internal modules with contracts | Better structure than spaghetti monolith; still one deployment unit | Shared or partitioned DB | Good maintainability when deployment complexity is unwanted |
| **SOA (Traditional)** | Multiple enterprise services | **Coarse granularity** | **Enterprise Service Bus (ESB)**; SOAP/XML; centralized governance | Heterogeneous enterprise DBs | Enterprise-wide integration across large legacy systems |
| **Microservices** | **Independent per service** | **Fine granularity** | **Smart endpoints, simple pipes** (REST, gRPC, messaging); decentralized governance | **Database-per-service** (polyglot persistence) | Large/complex apps, growing autonomous teams, targeted scaling |

- **Core Microservices Properties:** Independent deployment · Scalability per service · Failure isolation · Technology flexibility (polyglot).
- **Core Microservices Challenges:** Architectural complexity · Distributed data consistency · Observability · Operational DevOps overhead.
- **DevOps Culture:** *"You build it, you run it"* — cross-functional teams (Dev + QA + Ops + Product) owning pipelines, IaC, and monitoring/alerting.

---

## 2 DDD & Service Boundaries Cheat Sheet

### Tactical DDD Building Blocks
- **Entity:** Object defined by a unique **Identity** (`id`) that persists through state changes (e.g., `Order`, `User`).
- **Value Object:** **Immutable** object defined purely by its attributes, **without identity** (e.g., `Address`, `Money`).
- **Aggregate (Root):** A cluster of entities and value objects treated as a single transactional unit (`Order` root containing `OrderItem`s and `Money`).
- **Repository:** Abstraction mediating between the domain aggregate and data storage (`OrderRepository`).
- **Domain Service:** Business logic that does not naturally belong to a single Entity or Value Object (`PricingService`).
- **Domain Event:** A record of something that has happened in the domain (`OrderCreated`, `OrderShipped`).

### Strategic DDD
- **Subdomains:**
  - **Core Domain:** Main competitive advantage / business differentiator (invest maximum custom engineering effort).
  - **Supporting Domain:** Complements the core business (build/maintain as needed).
  - **Generic Domain:** Standard off-the-shelf / commodity capabilities (buy/reuse, e.g., auth, email).
- **Bounded Context:** Explicit boundary within which a specific domain model and ubiquitous language apply consistently.
- **Context Mapping:** Explicit documentation of integration relationships between bounded contexts (Shared Kernel, Published Language, Open Host Service).
- **Boundary Rule:** `SRP (one reason to change) + DDD (Bounded Context) = Clean, autonomous service boundary`.

---

## 3 Service Discovery & API Gateway Cheat Sheet

### Service Discovery
- **Registry:** Central catalog storing active, healthy service instances (`Consul`, `Eureka`).
- **Health Checks:** Heartbeat signals keep healthy nodes; unresponsive nodes are evicted automatically.
- **Client-Side Discovery:** Client queries registry and performs **client-side load balancing** (Netflix Eureka / Spring Cloud). Pros: no extra network hop. Cons: smart client logic required in every language.
- **Server-Side Discovery:** Client calls a **Load Balancer / API Gateway**, which queries the registry and routes traffic (AWS ELB, NGINX, HAProxy). Pros: thin clients, centralized policies. Cons: extra network hop, middleware dependency.
- **DNS-Based Discovery:** Standard DNS queries (Kubernetes CoreDNS). Pros: standard libraries. Cons: DNS TTL caching and lack of native app health checks without orchestrator integration.

### API Gateway & BFF
- **Roles:** Routing, Rate Limiting, Authentication & Authorization, Protocol Translation (e.g., HTTP → gRPC), Caching.
- **Gateway vs. BFF:**
  - **API Gateway:** Single entry point handling common cross-cutting concerns for all clients.
  - **Backend-for-Frontend (BFF):** Client-tailored backend layers (Web BFF, Mobile BFF) optimizing UX and payload (Netflix, Airbnb).
- **4 Anti-Patterns:**
  1. *Gateway as a Monolith* (putting business logic in the gateway)
  2. *Overloaded Gateway* (bottleneck / SPOF)
  3. *Ignoring Security* (no auth at the edge)
  4. *Poor Scalability* (unprepared for traffic spikes)

---

## 4 Communication & Coordination Decision Matrix

### Communication Styles

| Style / Tool | Nature | Blocking? | Key Advantages | Typical Use Cases |
| :--- | :--- | :--- | :--- | :--- |
| **`FeignClient`** | Declarative HTTP (Spring Cloud) | **Yes** (blocking) | Minimal boilerplate, interface annotations, Eureka integration | Synchronous microservice-to-microservice REST calls |
| **`RestTemplate`** | Imperative HTTP (Spring) | **Yes** (blocking) | Familiar imperative API | Legacy Spring apps (**deprecated in Spring 7**) |
| **`RestClient`** | Imperative/Fluent HTTP | **Yes** (blocking) | Modern synchronous standard in Spring 6+ | Synchronous REST calls in modern Spring |
| **`WebClient`** | Reactive HTTP (WebFlux) | **No** (non-blocking) | Highly scalable, event-loop driven | High-concurrency reactive microservices |
| **RabbitMQ** | Message Broker (AMQP) | **No** (async) | Flexible routing (exchanges), simple API, high reliability | Asynchronous task queues, background jobs, microservices events |
| **Apache Kafka** | Distributed Event Log | **No** (async) | Persistent on disk, huge throughput, consumer groups, partitions | Real-time event streams, data pipelines, analytics, audit logs |

### Workflow Coordination: Choreography vs. Orchestration

```mermaid
flowchart TD
    Coord{"Need to coordinate multi-service workflow?"}
    Coord --> Q1{"Need central control, audit, or complex rollbacks?"}
    Q1 -->|Yes| Orch["Orchestration (Central Controller)"]
    Q1 -->|No| Q2{"Want maximum flexibility and decentralized teams?"}
    Q2 -->|Yes| Chor["Choreography (Event-Driven / Pub-Sub)"]
    Q2 -->|No| Review["Reconsider architecture"]
```

- **Choreography:** Decentralized, event-driven (*"dancers reacting to music"*). High scalability and loose coupling, but hard to debug and risks event storms.
- **Orchestration:** Central controller explicitly commanding services. Clear flow visibility and easy **compensating transactions (rollback)**, but orchestrator is tightly coupled, a potential bottleneck, and a single point of failure (SPOF).

---

## 5 Web Security, Cryptography & Auth Cheat Sheet

### Stateful vs. Stateless Authentication
- **Stateful:** Server stores session (`Sessions` table: `S_ID` → session object); client holds cookie `Set-Cookie: sessionID=123`. Fails to scale horizontally without sticky sessions or distributed session stores.
- **Stateless (JWT):** Server generates a digitally signed **JSON Web Token (JWT)**; client stores in Local Storage and sends in header `Authorization: JWT`. Any service with the public key verifies the signature locally without calling the Auth Server.

### Cryptography & JWT Anatomy
- **Asymmetric Signing:** Sign with **Private Key**, verify with **Public Key** (guarantees **authenticity & integrity**).
- **Asymmetric Encryption:** Encrypt with **Public Key**, decrypt with **Private Key** (guarantees **confidentiality**).
- **Hashing:** One-way fingerprint (RSA digital signature or HMAC with shared secret). Original data cannot be recovered.
- **Encoding (Base64):** Reversible binary-to-text conversion. **Provides zero security.**
- **JWT Structure:** `Header.Payload.Signature` (`xxx.yyy.zzz`).
  - **7 Registered Claims:** `iss` (issuer), `sub` (subject), `aud` (audience), `exp` (expiration), `nbf` (not before), `iat` (issued at), `jti` (unique JWT ID).
  - **Payload is encoded, NOT encrypted:** Never place unencrypted secrets in a JWT payload!

### Web Attacks & Delegation
- **CSRF (Cross-Site Request Forgery):** Attacker tricks victim's browser into sending an authenticated request (browser automatically attaches session cookies).
  - *Primary defense:* **CSRF Synchronizer Token** (hidden form token validated against session-stored token).
- **CORS (Cross-Origin Resource Sharing):** Browser sends a preflight **`OPTIONS`** request before cross-origin Ajax calls to check allowed origins, methods, and headers.
- **OAuth2:** Authorization delegation framework (Client, Resource Server, Authorization Server, Resource Owner).
  - *Implicit Flow:* Direct token in callback (legacy).
  - *Authorization-Code Flow:* Ephemeral code sent to browser; real token exchanged over secure back channel.
- **OpenID Connect (OIDC):** Authentication/identity layer **on top of OAuth2**; introduces the **ID Token (JWT)** alongside Access and Refresh tokens.

---

## 6 Common Exam Pitfalls & Traps

> [!warning] Top 10 Exam Traps to Memorize
> 1. **Modular Monolith vs. Microservices:** A modular monolith has clean modules, but it is **still deployed as a single unit**.
> 2. **SOA vs. Microservices Granularity:** SOA is **coarse-grained** and relies on a central **ESB**; microservices are **fine-grained** and use **smart endpoints** without an ESB.
> 3. **Service Boundaries:** Never split microservices by **technical layer** (UI, business logic, DB). Split by **business capability (Bounded Context)** where each service owns its data.
> 4. **Entity vs. Value Object:** Two Entities with different IDs are different even if all attributes match. Two Value Objects with the same attributes are equal (they have **no identity** and are **immutable**).
> 5. **Client-Side vs. Server-Side Discovery:** In both, services register with the registry. The only difference is **who queries the registry**: the Client vs. the Load Balancer/Gateway.
> 6. **Business Logic in API Gateway:** Placing business logic inside the gateway triggers the **Gateway as a Monolith** anti-pattern.
> 7. **`RestTemplate` Deprecation:** `RestTemplate` is deprecated in Spring Framework 7; use **`RestClient`** (sync) or **`WebClient`** (reactive).
> 8. **Choreography vs. Rollbacks:** Choreography is decoupled, but if a multi-step workflow needs **compensating transactions (rollback)**, **Orchestration** is the correct answer.
> 9. **Asymmetric Keys:** We sign with the **Private Key** (verified by Public Key) and encrypt with the **Public Key** (decrypted by Private Key). Do not invert them.
> 10. **OAuth2 vs. OIDC:** OAuth2 is strictly **authorization delegation**. Authentication / identity is provided by **OpenID Connect (OIDC)** via the **ID Token**.

---

## 7 Master Active Recall Q&A Bank (20 Questions)

> [!question]- Q1: What are the four core properties of a microservice, and what is its official definition?
> **Answer:** A microservice is a small, independently deployable service that performs a specific business function and communicates over a network. Its four core properties are:
> 1. Independent deployment
> 2. Scalability per service
> 3. Failure isolation
> 4. Technology flexibility (polyglot)

> [!question]- Q2: Can a Modular Monolith scale individual modules independently? Explain why or why not.
> **Answer:** No. Even though a modular monolith has clean internal boundaries, contracts, and tests separating its modules, it is **still packaged and deployed as a single unit**. Scaling requires replicating the entire application.

> [!question]- Q3: Contrast traditional SOA and Microservices on three dimensions: communication infrastructure, granularity, and governance.
> **Answer:**
> 1. **Infrastructure:** SOA relies on an **Enterprise Service Bus (ESB)** for message transformation and orchestration; Microservices favor **smart endpoints and simple communication channels** (REST, gRPC, messaging).
> 2. **Granularity:** SOA services are **coarse-grained**; Microservices are **fine-grained**.
> 3. **Governance:** SOA has **centralized** enterprise governance; Microservices favor **decentralized** governance and autonomous teams.

> [!question]- Q4: What does the phrase "Bounded Contexts determine technology choices, not the other way around" mean?
> **Answer:** In microservices architecture, you must first define clear service boundaries around business domains (Bounded Contexts). Once the problem boundary is established, you select the best programming language, framework, and database (polyglot persistence) suited to solve that specific problem—rather than creating services simply to try out different technologies.

> [!question]- Q5: What is Conway's Law implication for microservices teams, and what team structure is required?
> **Answer:** Organizations tend to design systems that copy their communication structures. Traditional functional silos (Frontend, Backend, DBA, QA) lead to tightly coupled monolithic systems. Microservices require **cross-functional, autonomous teams** (Dev, QA, Ops, Product) that own a single Bounded Context end-to-end under the principle *"You build it, you run it"*.

> [!question]- Q6: Define the Single Responsibility Principle (SRP) and explain how it applies to microservice boundaries.
> **Answer:** SRP states that a module, class, or function should have **only one reason to change**. Applied to microservices, it means each service must focus on one business capability or subdomain, ensuring that changes to one business feature do not force changes or redeployments across unrelated services.

> [!question]- Q7: In Domain-Driven Design (DDD), what is the difference between an Entity, a Value Object, and an Aggregate Root? Give an e-commerce example for each.
> **Answer:**
> - **Entity:** Has a unique identity (`id`) that distinguishes it even if attributes change (e.g., `Order` with `orderId: 101`, `User`).
> - **Value Object:** Immutable object defined solely by its attribute values, with no identity (e.g., `Money(amount: 50, currency: "EUR")`, `Address`).
> - **Aggregate Root:** The primary entity that controls access and maintains business invariants for a group of entities and value objects (e.g., `Order` acting as root over its line items `OrderItem` and `Money`).

> [!question]- Q8: Name and describe the three types of subdomains in Strategic DDD. Which one deserves the highest investment?
> **Answer:**
> 1. **Core Domain:** The primary business differentiator and source of competitive advantage (e.g., custom pricing engine). **Deserves the highest engineering investment.**
> 2. **Supporting Domain:** Complements and supports the core business, but does not provide a competitive edge (e.g., warehouse inventory tracking).
> 3. **Generic Domain:** Standard commodity functionality that could be purchased off-the-shelf or reused (e.g., user authentication, email notifications).

> [!question]- Q9: How does a Service Registry detect and handle a crashed service instance?
> **Answer:** Active service instances continuously send **heartbeat signals** to the Service Registry. If an instance crashes or fails its health check, the heartbeat stops, prompting the registry to mark the instance as **unhealthy** and evict it from the active instance pool. Subsequent lookups from clients or gateways route traffic only to remaining healthy nodes.

> [!question]- Q10: When should you select Client-Side Service Discovery over Server-Side Service Discovery according to the course decision tree?
> **Answer:** You should only select **Client-Side Discovery** if:
> 1. You **control all the clients**, **and**
> 2. You **do not need centralized control of routing**.
> In all other cases (uncontrolled clients or need for centralized control/security), use **Server-Side Discovery**.

> [!question]- Q11: Explain the Backend-for-Frontend (BFF) pattern and contrast it with a single "one-size-fits-all" API Gateway.
> **Answer:** A single API Gateway provides one uniform entry point for all clients handling generic cross-cutting concerns. The **BFF pattern** creates dedicated, client-specific gateway layers (e.g., Web BFF vs. Mobile BFF) that tailor API responses, aggregate data, and optimize payloads specifically for the unique UX and bandwidth requirements of each client platform.

> [!question]- Q12: List the four common API Gateway anti-patterns and state the danger of "Gateway as a Monolith".
> **Answer:**
> 1. Gateway as a Monolith
> 2. Overloaded Gateway
> 3. Ignoring Security
> 4. Poor Scalability
> The **"Gateway as a Monolith"** anti-pattern occurs when business logic is placed into the gateway. This creates tight coupling, slows release cycles, complicates debugging, and turns the gateway into an unmaintainable bottleneck.

> [!question]- Q13: Trace the sequence of events and HTTP status codes when a client request hits an API Gateway with an invalid token, and when a valid client exceeds its rate limit.
> **Answer:**
> 1. Client calls `API Gateway /api/resource`.
> 2. Gateway calls `Auth Service` to validate the token. If invalid, the gateway immediately returns **`401 Unauthorized`** (request does not proceed to the rate limiter or backend).
> 3. If authentication succeeds, the gateway checks the `Rate Limiter` quota. If the quota is exceeded, the gateway returns **`429 Too Many Requests`** without forwarding the request to the backend service.

> [!question]- Q14: Compare `FeignClient` and `RestTemplate`. What are the limitations of `RestTemplate` and what has replaced it in modern Spring?
> **Answer:**
> - `FeignClient` is a declarative HTTP client where an annotated Java interface automatically generates the proxy and integrates with Eureka/load balancing.
> - `RestTemplate` is an imperative HTTP client that manually makes calls (`getForObject`).
> - **Limitations:** Both are blocking by default; `RestTemplate` ties up server threads and involves repetitive boilerplate.
> - **Evolution:** `RestTemplate` is **deprecated in Spring Framework 7**. Modern Spring applications should use **`RestClient`** for synchronous calls or **`WebClient`** for reactive (non-blocking) calls.

> [!question]- Q15: When should a system use Apache Kafka instead of RabbitMQ?
> **Answer:** Choose **Apache Kafka** when the application requires **very high throughput**, event persistence on disk, distributed partitioning, event streaming, real-time analytics, or long-term event retention where multiple independent Consumer Groups process historical and real-time logs. Choose **RabbitMQ** for traditional message queuing, complex AMQP routing, and simpler microservice task dispatching.

> [!question]- Q16: Why is Orchestration strongly preferred over Choreography for complex financial or order workflows that may fail midway?
> **Answer:** Because multi-step business transactions often require **compensating transactions (rollbacks)** if an intermediate step fails (e.g., refunding payment if inventory reservation fails). An **Orchestrator** maintains explicit state, monitors the entire workflow, and triggers compensations deterministically, whereas in decentralized Choreography, tracking rollback state across event cascades is complex and prone to errors.

> [!question]- Q17: Contrast Stateful and Stateless authentication. Why does Stateless authentication scale better in microservices?
> **Answer:**
> - In **Stateful authentication**, session state is stored in server memory/database, and the client only passes a `sessionID` cookie. Scaling requires sticky sessions or shared session databases.
> - In **Stateless authentication**, session identity and claims are encapsulated inside a digitally signed **JWT** held by the client (`Authorization: JWT`). Microservices verify the signature locally using the Auth Server's public key without calling a central session store, allowing services to scale horizontally without shared state.

> [!question]- Q18: Explain the mechanics of a CSRF attack and how a CSRF Synchronizer Token prevents it.
> **Answer:**
> - **Attack mechanics:** Because web browsers automatically attach stored session cookies to cross-site requests, an attacker can trick an authenticated victim into clicking a forged link/form (e.g., `POST /virement`) on a malicious site, executing unauthorized actions under the victim's credentials.
> - **Defense:** The server generates a unique, unpredictable **CSRF Synchronizer Token**, stores it in the server session, and embeds it as a hidden field in the legitimate HTML form. When the form is submitted, the server verifies that the submitted form token matches the session token. Cross-origin attacker scripts cannot read or guess this token, blocking the attack.

> [!question]- Q19: Name the three parts of a JWT (`xxx.yyy.zzz`) and explain how the signature is calculated with HMAC vs. RSA.
> **Answer:**
> The three parts are: (1) **Header** (algorithm & token type), (2) **Payload** (claims), (3) **Signature**.
> - **HMAC (Symmetric):** `HMACSHA256(base64Url(header) + "." + base64Url(payload), secretKey)` using a shared secret known by both signer and verifier.
> - **RSA (Asymmetric):** The Auth Server hashes `base64Url(header) + "." + base64Url(payload)` and encrypts the hash using its **Private Key**. Any service can verify the signature by decrypting it with the Auth Server's **Public Key** and comparing hashes.

> [!question]- Q20: Explain the difference between OAuth2 and OpenID Connect (OIDC), and describe the role of the Authorization Code in the Authorization-Code Flow.
> **Answer:**
> - **OAuth2 vs. OIDC:** OAuth2 is strictly an **authorization delegation** framework (granting access to resources). OpenID Connect (OIDC) is an **authentication/identity layer built on top of OAuth2**, introducing the **ID Token (JWT)** for user identity.
> - **Authorization Code role:** In the Authorization-Code Flow, the browser only ever receives a short-lived **ephemeral authorization code** during redirection. The backend Resource Server exchanges this code for the real tokens (**Access/ID Token**) over a direct, secure **back-channel** request to the Authorization Server, preventing sensitive tokens from being exposed in browser history or URLs.
