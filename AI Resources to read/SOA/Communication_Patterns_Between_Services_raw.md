# Communication Patterns Between Services

**Source:** attached course PDF (filename not provided), 18 slides (pp. 1–18). Original language: French; translated to English.

---

## 1. Cover Slide: Communication Patterns Between Services

*(Slide 1)*

**Title:** Communication Patterns Between Services
**Subtitle:** Architectural building blocks and integration

> **[Diagram / Visual — (Slide 1)]:** Four rounded white cards arranged left to right, each containing an icon, connected by dashed arrows with a labeled circular icon on each arrow. Card 1: "Service A" (teal-blue cube). Arrow 1 (two-way arrows icon) labeled "Request" leads to Card 2: "Service B" (blue cube). Arrow 2 (envelope icon) labeled "Message" leads to Card 3: "Service C" (purple cube). Arrow 3 (broadcast/signal icon) labeled "Event" leads to Card 4: "Service D" (green database cylinder icon). The flow shows three communication styles chaining services: request, message, event. Below, a rounded banner lists four benefits: (1) Multiple patterns for different needs; (2) Decoupling and resilience; (3) Scalability and performance; (4) Better integration and flexibility.

---

## 2. Synchronous Communication

*(Slide 2)*

### 2.1 Definition, Examples, Characteristics and Use Cases

> **Definition — Synchronous Communication:** The client waits for the service's response before continuing.

- **Examples:** REST API over HTTP, gRPC calls.
- **Characteristics:** Strong coupling, simple logic that is easy to understand, can introduce latency.
- **Use cases:** Real-time requests, simple request-response-based workflows.

### 2.2 Request-Response Sequence and Key Properties

> **[Diagram / Visual — (Slide 2)]:** A sequence diagram with two participants: "Client" (left, blue box with person icon) and "Service" (right, green box with server icon), each with a vertical lifeline. A solid blue arrow from Client to Service is labeled "Request". A dashed green arrow from Service back to Client is labeled "Response". Beneath the diagram, a blue banner with a clock icon reads: "The client is blocked until the service responds. Simple. Predictable. Direct."

Four summary badges at the bottom of the slide:

- Direct and simple
- Strong coupling
- Potential latency
- Predictable

---

## 3. FeignClient: Declarative REST/HTTP Communication

*(Slide 3)*

### 3.1 FeignClient Definition

> **Definition — FeignClient:** A declarative HTTP client from Spring Cloud: an annotated Java interface describes the REST call, without manually building the request.

Tags: Java Interface · REST API · HTTP Proxy · Blocking by default

### 3.2 FeignClient Advantages and Limits

**Advantages**

- Concise code, less boilerplate
- Calls via interface and annotations
- Eureka / LoadBalancer integration
- Centralized configuration

**Limits**

- Blocking by default
- Depends on Spring Cloud
- Not suited to the reactive WebFlux model
- Timeouts and errors must be configured

### 3.3 FeignClient Example: Commande-Service Retrieves a Client

> **[Diagram / Visual — (Slide 3)]:** A left-to-right flow of three boxes. "Commande-Service" (caption: `clientClient.getClient(10)`) connects via a teal line labeled "call" to "FeignClient" (caption: "HTTP Proxy"), which connects via an orange line labeled "HTTP" to "Client-Service" (caption: `GET /clients/10`). To the right is the note "JSON → Client object". Caption below: "Cycle: Java method → Feign proxy → HTTP GET request → JSON response → Client object".

**Interface**

```java
@FeignClient(name = "CLIENT-SERVICE")
public interface ClientClient {

    @GetMapping("/clients/{id}")
    Client getClient(@PathVariable Long id);
}
```

**Usage:** `clientClient.getClient(10)` • Feign generates the proxy and deserializes the response.

### 3.4 FeignClient Key Takeaway and Best Practice

> **Key Takeaway:** FeignClient simplifies REST calls, but remains blocking by default.

> **Best Practice:** Define timeouts, handle errors, and avoid long call chains.

---

## 4. RestTemplate: Synchronous REST/HTTP Communication

*(Slide 4)*

### 4.1 RestTemplate Definition

> **Definition — RestTemplate:** Spring's synchronous HTTP client that allows a Java application to call a REST API and directly retrieve the response as an object.

Tags: HTTP Client · REST · Blocking · Imperative

### 4.2 RestTemplate Advantages and Limits

**Advantages**

- Simple, easy-to-learn API
- Direct REST calls (GET, POST…)
- Automatic JSON / object conversion
- Suited to imperative applications

**Limits**

- Blocking calls: thread is tied up
- Manual handling of repetitive code
- Less suited to high concurrency
- Deprecated since Spring Framework 7

### 4.3 RestTemplate Example: Commande-Service Queries Client-Service

> **[Diagram / Visual — (Slide 4)]:** A left-to-right flow of three boxes. "Commande-Service" (caption: `restTemplate.getForObject()`) connects via a teal line labeled "call" to "RestTemplate" (caption: `GET /clients/10`), which connects via an orange line labeled "HTTP" to "Client-Service" (caption: "JSON response"). To the right is the note "JSON → Client object". Labels near the arrows: "HTTP call". Caption below: "Cycle: Java call → blocking HTTP request → remote processing → response → thread resumes".

**Java call**

```java
RestTemplate restTemplate = new RestTemplate();
Client client = restTemplate.getForObject(
    "http://localhost:8081/clients/{id}",
    Client.class, 10L);
// The thread waits for the HTTP response
```

`getForObject()` directly returns a `Client` object after the response is received.

### 4.4 RestTemplate Key Takeaway and Spring Evolution

> **Key Takeaway:** RestTemplate is simple, but every call is blocking.

> **Spring Evolution:** For new projects: RestClient (synchronous) or WebClient (reactive).

---

## 5. Asynchronous Communication

*(Slide 5)*

**Tagline:** Decoupled. Event-driven. Scalable.

### 5.1 Definition, Examples, Characteristics and Use Cases

> **Definition — Asynchronous Communication:** The caller does not wait; it sends a message/event and continues immediately.

- **Examples:** Event-driven systems, message queues (Kafka, RabbitMQ).
- **Characteristics:** Loose coupling, improves scalability and resilience.
- **Use cases:** Event processing, notifications, background tasks (batch jobs).

### 5.2 Asynchronous Event Flow and Key Properties

> **[Diagram / Visual — (Slide 5)]:** A sequence diagram with four participants, each shown at top and bottom: "Client" (blue), "Event Bus" (green), "Consumer 1" (purple), "Consumer 2" (purple). A solid blue arrow from Client to Event Bus is labeled "Send Event / Message". A yellow note beside it reads "No waiting for a response". A dashed green arrow from Event Bus to Consumer 1 is labeled "Forward Event", followed by another dashed green arrow from Consumer 1 to Consumer 2, also labeled "Forward Event". The Client does not receive any return arrow, illustrating non-blocking behavior.

Five property badges below the diagram:

- Loose coupling
- Improved scalability
- High resilience
- Better performance
- Handles spikes efficiently

---

## 6. Request-Response Versus Fire-and-Forget

*(Slide 6)*

### 6.1 Definitions

- **Request-Response:** The caller waits for a response.
- **Fire-and-Forget:** The caller sends a message without waiting for a direct response.
- A trade-off in terms of reliability, complexity and latency.

### 6.2 Side-by-Side Comparison

> **[Diagram / Visual — (Slide 6)]:** Two panels separated by a circular "VS" badge. **Left panel (blue header) "REQUEST-RESPONSE (Synchronous)":** a "Client" (person icon) and a "Service" (gear icon) joined by a solid arrow labeled "1. Request" (Client → Service) and a dashed return arrow labeled "2. Response". Caption box: "**Waits for the response:** The caller is blocked until the response is received." **Right panel (green header) "FIRE-AND-FORGET (Asynchronous)":** a "Client" connected by an arrow through an envelope icon to an "Event Queue" (orange database/stack icon). Caption box: "**No waiting:** The caller does not wait. The message is placed in a queue."

### 6.3 Trade-offs

> **[Diagram / Visual — (Slide 6)]:** A bottom banner titled "Trade-offs" with three cards.

| Criterion | Request-Response (Req-Resp) | Fire-and-Forget |
|---|---|---|
| **Reliability** | Easier error handling | Requires reliable messaging |
| **Complexity** | Simpler to implement | Requires more components |
| **Latency** | Higher (waiting) | Lower, non-blocking |

---

## 7. The Great Duel: Request/Response Versus Publish/Subscribe

*(Slide 7)*

> **[Diagram / Visual — (Slide 7)]:** Two diagrams side by side. **Left, "Request / Response":** a laptop labeled "Client / Service A" and a server labeled "Service B", with a solid arrow "Request" going to Service B and a dashed arrow "Response" returning. **Right, "Publish / Subscribe":** a blue cube labeled "Publisher (Service A)" sends an arrow "Publish (Event)" to an orange database-like icon labeled "Message Broker (Topics / Events)", which fans out with three dashed arrows to "Subscriber 1", "Subscriber 2" and "Subscriber 3". (The source label for the publisher reads "Eervice A", a typo for "Service A".)

### 7.1 Request/Response Model

- Synchronous and blocking model.
- The sender waits for an immediate response.
- Strong coupling between client and server.
- Ideal for direct interactions (e.g., web API calls, payments).

### 7.2 Publish/Subscribe Model (Pub/Sub)

- Asynchronous and non-blocking model.
- The sender (Publisher) sends a message via a broker (Message Broker) without knowing the recipients.
- Loose coupling.
- Ideal for decoupled systems and real-time flows (e.g., notifications, IoT ingestion).

---

## 8. Communication Topology Patterns

*(Slide 8)*

### 8.1 Topology Definitions

- **Point-to-Point:** Direct communication between two services.
- **Publish-Subscribe:** Producers publish events; multiple consumers receive them.
- **Broker-Based Messaging:** Messages pass through intermediaries (message brokers).

### 8.2 Three Topologies Illustrated

> **[Diagram / Visual — (Slide 8)]:** Three panels side by side.
>
> 1. **"Synchronous Direct (Point-to-Point)"** (blue panel): "Producer / Client" at top and "Consumer / Service" at bottom, joined by two vertical dashed arrows: "Request" (downward) and "Response" (upward). Caption: "Ideal for simple real-time interactions."
> 2. **"Publish-Subscribe (Event Bus)"** (green panel): "Event Producer" → "Publish Event" → "Event Bus" (orange), which sends two "Broadcast Event" dashed arrows to "Consumer A" and "Consumer B". Caption: "Ideal for scalability and loose coupling."
> 3. **"Asynchronous via Broker (Brokered)"** (purple panel): "Producer / Client" → "Send Message" → "Message Broker" (dark purple) → "Deliver Message" → "Consumer / Service". Caption: "Ideal for reliability and decoupling in distributed systems."

---

## 9. Technical Deep Dive: HTTP Versus Apache Kafka

*(Slide 9)*

### 9.1 The Synchronous Standard: HTTP

- Stateless.
- Designed for strict point-to-point interactions.
- Use cases: Interactive web applications, simple REST APIs, calls requiring immediate validation.

### 9.2 The Asynchronous Engine: Apache Kafka (Pub/Sub)

- High-throughput persistent messaging (events stored on disk).
- Based on Topics and Consumer Groups.
- Use cases: Event-driven architectures, real-time data pipelines, large-scale integrations.

### 9.3 HTTP and Kafka Diagram

> **[Diagram / Visual — (Slide 9)]:** Two stacked panels. **Top, "HTTP – Request/Response (Synchronous)":** a "Client" laptop and a "Server" rack, with a blue arrow "HTTP Request" to the server and a green return arrow "HTTP Response". A checklist box on the right lists: Synchronous, Stateless, Point-to-point. **Bottom, "Kafka – Publish/Subscribe (Asynchronous)":** a green "Producer" sends "Publish Event" to a "Kafka Topic (Persistent Log)" (orange cylinder with the Kafka logo), which fans out to three consumers: "Consumer 1 (Consumer Group)", "Consumer 2 (Consumer Group)", "Consumer 3 (Consumer Group)". A bottom strip lists three properties: "Asynchronous — Decoupled & resilient", "High Throughput — Handles large volumes", "Persistent — Events stored on disk".

---

## 10. JMS Versus RabbitMQ Versus Kafka

*(Slide 10)*

**Tagline:** Three messaging technologies. Three approaches. One common goal: exchanging data.

### 10.1 Definition, Comparison Criteria and Objective

> **Definition — Messaging Solutions:** Messaging solutions that enable communication between applications asynchronously or synchronously.

**Comparison criteria:**

- Messaging model
- Performance / Scalability
- Reliability
- Ecosystem / Integration
- Typical use cases

> **Objective:** Choose the solution best suited to your business and technical needs.

### 10.2 Comparison Table

| Criterion | JMS (Java Message Service) | RabbitMQ | Kafka |
|---|---|---|---|
| **Messaging model** | Point-to-point and publish/subscribe (depending on the implementation) | Point-to-point and publish/subscribe (exchanges) | Pub/Sub (distributed logs) with partitions |
| **Message type** | Java messages (ObjectMessage, TextMessage, etc.) | Text messages (AMQP) | Binary messages (format-independent) |
| **Performance / Scalability** | Good performance (but less scalable) | Very good performance and horizontal scalability | Very high performance (handles large volumes, high throughput) |
| **Reliability** | High (transactions, ACK) | High (ACK, replication, quorum) | Very high (replication, partitions, recovery after failure) |
| **Ecosystem / Integration** | Broad (Java EE, Spring, enterprise applications) | Broad (AMQP, many clients, plugins) | Very broad (Kafka Connect, Streams, Big Data ecosystem) |
| **Ease of use** | Medium (Java implementations, more complex) | Easy (simple API, many tools) | More complex (partition and offset concepts) |
| **Typical use cases** | Java EE applications, enterprise integration, transactions | Microservices, real-time applications, queues, asynchronous tasks | Data streaming, real-time processing, logs, analytics, Big Data |

> **[Diagram / Visual — (Slide 10)]:** The table above is presented with column headers carrying logos: JMS (Java logo), RabbitMQ (orange rabbit logo) and Kafka (Kafka logo). Each row has a small icon beside its criterion label.

### 10.3 Summary and Choice Guidance

- **In summary — JMS:** Java standard, reliable, ideal for enterprise integration.
- **RabbitMQ:** simple, flexible, performant, perfect for microservices.
- **Kafka:** the choice for streaming, large volumes and analytics.
- **The right choice depends on:**
  - your technical ecosystem
  - your message volume
  - your real-time needs

---

## 11. When to Use Which Pattern

*(Slide 11)*

### 11.1 Pattern Guidance

- **Synchronous:** for real-time, low-latency needs.
- **Asynchronous:** for scalability, decoupling and eventual consistency.
- **Mixed approaches:** common in microservices architectures.

Footer reminders: The right pattern for the right problem. · Adapt to the need. · Balance Speed, Scale & Reliability.

### 11.2 Communication Pattern Decision Flowchart

> **[Diagram / Visual — (Slide 11)]:** A flowchart that starts at "Start: Choose the communication pattern" and proceeds to the decision "Is low latency required?".
>
> - **No** → "Use Asynchronous Event-Driven" (orange terminal box).
> - **Yes** → decision "Is strong coupling acceptable?"
>   - **Yes** → "Use Synchronous Communication (REST, gRPC)" (green terminal box).
>   - **No** → decision "Is high reliability necessary?"
>     - **Yes** → "Use Asynchronous with Message Queue" (purple terminal box).
>     - **No** → "Use Asynchronous Event-Driven" (orange terminal box).

---

## 12. Decision Tree: Which Model to Choose

*(Slide 12)*

### 12.1 Choosing Request/Response or Pub/Sub

Choose **Request/Response** if:

- You need immediate feedback (direct feedback).
- Execution order and timing are critical.
- Interactions have a very short lifespan.

Choose **Pub/Sub** if:

- You do not need an immediate response.
- The message must be broadcast to multiple consumers.
- You are aiming for total decoupling of services.

### 12.2 Hybrid Architectures in Practice

**Ground reality: Hybrid Architectures.** Most modern systems combine both. For example, an e-commerce system will use HTTP to validate the cart (immediacy) and Pub/Sub to notify shipping (asynchronous).

### 12.3 Immediate Feedback Decision Diagram

> **[Diagram / Visual — (Slide 12)]:** A decision tree (labels in English in the source). Root question: "Do you need immediate feedback?". **Yes** → "Use Request/Response". **No** → question "Do you have many consumers?". **Yes** → "Use Publish/Subscribe". **No** → "Use Request/Response".

---

## 13. Closing Slide: Mastering Microservices Architecture

*(Slide 13)*

**Title:** Mastering Microservices Architecture
**Subtitle:** Communication and design models for distributed systems.

Four keywords: Connect · Communicate · Scale · Build Better Systems

> **[Diagram / Visual — (Slide 13)]:** An isometric hub-and-spoke illustration. A central circular platform labeled "Communication Patterns" is linked by double-headed arrows (with small document icons along the links) to six service tiles arranged around it: "User Service", "Order Service", "Payment Service", "Notification Service", "Inventory Service" and "Product Service". It conveys that communication patterns connect all microservices.

---

## 14. The Challenge of Coordinating Business Workflows

*(Slide 14)*

**Context:** In a distributed system, accomplishing an overall business task requires the collaboration of multiple microservices (e.g., Payment ➜ Stock ➜ Shipping).

**The central question:** How do we coordinate this distributed execution in the face of potential failures while guaranteeing data consistency?

**The two schools of thought:**

1. Choreography (Decentralized)
2. Orchestration (Centralized)

> **[Diagram / Visual — (Slide 14)]:** A vertical flow of four boxes joined by downward arrows: "User places order" (purple) → "Payment processing — Process payment" (yellow) → "Stock update — Deduct inventory" (green) → "Shipment — Create shipment & notify" (blue). Between steps, small labels "Payment OK" and "Stock updated" are attached by dashed curved arrows. A yellow lightbulb callout beside the first box asks, "How do we coordinate this?".

---

## 15. Choreography: Autonomy and Reaction to Events

*(Slide 15)*

**Definition:** An event-driven coordination model without a central controller. Each service listens for relevant events, reacts, and emits its own events.

**The metaphor:** Imagine dancers reacting to the music, rather than a conductor dictating every movement.

**Advantages and Disadvantages:**

- (+) Highly scalable and fully decoupled services (easy to add a new component).
- (−) Debugging complexity (hard to follow the overall flow) and risk of event storms (Event Storms).

> **[Diagram / Visual — (Slide 15)]:** A left-to-right event flow. "Order Service" (creates the order and emits the event; Publishes: `OrderPlaced`) → "OrderPlaced Event" → "Event Bus / Broker" (Pub/Sub, e.g., Kafka, RabbitMQ, etc.; the source label reads "PulxSub", a typo for "Pub/Sub") → "PaymentConfirmed Event" → "Shipping Service" (Listens to PaymentConfirmed and ships the order). Below the bus, a two-way arrow connects the bus to "Payment Service" (Listens to OrderPlaced, processes payment, emits PaymentConfirmed; Publishes: `PaymentConfirmed`). At bottom left, an illustration of three dancing figures with the handwritten note: "Think: dancers reacting to the music — not a conductor giving every command."

---

## 16. Orchestration: Centralized and Directive Control

*(Slide 16)*

**Definition:** A central Orchestrator service drives the entire workflow. It makes decisions, calls the sub-services synchronously or asynchronously, and handles the responses.

**The principle:** Services act only when they receive an explicit instruction.

**Advantages and Disadvantages:**

- (+) Perfect visibility of the business flow, simplified debugging, easy management of complex transactions (and compensations).
- (−) Strong coupling with the orchestrator (which becomes a single point of failure — SPOF) and a potential bottleneck limiting scaling.

> **[Diagram / Visual — (Slide 16)]:** A central pink "Orchestrator" box at the top with the callout "Makes decisions, calls services and coordinates responses." Four dashed arrows go down from it, labeled "Call: Order Service", "Call: Payment Service", "Call: Inventory Service" and "Call: Shipping Service", each pointing to the matching service box ("Order Service" blue, "Payment Service" green, "Inventory Service" yellow, "Shipping Service" purple). Dashed lines from the four services converge on a "Notification Service" box below (e.g., Send order confirmation).

---

## 17. One Process, Two Radically Different Approaches

*(Slide 17)*

### 17.1 Top: The Choreographed Approach

- The **Order Service** emits **OrderCreated** (source: "CommandeCréée").
- The Inventory service picks up the event, updates its stock, and emits **StockUpdated** (source: "StockMisÀJour").
- The flow emerges from the interaction.

### 17.2 Bottom: The Orchestrated Approach

- The Orchestrator explicitly calls **Payment**. If it succeeds, it calls **Inventory**, then **Shipping**.
- The flow is **statically defined** and controlled by a single entity.

> **[Diagram / Visual — (Slide 17)]:** Two stacked panels. **Top panel (blue, choreography):** four participants "Order Service", "Inventory Service", "Shipping Service", "Notification Service". An arrow "OrderCreated event" goes from Order Service to Inventory Service; an arrow "StockUpdated event" from Inventory Service to Shipping Service; an arrow "ShipmentDispatched event" from Shipping Service to Notification Service. Side note: "Services react to events (Choreography)". **Bottom panel (orange, orchestration):** five participants "Orchestrator", "Order Service", "Payment Service", "Inventory Service", "Shipping Service". The Orchestrator sends "Place Order" to Order Service and receives "Order confirmed"; sends "Process payment" to Payment Service and receives "Payment successful"; sends "Update stock" to Inventory Service and receives "Stock updated"; sends "Arrange shipment" to Shipping Service and receives "Shipment dispatched". Side note: "One service controls the flow (Orchestration)".

---

## 18. Decision Tree: Choreography or Orchestration?

*(Slide 18)*

### 18.1 Favor Orchestration When

- The need for central control and supervision (monitorability) is absolute.
- Flows are very complex and require compensating transactions (rollback) in case of error.

### 18.2 Favor Choreography When

- You are looking for maximum flexibility and scalability.
- Flows are simple or purely reactive.
- Different development teams manage the services in total independence.

> **[Diagram / Visual — (Slide 18)]:** A decision tree in the center of the slide. Root: "What do you need?". Two branches: "Need full control?" and "Want flexibility and scalability?". "Need full control?" → **Yes** → "Orchestration". "Want flexibility and scalability?" → **Yes** → "Choreography"; **No** → "Reconsider architecture".

---

## Table of Contents

*Overview: This module covers synchronous and asynchronous service-to-service communication patterns (FeignClient, RestTemplate, messaging with JMS/RabbitMQ/Kafka, request-response vs. publish/subscribe) and the two workflow coordination styles for microservices, choreography and orchestration.*

- [Communication Patterns Between Services](#communication-patterns-between-services)
  - [1. Cover Slide: Communication Patterns Between Services](#1-cover-slide-communication-patterns-between-services)
  - [2. Synchronous Communication](#2-synchronous-communication)
    - [2.1 Definition, Examples, Characteristics and Use Cases](#21-definition-examples-characteristics-and-use-cases)
    - [2.2 Request-Response Sequence and Key Properties](#22-request-response-sequence-and-key-properties)
  - [3. FeignClient: Declarative REST/HTTP Communication](#3-feignclient-declarative-resthttp-communication)
    - [3.1 FeignClient Definition](#31-feignclient-definition)
    - [3.2 FeignClient Advantages and Limits](#32-feignclient-advantages-and-limits)
    - [3.3 FeignClient Example: Commande-Service Retrieves a Client](#33-feignclient-example-commande-service-retrieves-a-client)
    - [3.4 FeignClient Key Takeaway and Best Practice](#34-feignclient-key-takeaway-and-best-practice)
  - [4. RestTemplate: Synchronous REST/HTTP Communication](#4-resttemplate-synchronous-resthttp-communication)
    - [4.1 RestTemplate Definition](#41-resttemplate-definition)
    - [4.2 RestTemplate Advantages and Limits](#42-resttemplate-advantages-and-limits)
    - [4.3 RestTemplate Example: Commande-Service Queries Client-Service](#43-resttemplate-example-commande-service-queries-client-service)
    - [4.4 RestTemplate Key Takeaway and Spring Evolution](#44-resttemplate-key-takeaway-and-spring-evolution)
  - [5. Asynchronous Communication](#5-asynchronous-communication)
    - [5.1 Definition, Examples, Characteristics and Use Cases](#51-definition-examples-characteristics-and-use-cases)
    - [5.2 Asynchronous Event Flow and Key Properties](#52-asynchronous-event-flow-and-key-properties)
  - [6. Request-Response Versus Fire-and-Forget](#6-request-response-versus-fire-and-forget)
    - [6.1 Definitions](#61-definitions)
    - [6.2 Side-by-Side Comparison](#62-side-by-side-comparison)
    - [6.3 Trade-offs](#63-trade-offs)
  - [7. The Great Duel: Request/Response Versus Publish/Subscribe](#7-the-great-duel-requestresponse-versus-publishsubscribe)
    - [7.1 Request/Response Model](#71-requestresponse-model)
    - [7.2 Publish/Subscribe Model (Pub/Sub)](#72-publishsubscribe-model-pubsub)
  - [8. Communication Topology Patterns](#8-communication-topology-patterns)
    - [8.1 Topology Definitions](#81-topology-definitions)
    - [8.2 Three Topologies Illustrated](#82-three-topologies-illustrated)
  - [9. Technical Deep Dive: HTTP Versus Apache Kafka](#9-technical-deep-dive-http-versus-apache-kafka)
    - [9.1 The Synchronous Standard: HTTP](#91-the-synchronous-standard-http)
    - [9.2 The Asynchronous Engine: Apache Kafka (Pub/Sub)](#92-the-asynchronous-engine-apache-kafka-pubsub)
    - [9.3 HTTP and Kafka Diagram](#93-http-and-kafka-diagram)
  - [10. JMS Versus RabbitMQ Versus Kafka](#10-jms-versus-rabbitmq-versus-kafka)
    - [10.1 Definition, Comparison Criteria and Objective](#101-definition-comparison-criteria-and-objective)
    - [10.2 Comparison Table](#102-comparison-table)
    - [10.3 Summary and Choice Guidance](#103-summary-and-choice-guidance)
  - [11. When to Use Which Pattern](#11-when-to-use-which-pattern)
    - [11.1 Pattern Guidance](#111-pattern-guidance)
    - [11.2 Communication Pattern Decision Flowchart](#112-communication-pattern-decision-flowchart)
  - [12. Decision Tree: Which Model to Choose](#12-decision-tree-which-model-to-choose)
    - [12.1 Choosing Request/Response or Pub/Sub](#121-choosing-requestresponse-or-pubsub)
    - [12.2 Hybrid Architectures in Practice](#122-hybrid-architectures-in-practice)
    - [12.3 Immediate Feedback Decision Diagram](#123-immediate-feedback-decision-diagram)
  - [13. Closing Slide: Mastering Microservices Architecture](#13-closing-slide-mastering-microservices-architecture)
  - [14. The Challenge of Coordinating Business Workflows](#14-the-challenge-of-coordinating-business-workflows)
  - [15. Choreography: Autonomy and Reaction to Events](#15-choreography-autonomy-and-reaction-to-events)
  - [16. Orchestration: Centralized and Directive Control](#16-orchestration-centralized-and-directive-control)
  - [17. One Process, Two Radically Different Approaches](#17-one-process-two-radically-different-approaches)
    - [17.1 Top: The Choreographed Approach](#171-top-the-choreographed-approach)
    - [17.2 Bottom: The Orchestrated Approach](#172-bottom-the-orchestrated-approach)
  - [18. Decision Tree: Choreography or Orchestration?](#18-decision-tree-choreography-or-orchestration)
    - [18.1 Favor Orchestration When](#181-favor-orchestration-when)
    - [18.2 Favor Choreography When](#182-favor-choreography-when)
