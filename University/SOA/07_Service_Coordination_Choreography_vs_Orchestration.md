---
title: "07: Service Coordination — Choreography vs. Orchestration"
type: exam-note
course: SOA
module: Communication Patterns Between Services
status: to-study
confidence: low
source: Communication_Patterns_Between_Services_raw.md
source_section: "Sections 14–18 (Slides 14–18)"
tags:
  - exam-prep
  - soa
  - choreography
  - orchestration
---

# 07: Service Coordination — Choreography vs. Orchestration

**Course:** SOA & Microservices Architecture  
**Overview:** This note covers distributed workflow coordination across microservices: the challenge of maintaining consistency across failures, decentralized **Choreography**, centralized **Orchestration**, a side-by-side e-commerce comparison, and a decision tree for choosing between them.

## Quick Navigation
- [[#14 The Challenge of Coordinating Business Workflows]]
- [[#15 Choreography: Autonomy and Reaction to Events]]
- [[#16 Orchestration: Centralized and Directive Control]]
- [[#17 One Process, Two Radically Different Approaches]]
- [[#18 Decision Tree: Choreography or Orchestration?]]
- [[#Worked Examples]]
- [[#Active Recall Self-Quiz]]

---

## 14 The Challenge of Coordinating Business Workflows

In a distributed system, accomplishing an overall business task requires the collaboration of multiple microservices (e.g., `User places order → Payment processing → Stock update → Shipment`).

**The Central Question:** How do we coordinate this distributed execution in the face of potential failures while guaranteeing data consistency?

**The Two Schools of Thought:**
1. **Choreography** (Decentralized)
2. **Orchestration** (Centralized)

---

## 15 Choreography: Autonomy and Reaction to Events

> [!info] Definition: Choreography
> An **event-driven coordination model without a central controller**. Each service listens for relevant events, reacts, and emits its own events (typically over a Pub/Sub broker such as Kafka or RabbitMQ — see [[06_Synchronous_and_Asynchronous_Communication|06: Sync & Async Communication]]).
^def-choreography

**Metaphor:** *"Think: dancers reacting to the music — not a conductor giving every command."*

```mermaid
flowchart LR
    OS["Order Service<br/>(Publishes: OrderPlaced)"] -->|OrderPlaced Event| Bus["Event Bus / Broker<br/>(Pub/Sub: Kafka, RabbitMQ)"]
    Bus <-->|"Listens: OrderPlaced / Publishes: PaymentConfirmed"| PS["Payment Service"]
    Bus -->|PaymentConfirmed Event| SS["Shipping Service<br/>(Listens & ships order)"]
```

| Advantages (+)                                         | Disadvantages (−)                                          |
| :----------------------------------------------------- | :--------------------------------------------------------- |
| Highly scalable                                        | **Debugging complexity** (hard to follow the overall flow) |
| Fully decoupled services (easy to add a new component) | Risk of **event storms** (*Event Storms*)                  |

---

## 16 Orchestration: Centralized and Directive Control

> [!info] Definition: Orchestration
> A **central Orchestrator service** drives the entire workflow. It makes decisions, calls the sub-services synchronously or asynchronously, and handles the responses.
^def-orchestration

**The Principle:** Services act **only when they receive an explicit instruction**.

```mermaid
flowchart TD
    Orch["Orchestrator<br/>(Makes decisions, calls services, coordinates responses)"]
    Orch -.->|"Call: Order Service"| OS[Order Service]
    Orch -.->|"Call: Payment Service"| PS[Payment Service]
    Orch -.->|"Call: Inventory Service"| IS[Inventory Service]
    Orch -.->|"Call: Shipping Service"| SS[Shipping Service]
    OS & PS & IS & SS -.-> NS[Notification Service]
```

| Advantages (+)                                                            | Disadvantages (−)                                            |
| :------------------------------------------------------------------------ | :----------------------------------------------------------- |
| Perfect visibility of the business flow                                   | **Strong coupling** with the orchestrator                    |
| Simplified debugging                                                      | Orchestrator can become a **Single Point of Failure (SPOF)** |
| Easy management of complex transactions and **compensations (rollbacks)** | Potential **bottleneck** limiting scaling                    |

> [!warning] Exam Trap / Edge Case: Compensating Transactions (Rollbacks)
> **Wrong intuition:** "Choreography is always better in microservices because it is more decoupled."  
> **Correct fact:** When a multi-step business workflow is complex and requires **compensating transactions (rollback)** on failure (e.g., refunding payment if inventory reservation fails), **Orchestration** is strongly favored because a central coordinator can track state and trigger compensations cleanly.

---

## 17 One Process, Two Radically Different Approaches

### Choreographed Approach (Slide 17 Top)
- **Order Service** emits `OrderCreated` (*CommandeCréée*).
- **Inventory Service** picks up the event, updates stock, and emits `StockUpdated` (*StockMisÀJour*).
- **Shipping Service** picks up `StockUpdated` and emits `ShipmentDispatched`.
- **Notification Service** reacts to `ShipmentDispatched`.
- *The flow emerges from the interaction.*

### Orchestrated Approach (Slide 17 Bottom)
- The **Orchestrator** explicitly calls **Order Service** (`Place Order` → `Order confirmed`).
- Calls **Payment Service** (`Process payment` → `Payment successful`).
- If it succeeds, calls **Inventory Service** (`Update stock` → `Stock updated`).
- Then calls **Shipping Service** (`Arrange shipment` → `Shipment dispatched`).
- *The flow is statically defined and controlled by a single entity.*

---

## 18 Decision Tree: Choreography or Orchestration?

### Favor Orchestration When:
- The need for **central control and supervision (monitorability)** is absolute.
- Flows are **very complex** and require **compensating transactions (rollback)** in case of error.

### Favor Choreography When:
- You are looking for **maximum flexibility and scalability**.
- Flows are **simple or purely reactive**.
- **Different development teams** manage the services in total independence.

```mermaid
flowchart TD
    Root{"What do you need?"}
    Root --> C{"Need full control?"}
    Root --> F{"Want flexibility and scalability?"}
    C -->|Yes| Orch["Orchestration"]
    F -->|Yes| Chor["Choreography"]
    F -->|No| Re["Reconsider architecture"]
```

---

## Worked Examples

> [!example]- Worked Example: Choosing Coordination for a Multi-Step Banking Loan Workflow
> **Problem:** A bank implements a Loan Approval workflow across 5 microservices: Credit Check, Fraud Detection, Collateral Valuation, Account Crediting, and Audit Logging. If Collateral Valuation fails after Fraud Detection reserved a temporary hold, the hold must be rolled back, and regulators require full end-to-end visibility of where every loan application currently stands. Choose Choreography or Orchestration and justify.
>
> **Solution:**
> **Choose Orchestration.**
> 1. **Absolute need for central control & monitorability:** Regulators require visibility into the exact state of each loan workflow.
> 2. **Complex flow with compensating transactions (rollback):** Releasing holds/rolling back earlier steps on failure is much easier to manage in an Orchestrator than across decentralized event chains.
> *(Note: Audit Logging could still subscribe asynchronously to events emitted along the way if desired.)*

---

## Active Recall Self-Quiz

> [!question]- Q1: What is the core difference between Choreography and Orchestration in terms of control flow?
> **Answer:** In **Choreography**, there is no central controller—each service reacts to events and emits new events, so the flow *emerges* from interactions. In **Orchestration**, a central **Orchestrator** explicitly commands each service in sequence and handles responses.

> [!question]- Q2: What are the two main operational risks of Choreography?
> **Answer:** (1) **Debugging complexity** (hard to trace the overall end-to-end business flow across scattered event handlers), and (2) **Event Storms** (cascading/uncontrolled chains of events).

> [!question]- Q3: What are the two main architectural risks of Orchestration?
> **Answer:** (1) **Strong coupling** to the orchestrator, which can become a **Single Point of Failure (SPOF)**, and (2) becoming a **scalability bottleneck** as traffic grows.

> [!question]- Q4: In what three situations should you favor Choreography over Orchestration?
> **Answer:** When (1) you want **maximum flexibility and scalability**, (2) workflows are **simple or purely reactive**, and (3) **different teams** manage the services in total independence.
