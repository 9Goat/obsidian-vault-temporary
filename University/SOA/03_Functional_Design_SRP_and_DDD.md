---
title: "03: Functional Design — SRP and Domain-Driven Design (DDD)"
type: exam-note
course: SOA
module: Chapter 5 - Fundamental Principles of Functional Design
status: to-study
confidence: low
source: Chapitre 5-Architecture SOA_2026-1_raw.md
source_section: "Sections 5.1–5.10 (Slides 1–11)"
tags:
  - exam-prep
  - soa
  - ddd
  - srp
---

# 03: Functional Design — SRP and Domain-Driven Design (DDD)

**Course:** SOA & Microservices Architecture — Mme Najla Allouche, ISET Bizerte (2026/2027)  
**Overview:** This note covers the fundamental functional design principles used to define service boundaries: the Single Responsibility Principle (SRP), Tactical Domain-Driven Design (DDD) building blocks, Strategic DDD (subdomains, Bounded Contexts, Context Mapping), and how SRP + DDD combine to produce clean microservices.

## Quick Navigation
- [[#5.1–5.2 Single Responsibility Principle (SRP)]]
- [[#5.3 Why SRP Is Crucial for Defining Service Boundaries]]
- [[#5.4 Introduction to Domain-Driven Design (DDD)]]
- [[#5.5 Fundamental (Tactical) Building Blocks of DDD]]
- [[#5.6 Overview of Strategic DDD]]
- [[#5.7 Types of Subdomains]]
- [[#5.8 Bounded Contexts and Context Mapping]]
- [[#5.9 Combining SRP and DDD for Service Boundaries]]
- [[#5.10 Chapter Summary]]
- [[#Worked Examples]]
- [[#Active Recall Self-Quiz]]

---

## 5.1–5.2 Single Responsibility Principle (SRP)

> [!info] Definition: Single Responsibility Principle (SRP)
> A module, a class, or a function should have **only one reason to change**.
^def-srp

**Explanation:** SRP is about the **separation of concerns** — each module focuses on a single responsibility or functionality.

**Why It Matters:**
- Improves maintainability
- Makes testing easier
- Reduces coupling
- Enables clear code ownership

*Banner:* One module. One responsibility. One single reason to change. Clearer design. Easier evolution. Designed for scaling.

### SRP Refactoring Example (Slide 3)
- **Not SRP (Multiple Responsibilities):** A single class `UserManager` handles three responsibilities: *Manage user input*, *Process business logic*, and *Access the database*.
- **SRP Applied (Single Responsibility):** Split into three chained components:

| Component | Responsibility |
| :--- | :--- |
| `userInputHandler` | Manages user input |
| `BusinessLogicProcessor` | Processes business logic |
| `DBaseSeRepository` *(exact slide spelling)* | Manages data access |

> [!note]- Diagram Descriptions (Slides 1–2)
> - **Slide 1:** Decorative title illustration (central hexagonal cube surrounded by code/screen, gear, cloud, bar chart, database, and people icons).
> - **Slide 2:** Central cube (target, user, gear icons) linked by bidirectional dashed arrows to six surrounding service nodes: **Order Management**, **Payment Service**, **Inventory Service**, **Shipping Service**, **Customer Service**, and **Catalogue Service**.

---

## 5.3 Why SRP Is Crucial for Defining Service Boundaries

SRP guides how we divide a system into clear, focused services:
1. **SRP helps decide how to divide a system into modules or services.**
2. **Clear boundaries** mean fewer overlapping responsibilities, easier debugging, better scalability, and faster development.
3. **Lays the groundwork** for advanced design principles such as **DDD**.

**Splitting a Monolith Along Responsibility Lines (Slide 4):**

| Function Extracted from Monolith | Resulting Service |
| :--- | :--- |
| User management | `USERS SERVICE` |
| Order processing | `ORDERS SERVICE` |
| Stock tracking | `INVENTORY SERVICE` |
| Payment management | `PAYMENTS SERVICE` |

---

## 5.4 Introduction to Domain-Driven Design (DDD)

- **Why DDD?** Software complexity reflects business complexity — building software that reflects business realities reduces misunderstandings and bugs.
- **What Is DDD?** An approach to software design that emphasizes:
  - Collaboration with **domain experts**
  - **Modeling business domains**
  - Defining **boundaries** that reflect the structure of the domain
- **Key Philosophy:** Use a **ubiquitous language** and **contextual models** to build systems that reflect real-world business domains.

> [!abstract] Key Takeaway — DDD
> DDD helps teams build software that truly reflects the business, aligning stakeholders and adapting with clarity and confidence.

> [!note]- Diagram Description (Slide 5 — Chaotic vs. Modular System)
> - **Chaotic system:** Four code modules (*Code Module A–D*) connected by a tangle of crossing arrows to three business concepts (*Business Concept 1–3*) — many-to-many without structure.
> - **Modular system aligned with the business:** A top-level *Scheduling Context* ("Contexte d'ordonnancement") has a **Manages** arrow to *User Context* and a **Uses** arrow to *Inventory Context*.

---

## 5.5 Fundamental (Tactical) Building Blocks of DDD

| Building Block | Definition | Concrete E-Commerce Example(s) |
| :--- | :--- | :--- |
| **Entities** | Objects with an **identity** | `Order`, `User` |
| **Value Objects** | **Immutable** objects described by their attributes, **without identity** | `Address`, `Money` |
| **Aggregates** | Groupings of entities and value objects treated as a **single unit** | `Order` (Aggregate Root) containing `OrderItem` and `Money` |
| **Repositories** | Abstractions for **accessing aggregates** | `OrderRepository` → Data Store |
| **Domain Services** | Operations that do **not fit naturally** into entities or value objects | `PricingService` |
| **Domain Events** | Things that **have happened** in the domain | `OrderCreated`, `OrderShipped` |

> [!warning] Exam Trap / Edge Case: Entity vs. Value Object
> **Wrong intuition:** "If two objects have the exact same fields (e.g., two `Order` objects or two `Address` objects), they are equal."  
> **Correct fact:** **Entities** are compared by their unique **identity** (e.g., `orderId`), even if attributes change. **Value Objects** have **no identity**, are **immutable**, and are equal if all their attributes match (e.g., `Money(10, "EUR")`).

---

## 5.6 Overview of Strategic DDD

- **Strategic DDD:** High-level design decisions that align with the business strategy.
- **Focuses on:** Subdomains and the definition of **Bounded Contexts**.
- **Subdomains:** Specific responsibilities within the business.
- **Bounded Contexts:** Explicit boundaries where a particular domain model applies.
- **Helps teams:** Align with business capabilities and reduce complexity.

*(Note: Some left-column words on Slide 7 were partially cut off in the source PDF and are preserved faithfully above.)*

```mermaid
flowchart LR
    INV["Inventory Context<br/>(Inventory Service + DB)"] <-->|"Stock information / Stock verification"| ORD["Order Context<br/>(Order Service + Orders DB)"]
    ORD <-->|"Payment request / Payment confirmation"| PAY["Payment Context<br/>(Payment Service + DB)"]
    ORD <-->|"Shipping request / Shipping status"| SHP["Shipping Context<br/>(Shipping Service + DB)"]
```

---

## 5.7 Types of Subdomains

Understanding subdomain types makes it possible to **prioritize focus areas** and **resource allocation**:

1. **Core Domain:** The key differentiating factor — where the business gains a **competitive advantage** (e.g., *Pricing Service*, *Order Management Service*).
2. **Supporting Domain:** Helps the core domain but is **not** the main differentiating factor (e.g., *Inventory Service*, *Shipping Service*).
3. **Generic Domain:** "Off-the-shelf" or "commodity" domains (e.g., authentication, email — *Email Service*, *Notification Service*).

| Theme | Strategic Message |
| :--- | :--- |
| **Focus** | Invest more in what differentiates you (Core). |
| **Efficiency** | Use shared/generic domains wisely (buy/reuse off-the-shelf). |
| **Impact** | Deliver value faster and with more clarity. |

> [!note]- Diagram Description (Slide 8 — Nested Subdomains)
> Nested rectangles from outside to inside: **Outermost — Generic Domain** (Email / Notifications) → **Middle — Supporting Domain** (Inventory, Shipping) → **Innermost — Core Domain** (Pricing, Order Management).

---

## 5.8 Bounded Contexts and Context Mapping

> [!info] Definition: Bounded Context
> A **Bounded Context** defines where a particular domain model applies and is consistent. Different bounded contexts can have different models/languages, even for the same concept.
^def-bounded-context

> [!info] Definition: Context Mapping
> **Context Mapping** shows how bounded contexts are related and how they communicate (e.g., Shared Kernel, Customer/Supplier, Published Language, Open Host Service). It prevents model conflicts and ensures clear integration points.
^def-context-mapping

**Example Context Map (Slide 9):**

| Context | Description |
| :--- | :--- |
| **Order Context** | Manages orders and customers |
| **Payment Context** | Manages payments and transactions |
| **Shipping Context** | Manages shipments and deliveries |
| **Inventory Context** | Tracks stock and availability |

**Relationships in the Diagram:**
- `Order Context ↔ Payment Context`: **Shared kernel**
- `Payment Context → Shipping Context`: **Published language**
- `Shipping Context → Inventory Context`: **Open host service**

*Benefits:* Avoid model conflicts · Clear integration points · Easier scalability and evolution · Better maintainability and reliability.

---

## 5.9 Combining SRP and DDD for Service Boundaries

**Formula:** `SRP (Single responsibility: one service, one well-defined job) + DDD (Bounded contexts: understand the domain, define natural boundaries) → Clear service boundaries (aligned, scalable, and maintainable systems)`.

- Combine SRP's emphasis on single responsibility with DDD's bounded contexts and domains.
- Services should **align with business capabilities** and have a well-defined responsibility.
- Improves scalability, maintainability, and **team accountability** (see [[02_Microservices_Mindset_Teams_and_DevOps|02: Mindset, Teams & DevOps]]).

### Example: E-Commerce Domain (Slide 10)

| # | Team | Bounded Context | Service | Responsibilities |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Orders Team | Orders bounded context | Order Service | Validate the order; Calculate the price; Save the order |
| 2 | Payments Team | Payments bounded context | Payment Service | Process the payment; Validate the payment; Update the order service |
| 3 | Shipping Team | Shipping bounded context | Shipping Service | Schedule the delivery; Track the shipment; Update the stock |

---

## 5.10 Chapter Summary

```mermaid
flowchart TD
    S1["1. Single Responsibility Principle (SRP)"] --> S2["2. Tactical DDD: Aggregates, Entities, Value Objects"]
    S2 --> S3["3. Strategic DDD: Subdomains & Bounded Contexts"]
    S3 --> S4["4. Define service boundaries aligned with the domain"]
    S4 --> S5["5. Expected outcome: Scalable, maintainable systems aligned with the business"]
```

- **What's next:** Loose coupling and high cohesion.

---

## Worked Examples

> [!example]- Worked Example: Classifying Subdomains and Tactical DDD Elements in an E-Commerce Platform
> **Problem:** You are designing an e-commerce platform that has: (a) a dynamic AI-based pricing engine, (b) warehouse stock tracking, (c) email/SMS notifications, (d) an `Order` with `OrderItem`s and a `Money` amount, and (e) a `ShippingAddress` object. Classify (a)–(c) by **Subdomain Type**, and (d)–(e) by **Tactical DDD Building Block**.
>
> **Solution:**
> - **Subdomains:**
>   - (a) Dynamic pricing engine → **Core Domain** (key competitive differentiator; invest maximum custom effort).
>   - (b) Warehouse stock tracking → **Supporting Domain** (supports the core business, not the main differentiator).
>   - (c) Email/SMS notifications → **Generic Domain** (commodity functionality; use off-the-shelf/shared solutions).
> - **Tactical DDD:**
>   - (d) `Order` + `OrderItem` + `Money` → **Aggregate** with `Order` as the **Aggregate Root** (an **Entity** with identity), `Money` as a **Value Object** (immutable, no identity).
>   - (e) `ShippingAddress` → **Value Object** (defined by its street/city/postal attributes, immutable).

---

## Active Recall Self-Quiz

> [!question]- Q1: Why can the same word (e.g., "Product" or "Order") mean two different things in two different Bounded Contexts?
> **Answer:** A Bounded Context defines the explicit boundary within which a domain model and its ubiquitous language are consistent. For example, in the *Order Context*, a product is a line item with a price and quantity, whereas in the *Shipping Context*, it is a physical package with weight and dimensions. Keeping separate models avoids model conflicts.

> [!question]- Q2: When should you use a Domain Service instead of putting a method inside an Entity or Value Object?
> **Answer:** Use a **Domain Service** (e.g., `PricingService`) for domain operations or business rules that span multiple entities/aggregates or do not fit naturally inside a single Entity or Value Object.

> [!question]- Q3: How do SRP and DDD complement each other when defining microservice boundaries?
> **Answer:** **SRP** ensures each service has one well-defined responsibility and one reason to change, while **DDD** (Strategic & Tactical) ensures those responsibilities are grouped around real **business capabilities and Bounded Contexts** rather than arbitrary technical layers.

> [!question]- Q4: What is the practical purpose of classifying subdomains into Core, Supporting, and Generic?
> **Answer:** It guides **resource allocation and prioritization**: invest your best engineering effort in the **Core Domain** (competitive advantage), build or tailor **Supporting Domains** as needed, and buy or reuse off-the-shelf solutions for **Generic Domains** (e.g., authentication, email).
