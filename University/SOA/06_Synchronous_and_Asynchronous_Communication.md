---
title: "06: Synchronous and Asynchronous Communication Patterns"
type: exam-note
course: SOA
module: Communication Patterns Between Services
status: to-study
confidence: low
source: Communication_Patterns_Between_Services_raw.md
source_section: "Sections 1–13 (Slides 1–13)"
tags:
  - exam-prep
  - soa
  - communication-patterns
  - kafka
  - rabbitmq
---

# 06: Synchronous and Asynchronous Communication Patterns

**Course:** SOA & Microservices Architecture  
**Overview:** This note covers service-to-service communication patterns: Synchronous vs. Asynchronous communication, Spring HTTP clients (`FeignClient`, `RestTemplate`, `RestClient`, `WebClient`), Request-Response vs. Fire-and-Forget and Publish/Subscribe, communication topologies, HTTP vs. Apache Kafka, JMS vs. RabbitMQ vs. Kafka, and decision flowcharts for hybrid architectures.

## Quick Navigation
- [[#1–2 Synchronous Communication]]
- [[#3 FeignClient: Declarative REST/HTTP]]
- [[#4 RestTemplate: Imperative REST/HTTP]]
- [[#5 Asynchronous Communication]]
- [[#6 Request-Response vs. Fire-and-Forget]]
- [[#7 Request/Response vs. Publish/Subscribe]]
- [[#8 Communication Topology Patterns]]
- [[#9 Technical Deep Dive: HTTP vs. Apache Kafka]]
- [[#10 JMS vs. RabbitMQ vs. Kafka]]
- [[#11–13 Decision Trees & Hybrid Architectures]]
- [[#Worked Examples]]
- [[#Active Recall Self-Quiz]]

---

## 1–2 Synchronous Communication

*(Slide 1: Communication styles chain services via **Request**, **Message**, and **Event**, providing decoupling/resilience, scalability/performance, and integration flexibility.)*

> [!info] Definition: Synchronous Communication
> The client **waits for the service's response** before continuing (the calling thread is blocked until the response arrives).
^def-sync-comm

- **Examples:** REST API over HTTP, gRPC calls.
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

---

## 3 FeignClient: Declarative REST/HTTP

> [!info] Definition: FeignClient
> A **declarative HTTP client** from Spring Cloud: an annotated Java interface describes the REST call, without manually building the request.
^def-feignclient

*Tags:* Java Interface · REST API · HTTP Proxy · Blocking by default.

**Cycle:** `Java method → Feign proxy → HTTP GET request → JSON response → Client object`.

```java
@FeignClient(name = "CLIENT-SERVICE")
public interface ClientClient {

    @GetMapping("/clients/{id}")
    Client getClient(@PathVariable Long id);
}
```

**Usage:** `clientClient.getClient(10)` — Feign generates the proxy and deserializes the JSON response.

| Advantages                          | Limits                                       |
| :---------------------------------- | :------------------------------------------- |
| Concise code, less boilerplate      | **Blocking by default**                      |
| Calls via interface and annotations | Depends on Spring Cloud                      |
| Eureka / LoadBalancer integration   | Not suited to the reactive **WebFlux** model |
| Centralized configuration           | Timeouts and errors must be configured       |

> [!tip] Key Takeaway & Best Practice
> FeignClient simplifies REST calls, but remains **blocking by default**. Always **define timeouts, handle errors, and avoid long call chains**.

---

## 4 RestTemplate: Imperative REST/HTTP

> [!info] Definition: RestTemplate
> Spring's **synchronous HTTP client** that allows a Java application to call a REST API and directly retrieve the response as an object.
^def-resttemplate

*Tags:* HTTP Client · REST · Blocking · Imperative.

**Cycle:** `Java call → blocking HTTP request → remote processing → response → thread resumes`.

```java
RestTemplate restTemplate = new RestTemplate();
Client client = restTemplate.getForObject(
    "http://localhost:8081/clients/{id}",
    Client.class, 10L);
// The thread waits for the HTTP response
```

`getForObject()` directly returns a `Client` object after the response is received.

| Advantages                         | Limits                                  |
| :--------------------------------- | :-------------------------------------- |
| Simple, easy-to-learn API          | Blocking calls: thread is tied up       |
| Direct REST calls (`GET`, `POST`…) | Manual handling of repetitive code      |
| Automatic JSON / object conversion | Less suited to high concurrency         |
| Suited to imperative applications  | **Deprecated since Spring Framework 7** |

> [!warning] Exam Trap / Edge Case: RestTemplate Deprecation & Alternatives
> **RestTemplate is deprecated since Spring Framework 7.** For new projects, Spring recommends:
> - **`RestClient`** for synchronous calls
> - **`WebClient`** for reactive (non-blocking) calls

---

## 5 Asynchronous Communication

*Tagline:* Decoupled. Event-driven. Scalable.

> [!info] Definition: Asynchronous Communication
> The caller **does not wait**; it sends a message/event and continues immediately (non-blocking).
^def-async-comm

- **Examples:** Event-driven systems, message queues (**Kafka**, **RabbitMQ**).
- **Characteristics:** Loose coupling, improves scalability and resilience, handles traffic spikes efficiently.
- **Use cases:** Event processing, notifications, background tasks (batch jobs).

```mermaid
sequenceDiagram
    participant C as Client
    participant EB as Event Bus
    participant C1 as Consumer 1
    participant C2 as Consumer 2
    C->>EB: Send Event / Message (no waiting)
    EB-->>C1: Forward Event
    C1-->>C2: Forward Event
```

---

## 6 Request-Response vs. Fire-and-Forget

- **Request-Response (Synchronous):** The caller is blocked waiting for a response.
- **Fire-and-Forget (Asynchronous):** The caller sends a message into an event queue without waiting for a direct response.

| Criterion       | Request-Response (Req-Resp) | Fire-and-Forget             |
| :-------------- | :-------------------------- | :-------------------------- |
| **Reliability** | Easier error handling       | Requires reliable messaging |
| **Complexity**  | Simpler to implement        | Requires more components    |
| **Latency**     | Higher (waiting)            | Lower, non-blocking         |

---

## 7 Request/Response vs. Publish/Subscribe

- **Request/Response Model:** Synchronous and blocking; sender waits for an immediate response; strong coupling between client and server. Ideal for direct interactions (e.g., web API calls, payments).
- **Publish/Subscribe Model (Pub/Sub):** Asynchronous and non-blocking; **Publisher** sends a message via a **Message Broker** (Topics / Events) without knowing the recipients (multiple **Subscribers**). Loose coupling. Ideal for decoupled systems and real-time flows (e.g., notifications, IoT ingestion).

---

## 8 Communication Topology Patterns

1. **Point-to-Point (Synchronous Direct):** Direct communication between two services (`Producer / Client ↔ Consumer / Service`). Ideal for simple real-time interactions.
2. **Publish-Subscribe (Event Bus):** `Event Producer → Event Bus → Consumer A, Consumer B` (broadcast). Ideal for scalability and loose coupling.
3. **Asynchronous via Broker (Brokered):** `Producer / Client → Message Broker → Consumer / Service`. Ideal for reliability and decoupling in distributed systems.

---

## 9 Technical Deep Dive: HTTP vs. Apache Kafka

| Feature         | HTTP (Synchronous Standard)                                  | Apache Kafka (Asynchronous Pub/Sub Engine)                                     |
| :-------------- | :----------------------------------------------------------- | :----------------------------------------------------------------------------- |
| **Model**       | Request/Response, **Stateless**, strict **point-to-point**   | **Pub/Sub**, Topics and **Consumer Groups**                                    |
| **Persistence** | Transient request/response                                   | **Persistent** (events stored on disk in a persistent log)                     |
| **Throughput**  | Limited by synchronous waiting                               | **High throughput**, handles large volumes                                     |
| **Use cases**   | Interactive web apps, simple REST APIs, immediate validation | Event-driven architectures, real-time data pipelines, large-scale integrations |

---

## 10 JMS vs. RabbitMQ vs. Kafka

> [!info] Definition: Messaging Solutions
> Messaging solutions enable communication between applications asynchronously or synchronously, decoupling producers from consumers.
^def-messaging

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

---

## 11–13 Decision Trees & Hybrid Architectures

**General Guidance:**
- **Synchronous:** Real-time, low-latency needs.
- **Asynchronous:** Scalability, decoupling, eventual consistency.
- **Hybrid Architectures (Ground Reality):** Most modern systems combine both — e.g., an e-commerce system uses **HTTP** to validate the cart (immediacy) and **Pub/Sub** to notify shipping (asynchronous).

### Communication Pattern Decision Flowchart (Slide 11)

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

### Immediate Feedback Decision Tree (Slide 12)

```mermaid
flowchart TD
    R{"Do you need immediate feedback?"}
    R -->|Yes| RR["Use Request/Response"]
    R -->|No| M{"Do you have many consumers?"}
    M -->|Yes| PS["Use Publish/Subscribe"]
    M -->|No| RR
```

---

## Worked Examples

> [!example]- Worked Example: Designing Hybrid Communication for an E-Commerce Checkout
> **Problem:** During checkout: (1) the user clicks "Pay Now" and needs immediate confirmation if their card is valid, (2) the Notification Service must send an email receipt, and (3) the Analytics Service and Inventory Service both need to react to the completed order. Choose the communication pattern and technology for each step.
>
> **Solution:**
> 1. **Card validation / Payment:** **Synchronous Request/Response** (REST/HTTP via `FeignClient` or `RestClient`) because the user needs immediate feedback and execution order is critical.
> 2. **Email receipt:** **Asynchronous Fire-and-Forget / Message Queue** (e.g., **RabbitMQ**) — non-blocking, easy API, reliable task queue.
> 3. **Order completed broadcast to Analytics & Inventory:** **Asynchronous Publish/Subscribe** (e.g., **Apache Kafka** or Event Bus) because multiple independent consumers react to the event without blocking checkout.

---

## Active Recall Self-Quiz

> [!question]- Q1: What is the key difference between `FeignClient` and `RestTemplate` in Spring, and what should new Spring projects use instead of `RestTemplate`?
> **Answer:** `FeignClient` is a **declarative** HTTP client (you write an annotated Java interface and Feign generates the proxy, integrating with Eureka/LoadBalancer), whereas `RestTemplate` is an **imperative** HTTP client where you invoke methods like `getForObject()` manually. Both are **blocking** by default. Since `RestTemplate` is deprecated in Spring Framework 7, new projects should use **`RestClient`** (synchronous) or **`WebClient`** (reactive).

> [!question]- Q2: When would you choose RabbitMQ over Apache Kafka (and vice versa)?
> **Answer:** Choose **RabbitMQ** for microservices task queues, simple APIs, and AMQP routing when message volume is moderate. Choose **Kafka** for high-throughput data streaming, persistent event logs on disk, real-time analytics, and Big Data pipelines where multiple Consumer Groups read at scale.

> [!question]- Q3: In the Slide 11 decision flowchart, if low latency IS required but strong coupling is NOT acceptable, what does the flowchart recommend?
> **Answer:** It checks whether **high reliability** is necessary: if **Yes**, use **Asynchronous with Message Queue**; if **No**, use **Asynchronous Event-Driven**.

> [!question]- Q4: Why do most real-world microservices systems use Hybrid Architectures instead of purely synchronous or purely asynchronous communication?
> **Answer:** Different interactions have different requirements: user-facing actions that need **immediate feedback** (like validating a cart or login) fit **synchronous HTTP Request/Response**, while background side effects and multi-consumer broadcasts (like shipping notifications or analytics) fit **asynchronous Pub/Sub** for decoupling and resilience.
