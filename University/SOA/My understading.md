
- microservice definition:  is a small, independently deployable service that performs a specific business function and communicates over a network.
- the difference between monolith microservice is  that monotlith is a single application application that does everything inside it (harder to test and maintain)  meanwhile microservices are small easy to deploy and test indepdent applications that work together
- charateristics of microservices:
	- deployed indepdently of others
	- loosely depdendent and highly connected
	- organized around real world objects, like shipping, users,,,etc instead of technological concepts like UI or DB
	- resilient and evolutif, can evolve on their own without having to change other services
	- communicate with each other using protocols like https and rest
- ![[image-486.png]]
- modular monolith:is a well-structured monolithic application built with clearly defined internal code modules (e.g., Inventory module, Orders module, Payment module), but compiled and **deployed as a single unit**
	- convenience: easier to maintain without the spagethi code
	- inconvenience: still deployed as a single unit
	- ![[image-487.png]]
- ### Service-Oriented Architecture (SOA)
- Designed for **enterprise-wide integration**.
- Often uses heavy protocols such as **SOAP/XML**.
- Generally involves **centralized governance** and service management.
- Services are **larger and more coarsely grained**.
- An **Enterprise Service Bus (ESB)** is generally used for orchestration.

### Microservices Compared with SOA
- Designed for **modularity and speed at the application level**.
- Use lightweight protocols such as **REST, gRPC, or message queues**.
- Favor **decentralized governance** and team autonomy.
- Services are **smaller** and focused on specific business capabilities.
- Favor **smart endpoints and simple communication channels**, avoiding ESBs.

> [!warning] Exam Trap / Edge Case: ESB vs. Smart Endpoints
> SOA typically relies on an **Enterprise Service Bus (ESB)** with centralized governance and coarse-grained services, whereas Microservices avoid ESBs in favor of **smart endpoints and dumb/simple pipes** (lightweight protocols) with decentralized governance and fine granularity.

![[image-488.png]]

![[image-489.png]]

**Advantages**

- **Scalability:** Services can be scaled individually, making it easier to handle increased traffic and demand on specific components.
- **Deployability:** Services can be deployed independently, reducing downtime and enabling frequent production releases.
- **Team autonomy:** Teams own specific services and work independently with minimal coordination, promoting faster development cycles.
- **Failure isolation:** The failure of one service does not bring the entire system down, improving reliability and availability.

*Four core themes:* Independent deployment · Technology freedom · Resilience by design · Built to evolve.

**Disadvanages**

**Complexity:** Additional complexity in architecture, management, and development due to the increased number of components.
2. **Distributed Data:** Managing data consistency across multiple services becomes harder with decentralized data storage.
3. **Observability:** Tracking performance and health requires advanced monitoring and observability tools.
4. **Operational Overhead:** Managing deployments, versioning, and service discovery (see [[04_Service_Discovery_in_Distributed_Systems|04: Service Discovery]]) requires robust DevOps practices.

**when to use microservices**

1. **Large and complex applications:** Application spans multiple domains and requires frequent updates.
2. **Fast-growing teams:** Scaling development across multiple teams by letting each team own and deploy its services.
3. **Scalability needs:** Specific components must scale independently based on demand.

![[image-490.png]]

**when NOT to use microservices**

1. **Small applications:** Few features and low complexity — a monolithic approach is more efficient and cost-effective.
2. **Tight deadlines:** Microservices require careful planning and take longer, making them unsuitable for short deadlines.
3. **Limited resources:** Requires distributed-systems expertise and a dedicated DevOps team, which may not be feasible for small teams.


![[image-491.png]]

![[image-492.png]]

**why the mindset is needed for microservices**

1. **Change of perspective:** Microservices are not only a technical choice — they require rethinking how teams are organized and operate.
2. **Impact of mindset:** Mindset influences **boundaries**, **responsibility**, **communication**, and **delivery speed**.

![[image-493.png]]

![[image-494.png]]

**Services boundaries(frontiers)**

- Services should align with **business domains** (Domain-Driven Design, DDD — **Bounded Contexts**; see [[03_Functional_Design_SRP_and_DDD|03: SRP & DDD]]).
- Avoid separation based on **technical layers** (e.g., a "user service" does not simply mean "all user-related things" without clarity).
- **Independent services = independent teams.**

![[image-495.png]]

Teams must be:
- **Cross-functional** (Dev, QA, Ops, Product)
- **Responsible for the full lifecycle** (`build → run`)
- **Able to deploy independently**

**Advantages:**
- Faster cycles
- Less coordination
- True ownership

![[image-496.png]]

**deployement with devops**

**Core Idea:** Build and run software as a single responsibility.

- **"You build it, you run it":** Teams handle deployment, monitoring, and scaling.
- **Automation and tools become essential.**
- **Cultural change:** Move from *"hand it to the next team without feedback"* to **ownership**.

**Main Benefits:**
- Faster delivery
- Increased reliability
- Better scalability
- Empowered teams

```mermaid
flowchart LR
    Plan --> Code --> Build --> Test --> Publish --> Deploy --> Operate --> Monitor --> Plan
```

**CI CD cycle**

- **Continuous Integration (CI)** and **Continuous Delivery (CD)** pipelines are essential in microservices.
- Enable **fast, safe, and independent deployments**.
- Support **experimentation, rollback, and version control**.

| Property | Description |
| :--- | :--- |
| **Fast** | Faster delivery of value |
| **Safe** | Automated tests and quality checks |
| **Independent** | Teams that deploy with confidence |
| **Resilient** | Easy rollback and canary deployments |

![[image-497.png]]


**ownership and accountability**

he right ownership model keeps teams focused, systems healthy, and delivery predictable.

**Teams should own:**

| Ownership Area | What It Covers |
| :--- | :--- |
| **Deployment pipelines** | Automate, publish, and manage deployments. |
| **Infrastructure definitions** | IaC (Infrastructure as Code), containers, etc. for consistent environments. |
| **Monitoring and alerting** | Ensure availability, performance, and rapid problem detection. |

**Resulting Benefits:**
- Faster delivery
- More reliable systems
- Increased accountability
- Better performance

> [!abstract] Key Point
> Give teams ownership where they have the right context and expertise. This strengthens accountability, speeds up delivery, and improves reliability.

**Why services discovery is important**

In dynamic environments such as microservices and containers (e.g., Kubernetes), services are created, stopped, or scaled according to need. **Hard-coding IPs/ports is brittle** — services must find other services reliably.

**Core Ideas:** Dynamic service location · Resilience and scalability · Decouples clients from instances · Enables greater agility.

| Benefit                   | Explanation                                                |
| :------------------------ | :--------------------------------------------------------- |
| **Location transparency** | Services do not need to know where the others are located. |
| **Dynamic scaling**       | New instances are discovered automatically.                |
| **Fault tolerance**       | Traffic is routed to healthy, available instances.         |

![[image-498.png]]

**traditional vs new approach**

- **Traditional approach (Before: Monolith):** Static configuration files, hard-coded IPs, rigid coupling, hard to modify and evolve.
- **Discovery-based (After: Microservices):** Services register themselves; others query a registry to discover and communicate.
- **Key advantages:** Loose coupling · Resilience · Scalability · Agility and flexibility.

![[image-499.png]]

**components required to discover services**

A **Service Registry** is a central database of the available (and healthy) service instances and their network locations (IP/port).


- **Service provider:** Registers itself in the registry.
- **Service consumer:** Looks up the target service in the registry.
- **Health checks:** The registry keeps only healthy services (via heartbeat signals).

![[image-500.png]]

**Client side discovery**

> [!info] Definition: Client-Side Service Discovery
> The **client** queries the service registry directly to retrieve available instances and **decides** which instance to call (**client-side load balancing**).
>
> *"The client is smart. It discovers, decides and connects."*
^def-client-side-discovery

- **Example tools:** Netflix Eureka (Spring Cloud clients), DNS-based discovery.
- **Advantages:**
  - Simpler infrastructure, avoids an extra network hop
  - Direct control over load balancing
- **Disadvantages:**
  - Clients must know the registry logic
  - Updating every client is tedious (especially across polyglot stacks)

![[image-501.png]]

**Server side discovery**


> [!info] Definition: Server-Side Service Discovery
> The client calls a **Load Balancer or API Gateway**, which queries the service registry and forwards the request to a healthy instance.
^def-server-side-discovery

**How It Works:**
1. The client calls a load balancer or [[05_API_Gateway_and_Edge_Services|API Gateway]], not the service directly.
2. The LB/Gateway queries the registry and forwards the request.

- **Advantages:**
  - Clients stay simple
  - Centralized control of routing & retries (plus policy/security enforcement and observability)
- **Disadvantages:**
  - Extra network hop
  - The load balancer is a new dependency

![[image-502.png]]

### 1. Responsibility and Registry Lookup

* **Client-side discovery:** The client itself contacts the Service Registry (such as Netflix Eureka or Consul) to retrieve the network locations (IP and port) of all healthy target instances [Client-side](https://www.alphaxiv.org/abs/306200af-2330-4c71-ad0c-3115a14ddcd4v1?page=3). The client decides which specific instance to call. If an API Gateway is in the loop (for example, as an edge router or proxy), the client has already chosen or looked up the target instance or routes through it knowing the destination logic [Client-side details](https://www.alphaxiv.org/abs/306200af-2330-4c71-ad0c-3115a14ddcd4v1?page=4).
* **Server-side discovery:** The client does not know or care about the service registry. The client sends a generic request targeting a logical service name to an intermediary component—the load balancer or API Gateway (such as AWS ELB, NGINX, or HAProxy) [Server-side](https://www.alphaxiv.org/abs/306200af-2330-4c71-ad0c-3115a14ddcd4v1?page=4). It is this gateway/load balancer that queries the registry, resolves healthy target instances, and forwards the traffic [Server-side routing](https://www.alphaxiv.org/abs/306200af-2330-4c71-ad0c-3115a14ddcd4v1?page=4).

### 2. Load Balancing

* **Client-side:** Load balancing is distributed and executed directly inside the client application using a local load-balancing library (for example, Spring Cloud LoadBalancer or Netflix Ribbon) [Client LB](https://www.alphaxiv.org/abs/306200af-2330-4c71-ad0c-3115a14ddcd4v1?page=4).
* **Server-side:** Load balancing is centralized at the API Gateway or dedicated load balancer [Server LB](https://www.alphaxiv.org/abs/306200af-2330-4c71-ad0c-3115a14ddcd4v1?page=4).

### 3. Client Complexity vs. Infrastructure Coupling

* **Client-side:** Clients are "smart." Because discovery and load balancing code live inside the client, developers must implement and maintain discovery client libraries across every programming language and framework used across teams [Inconvénients client](https://www.alphaxiv.org/abs/306200af-2330-4c71-ad0c-3115a14ddcd4v1?page=3). However, it gives the client finer-grained control and can eliminate an extra network hop in direct service-to-service topologies [Avantages client](https://www.alphaxiv.org/abs/306200af-2330-4c71-ad0c-3115a14ddcd4v1?page=3).
* **Server-side:** Clients remain "dumb" and lightweight [Clients simples](https://www.alphaxiv.org/abs/306200af-2330-4c71-ad0c-3115a14ddcd4v1?page=4). They make standard HTTP/gRPC calls to a static endpoint or gateway without running custom registry SDKs. In exchange, the architecture introduces a centralized dependency and an additional network hop through the gateway or proxy layer [Inconvénients serveur](https://www.alphaxiv.org/abs/306200af-2330-4c71-ad0c-3115a14ddcd4v1?page=4).

### Summary Comparison

| Dimension                       | Client-Side Discovery                                                                                                               | Server-Side Discovery                                                                                                                      |
| :------------------------------ | :---------------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------- |
| **Who queries the registry?**   | The calling client [Client query](https://www.alphaxiv.org/abs/306200af-2330-4c71-ad0c-3115a14ddcd4v1?page=3)                       | The API Gateway / Load Balancer [Gateway query](https://www.alphaxiv.org/abs/306200af-2330-4c71-ad0c-3115a14ddcd4v1?page=4)                |
| **Where load balancing occurs** | Inside the client process [Client LB](https://www.alphaxiv.org/abs/306200af-2330-4c71-ad0c-3115a14ddcd4v1?page=4)                   | Centralized on the gateway / proxy [Server LB](https://www.alphaxiv.org/abs/306200af-2330-4c71-ad0c-3115a14ddcd4v1?page=4)                 |
| **Client complexity**           | Higher (needs registry SDK & logic) [Client complexity](https://www.alphaxiv.org/abs/306200af-2330-4c71-ad0c-3115a14ddcd4v1?page=4) | Lower (standard calls to a single address) [Server simplicity](https://www.alphaxiv.org/abs/306200af-2330-4c71-ad0c-3115a14ddcd4v1?page=4) |
| **Representative tools**        | Netflix Eureka, Consul Client SDKs [Client tools](https://www.alphaxiv.org/abs/306200af-2330-4c71-ad0c-3115a14ddcd4v1?page=6)       | AWS ELB, NGINX, HAProxy [Server tools](https://www.alphaxiv.org/abs/306200af-2330-4c71-ad0c-3115a14ddcd4v1?page=6)                         |
> [!warning] Exam Trap / Edge Case: Who Queries the Registry?
> In **both** patterns, services still register with the Service Registry. The **only** architectural difference is **who queries the registry and chooses the instance**: the **Client** (Client-Side) vs. the **Load Balancer / API Gateway** (Server-Side).

![[image-503.png]]

![[image-504.png]]

```mermaid
sequenceDiagram
    participant B1 as Service B (Instance 1)
    participant Reg as Service Registry
    participant GW as API Gateway
    participant B2 as Service B (Instance 2)

    B1->>Reg: Register + Heartbeat
    Reg-->>B1: ACK
    Note over B1,Reg: Health check fails on B1 -> marked Unhealthy & removed
    GW->>Reg: Request for Service B
    Reg-->>GW: Returns only healthy instances (B2 only)
    GW->>B2: Forward request
```

**DNS based discovery**

- Uses **standard DNS records**; often used in containerized environments.
- **Kubernetes** uses DNS-based service discovery via **kube-dns** or **CoreDNS** (e.g., `service-b.default.svc.cluster.local`).
- **How it works:** Client queries DNS for a service name → DNS returns IP addresses → Client calls the service via the API Gateway.

**Commonly Used With:**

| Environment | Detail |
| :--- | :--- |
| Kubernetes | `kube-dns` / `CoreDNS` |
| Docker | Swarm |
| Cloud-native environments | Managed cloud DNS |

- **Advantage:** Works with standard libraries / no extra code for discovery.
- **Disadvantage:** Limited TTL control / no health-check integration (unless extended).

![[image-505.png]]

**choosing which approach**

**Decision Factors:** Environment (cloud, on-premises) · Programming language and stack · Operational additional load.

### Decision Tree (Slide 11)

```mermaid
flowchart TD
    Q1{"Do you control all the clients?"}
    Q1 -->|No| S1["Use Server-Side Discovery"]
    Q1 -->|Yes| Q2{"Do you need centralized control of routing?"}
    Q2 -->|Yes| S1
    Q2 -->|No| C1["Use Client-Side Discovery"]
```

| Question | Answer | Result |
| :--- | :--- | :--- |
| Do you control all the clients? | No | Use server-side discovery |
| Do you control all the clients? | Yes → next question | — |
| Do you need centralized control of routing? | Yes | Use server-side discovery |
| Do you need centralized control of routing? | No | Use client-side discovery |
**tools for discovery**

| Category | Tools |
| :--- | :--- |
| **1. Client-side discovery** | Netflix Eureka / Consul |
| **2. Server-side discovery** | AWS ELB / NGINX, HAProxy |
| **3. DNS-based discovery** | CoreDNS (Kubernetes) / AWS Route 53 |
| **4. Note on Kubernetes** | Uses DNS-based discovery internally / automatic registration and routing of services |

![[image-506.png]]

**defnition of api gateway**

> [!info] Definition: API Gateway
> An **API Gateway** is a **single entry point** for client requests to multiple backend services. It handles **cross-cutting concerns** (routing, authentication, rate limiting, protocol translation) and offloads them from backend microservices.

**Why Use an API Gateway?**
- Centralized Security & Policy Enforcement
- Better Performance & Scalability
- Observability & Monitoring
- Simplifies Client Integrations

![[image-507.png]]

**roles of an api gateway**

1. **Routing:** Directs incoming requests to appropriate backend services (often combined with [[04_Service_Discovery_in_Distributed_Systems|04: Service Discovery]]).
2. **Rate Limiting:** Controls request traffic to prevent abuse and overload.
3. **Authentication & Authorization:** Validates user identity and access rights (see [[08_Web_Security_Auth_Models_and_JWT|08: Auth Models & JWT]]).
4. **Protocol Translation:** Converts requests/responses between formats (e.g., HTTP to gRPC).
5. **Caching:** Improves performance by caching frequent responses.

![[image-508.png]]

**difference between BFF and gateway**

| Aspect          | Single API Gateway                        | Backend-for-Frontend (BFF)                                                           |
| :-------------- | :---------------------------------------- | :----------------------------------------------------------------------------------- |
| **Structure**   | **Single gateway** for all clients        | **Client-specific** backend layers tailored for UI needs (e.g., mobile BFF, web BFF) |
| **Focus**       | Generic cross-cutting concerns            | Tailored APIs optimizing client performance and UX                                   |
| **When to use** | Simplicity and common cross-cutting needs | Clients have unique requirements and need optimized experiences                      |

![[image-509.png]]

**anti patterns**


| # | Anti-Pattern | Description | Impact |
| :--- | :--- | :--- | :--- |
| **01** | **Gateway as a Monolith** | Adding too much **business logic** in the gateway, making it complex and hard to maintain. | Tight coupling, slower releases, and harder debugging. |
| **02** | **Overloaded Gateway** | Gateway becomes a **bottleneck** due to too many responsibilities. | Performance degradation and **single point of failure (SPOF)**. |
| **03** | **Ignoring Security** | Gateway lacks proper authentication/authorization, exposing backend risks. | Unauthorized access, data leaks, and compliance violations. |
| **04** | **Poor Scalability** | Gateway is not designed to scale with traffic demand. | High latency, request failures, and poor user experience. |

**workflow of gateway**

```mermaid
sequenceDiagram
    participant C as Client
    participant GW as API Gateway
    participant Auth as Auth Service
    participant RL as Rate Limiter
    participant BE as Backend Service

    C->>GW: Request /api/resource
    GW->>Auth: Validate Token
    alt Auth Failed
        Auth-->>GW: Invalid
        GW-->>C: 401 Unauthorized
    else Auth Success (Valid)
        Auth-->>GW: Valid
        GW->>RL: Check quota
        alt Rate Limit Exceeded
            RL-->>GW: Blocked
            GW-->>C: 429 Too Many Requests
        else Within Limit
            RL-->>GW: Allowed
            GW->>BE: Forward request
            BE-->>GW: Response
            GW-->>C: Response
        end
    end
```

**benefits of using api gateway**

**Benefits of API Gateway & Edge Services:**
1. Centralized control over API traffic.
2. Improved security and compliance.
3. Simplifies client applications by offloading common logic.
4. Enables protocol and data transformation.
5. Facilitates monitoring and analytics at the edge.

**Synchrone and asynchrone communication**

> [!info] Definition: Synchronous Communication
> The client **waits for the service's response** before continuing (the calling thread is blocked until the response arrives).

 **Examples:** REST API over HTTP, gRPC calls.
- **Characteristics:** Strong coupling, simple logic that is easy to understand, can introduce latency.
- **Use cases:** Real-time requests, simple request-response-based workflows.
- **Four properties (Slide 2):** Direct and simple · Strong coupling · Potential latency · Predictable.

```mermaid
sequenceDiagram
    participant Client
    participant Service
    Client->>Service: Request
    Note over Client: Blocked until service responds
    Service-->>Client: Response
```

**Feign client**

> [!info] Definition: FeignClient
> A **declarative HTTP client** from Spring Cloud: an annotated Java interface describes the REST call, without manually building the request.

![[image-510.png]]

| Advantages                          | Limits                                       |
| :---------------------------------- | :------------------------------------------- |
| Concise code, less boilerplate      | **Blocking by default**                      |
| Calls via interface and annotations | Depends on Spring Cloud                      |
| Eureka / LoadBalancer integration   | Not suited to the reactive **WebFlux** model |
| Centralized configuration           | Timeouts and errors must be configured       |
**Rest template**

> [!info] Definition: RestTemplate
> Spring's **synchronous HTTP client** that allows a Java application to call a REST API and directly retrieve the response as an object.

![[image-511.png]]

| Advantages                         | Limits                                  |
| :--------------------------------- | :-------------------------------------- |
| Simple, easy-to-learn API          | Blocking calls: thread is tied up       |
| Direct REST calls (`GET`, `POST`…) | Manual handling of repetitive code      |
| Automatic JSON / object conversion | Less suited to high concurrency         |
| Suited to imperative applications  | **Deprecated since Spring Framework 7** |

In contrast, **FeignClient** and **RestTemplate** are client-side tools used to consume a REST API:

- The **REST API** is the service provider (e.g., exposing `GET /clients/10`).
- **RestTemplate** and **FeignClient** act as HTTP consumers inside another service (such as `Commande-Service`), translating native Java method invocations into outbound HTTP requests over the network, sending them to the REST API, and automatically deserializing the returned JSON payload back into strongly typed Java domain objects

**asynchrone communication**

> [!info] Definition: Asynchronous Communication
> The caller **does not wait**; it sends a message/event and continues immediately (non-blocking).

- **Examples:** Event-driven systems, message queues (**Kafka**, **RabbitMQ**).
- **Characteristics:** Loose coupling, improves scalability and resilience, handles traffic spikes efficiently.
- **Use cases:** Event processing, notifications, background tasks (batch jobs).

![[image-512.png]]

**difference between syncrhone and asychrone**

- **Request-Response (Synchronous):** The caller is blocked waiting for a response.
- **Fire-and-Forget (Asynchronous):** The caller sends a message into an event queue without waiting for a direct response.

![[image-513.png]]

| Criterion       | Request-Response (Req-Resp) | Fire-and-Forget             |
| :-------------- | :-------------------------- | :-------------------------- |
| **Reliability** | Easier error handling       | Requires reliable messaging |
| **Complexity**  | Simpler to implement        | Requires more components    |
| **Latency**     | Higher (waiting)            | Lower, non-blocking         |

**request and response vs publish and subscribe**

![[image-514.png]]

**Request/Response Model:** Synchronous and blocking; sender waits for an immediate response; strong coupling between client and server. Ideal for direct interactions (e.g., web API calls, payments).
- **Publish/Subscribe Model (Pub/Sub):** Asynchronous and non-blocking; **Publisher** sends a message via a **Message Broker** (Topics / Events) without knowing the recipients (multiple **Subscribers**). Loose coupling. Ideal for decoupled systems and real-time flows (e.g., notifications, IoT ingestion).

**Communication patterns**

1. **Point-to-Point (Synchronous Direct):** Direct communication between two services (`Producer / Client ↔ Consumer / Service`). Ideal for simple real-time interactions.
2. **Publish-Subscribe (Event Bus):** `Event Producer → Event Bus → Consumer A, Consumer B` (broadcast). Ideal for scalability and loose coupling.
3. **Asynchronous via Broker (Brokered):** `Producer / Client → Message Broker → Consumer / Service`. Ideal for reliability and decoupling in distributed systems.

![[image-515.png]]

**http vs kafka**

| Feature         | HTTP (Synchronous Standard)                                  | Apache Kafka (Asynchronous Pub/Sub Engine)                                     |
| :-------------- | :----------------------------------------------------------- | :----------------------------------------------------------------------------- |
| **Model**       | Request/Response, **Stateless**, strict **point-to-point**   | **Pub/Sub**, Topics and **Consumer Groups**                                    |
| **Persistence** | Transient request/response                                   | **Persistent** (events stored on disk in a persistent log)                     |
| **Throughput**  | Limited by synchronous waiting                               | **High throughput**, handles large volumes                                     |
| **Use cases**   | Interactive web apps, simple REST APIs, immediate validation | Event-driven architectures, real-time data pipelines, large-scale integrations |

![[image-516.png]]

**RabbitMQ vs kafka vs jms**

> [!info] Definition: Messaging Solutions
> Messaging solutions enable communication between applications asynchronously or synchronously, decoupling producers from consumers.

| Criterion                     | JMS (Java Message Service)                                         | RabbitMQ                                           | Kafka                                                           |
| :---------------------------- | :----------------------------------------------------------------- | :------------------------------------------------- | :-------------------------------------------------------------- |
| **Messaging model**           | Point-to-point and publish/subscribe (depending on implementation) | Point-to-point and publish/subscribe (exchanges)   | Pub/Sub (distributed logs) with partitions                      |
| **Message type**              | Java messages (`ObjectMessage`, `TextMessage`, etc.)               | Text messages (AMQP)                               | Binary messages (format-independent)                            |
| **Performance / Scalability** | Good performance (but less scalable)                               | Very good performance and horizontal scalability   | Very high performance (handles large volumes, high throughput)  |
| **Reliability**               | High (transactions, ACK)                                           | High (ACK, replication, quorum)                    | Very high (replication, partitions, recovery after failure)     |
| **Ecosystem / Integration**   | Broad (Java EE, Spring, enterprise apps)                           | Broad (AMQP, many clients, plugins)                | Very broad (Kafka Connect, Streams, Big Data ecosystem)         |
| **Ease of use**               | Medium (Java implementations, more complex)                        | Easy (simple API, many tools)                      | More complex (partition and offset concepts)                    |
| **Typical use cases**         | Java EE apps, enterprise integration, transactions                 | Microservices, real-time apps, queues, async tasks | Data streaming, real-time processing, logs, analytics, Big Data |
**Summary Guidance:**
- **JMS:** Java standard, reliable, ideal for enterprise Java integration.
- **RabbitMQ:** Simple, flexible, performant — perfect for general microservices queues/tasks.
- **Kafka:** The choice for high-volume data streaming, logs, and real-time analytics.

```mermaid
flowchart TD
    Start["Choose communication pattern"] --> Q1{"Is low latency required?"}
    Q1 -->|No| A1["Use Asynchronous Event-Driven"]
    Q1 -->|Yes| Q2{"Is strong coupling acceptable?"}
    Q2 -->|Yes| S1["Use Synchronous Communication (REST, gRPC)"]
    Q2 -->|No| Q3{"Is high reliability necessary?"}
    Q3 -->|Yes| A2["Use Asynchronous with Message Queue"]
    Q3 -->|No| A1
```

```mermaid
flowchart TD
    R{"Do you need immediate feedback?"}
    R -->|Yes| RR["Use Request/Response"]
    R -->|No| M{"Do you have many consumers?"}
    M -->|Yes| PS["Use Publish/Subscribe"]
    M -->|No| RR
```

**challenge of coordination**

In a distributed system, accomplishing an overall business task requires the collaboration of multiple microservices (e.g., `User places order → Payment processing → Stock update → Shipment`).

**The Central Question:** How do we coordinate this distributed execution in the face of potential failures while guaranteeing data consistency?

**The Two Schools of Thought:**
1. **Choreography** (Decentralized)
2. **Orchestration** (Centralized)

![[image-517.png]]

**choreography**

> [!info] Definition: Choreography
> An **event-driven coordination model without a central controller**. Each service listens for relevant events, reacts, and emits its own events (typically over a Pub/Sub broker such as Kafka or RabbitMQ — see [[06_Synchronous_and_Asynchronous_Communication|06: Sync & Async Communication]]).

| Advantages (+)                                         | Disadvantages (−)                                          |
| :----------------------------------------------------- | :--------------------------------------------------------- |
| Highly scalable                                        | **Debugging complexity** (hard to follow the overall flow) |
| Fully decoupled services (easy to add a new component) | Risk of **event storms** (*Event Storms*)                  |

![[image-518.png]]

**ochestration**

> [!info] Definition: Orchestration
> A **central Orchestrator service** drives the entire workflow. It makes decisions, calls the sub-services synchronously or asynchronously, and handles the responses.

**The Principle:** Services act **only when they receive an explicit instruction**.

![[image-519.png]]

| Advantages (+)                                                            | Disadvantages (−)                                            |
| :------------------------------------------------------------------------ | :----------------------------------------------------------- |
| Perfect visibility of the business flow                                   | **Strong coupling** with the orchestrator                    |
| Simplified debugging                                                      | Orchestrator can become a **Single Point of Failure (SPOF)** |
| Easy management of complex transactions and **compensations (rollbacks)** | Potential **bottleneck** limiting scaling                    |

> [!warning] Exam Trap / Edge Case: Compensating Transactions (Rollbacks)
> **Wrong intuition:** "Choreography is always better in microservices because it is more decoupled."  
> **Correct fact:** When a multi-step business workflow is complex and requires **compensating transactions (rollback)** on failure (e.g., refunding payment if inventory reservation fails), **Orchestration** is strongly favored because a central coordinator can track state and trigger compensations cleanly.

![[image-520.png]]

### Favor Orchestration When:
- The need for **central control and supervision (monitorability)** is absolute.
- Flows are **very complex** and require **compensating transactions (rollback)** in case of error.

### Favor Choreography When:
- You are looking for **maximum flexibility and scalability**.
- Flows are **simple or purely reactive**.
- **Different development teams** manage the services in total independence.

![[image-522.png]]


