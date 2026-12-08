# Chapter 5: Fundamental Principles of Functional Design

**Source file:** Chapitre 5-Architecture SOA_2026-1.pdf (Slides 1–11)
**Lecturer:** Mme Najla Allouche — ISET Bizerte, 2026/2027

---

## 5.1 Chapter Opening: SRP and Bounded Context

### Title Slide (Slide 1)

**Chapter 5: Fundamental Principles of Functional Design**

Mme Najla Allouche
ISET Bizerte 2026/2027

> **[Diagram / Visual — (Slide 1)]:** Decorative title illustration: a central hexagonal cube icon surrounded by a ring of smaller icons (a code/screen icon at the top, a gear, a cloud, a bar chart, a database, and a group of people). It represents a system composed of interconnected components. No additional information is conveyed.

### Section Opener: Single Responsibility Principle (SRP) and Bounded Context (Slide 2)

**Single Responsibility Principle SRP & Bounded Context**

From Domain-Driven Design (DDD) to service boundaries

*Fundamental Design Principles*

> **[Diagram / Visual — (Slide 2)]:** A central cube (showing a target icon, a user icon and a gear icon) linked by bidirectional dashed arrows to six surrounding service nodes arranged in a circle: **Order Management** (top), **Payment Service** (upper right), **Inventory Service** (lower right), **Shipping Service** (bottom), **Customer Service** (lower left) and **Catalogue Service** (upper left). Takeaway: a system is split into focused services, each tied to one business capability, all connected around a common core.

---

## 5.2 Defining the Single Responsibility Principle

### What Is the Single Responsibility Principle (SRP)? (Slide 3)

#### 5.2.1 Definition

> **Definition — Single Responsibility Principle (SRP):** A module, a class or a function should have only one reason to change.

#### 5.2.2 Explanation

SRP is about the separation of concerns — each module focuses on a single responsibility or functionality.

#### 5.2.3 Why It Matters

- Improves maintainability
- Makes testing easier
- Reduces coupling
- Enables clear code ownership

> **[Diagram / Visual — (Slide 3)]:** A before/after comparison in two stacked boxes, with a downward arrow from the first to the second.
>
> **Top box — "Multiple Responsibilities (Not SRP)"** (marked with a red ✗): a single class, `UserManager`, with three arrows pointing to three responsibilities: *Manage user input*, *Process business logic*, *Access the database*.
>
> **Bottom box — "Single Responsibility (SRP)"** (marked with a green ✓): three separate components chained by small arrows:
>
> | Component | Responsibility |
> |---|---|
> | `userInputHandler` | Manages user input |
> | `BusinessLogicProcessor` | Processes business logic |
> | `DBaseSeRepository` | Manages data access |
>
> (The identifier `DBaseSeRepository` is reproduced exactly as printed on the slide.)
>
> Takeaway: a class that does three jobs (`UserManager`) is split into three components that each have one job.

**Footer banner (Slide 3):**

- One module. One responsibility. One single reason to change.
- Clearer design. Easier evolution. Designed for scaling.

---

## 5.3 Why SRP Is Crucial for Defining Service Boundaries

### Why SRP Is Crucial for Defining Service Boundaries (Slide 4)

The Single Responsibility Principle (SRP) guides how we divide a system into clear, focused services.

1. **SRP helps you decide how to divide a system into modules or services.**
2. **Clear boundaries mean fewer overlapping responsibilities, easier debugging, and easier scaling and development.** (The slide's numbering reads "01", "M" (a rendering glitch for "02"), "03".)
3. **Lays the groundwork for advanced design principles such as DDD.**

> **[Diagram / Visual — (Slide 4)]:** On the left, a block labelled **MONOLITH** containing a cube-shaped stack of boxes with an orange label **MONOLITHIC APPLICATION**. Four lines fan out from it to four functional areas, each of which leads to its own dedicated service box on the right:
>
> | Function extracted from the monolith | Resulting service |
> |---|---|
> | User management | USERS SERVICE |
> | Order processing | ORDERS SERVICE |
> | Stock tracking | INVENTORY SERVICE |
> | Payment management | PAYMENTS SERVICE |
>
> Takeaway: SRP is used to split a monolith into focused services along responsibility lines.

**Footer banner (Slide 4):** Clear boundaries. Focused services. Better systems.

Four benefit icons:

- Fewer overlapping responsibilities
- Easier debugging
- Better scalability
- Faster development

---

## 5.4 Introduction to Domain-Driven Design

### Introduction to Domain-Driven Design (DDD) (Slide 5)

#### 5.4.1 Why DDD?

- Software complexity reflects business complexity — building software that reflects business realities reduces misunderstandings and bugs.

#### 5.4.2 What Is DDD?

- An approach to software design that emphasizes:
  - Collaboration with domain experts
  - Modeling business domains
  - Defining boundaries that reflect the structure of the domain

#### 5.4.3 Key Philosophy

- Use a ubiquitous language and contextual models to build systems that reflect real-world business domains.

> **Key takeaway — DDD:** DDD helps teams build software that truly reflects the business, aligning stakeholders and adapting with clarity and confidence.

> **[Diagram / Visual — (Slide 5)]:** A "VS" comparison.
>
> **Top (red, warning icon) — "Chaotic system":** four code modules (*Code Module A*, *Code Module C*, *Code Module D*, *Code Module B*) connected by a tangle of crossing arrows to three business concepts (*Business Concept 2*, *Business Concept 3*, *Business Concept 1*). Code modules and business concepts are mapped many-to-many without structure.
>
> **Bottom (green, ✓) — "Modular system aligned with the business":** a top-level *Scheduling Context* (source label: "Contexte d'ordonnancement") with two arrows going down: one labelled **Manages** to the *User Context*, one labelled **Uses** to the *Inventory Context*.
>
> Takeaway: DDD replaces tangled code-to-concept relationships with clear contexts that mirror the business.

---

## 5.5 Fundamental Building Blocks of DDD

### Fundamental Building Blocks of DDD (Slide 6)

- **Entities:** Objects with an identity (e.g., Order, User)
- **Value Objects:** Immutable objects described by their attributes, without identity (e.g., Address, Money)
- **Aggregates:** Groupings of entities and value objects treated as a single unit (e.g., Order + OrderItems)
- **Repositories:** Abstractions for accessing aggregates
- **Domain Services:** Operations that do not fit naturally into entities or value objects
- **Domain Events:** Things that have happened in the domain (e.g., OrderShipped)

> **[Diagram / Visual — (Slide 6)]:** Six grouped panels, one per building block, each showing a generic concept leading to concrete examples:
>
> | Panel | Generic element | Concrete examples |
> |---|---|---|
> | Entities | Entity | Order, User |
> | Value Objects | Value Object | Address, Money |
> | Aggregates | Aggregate Root | Order (root), containing OrderItem and Money |
> | Domain Events | Domain Event | OrderCreated, OrderShipped |
> | Repositories | OrderRepository | Data Store |
> | Domain Services | Domain Service | PricingService |
>
> Takeaway: each DDD building block is shown with its role and typical examples from an ordering domain.

---

## 5.6 Overview of Strategic Domain-Driven Design

### Overview of Domain-Driven Design (Slide 7)

(Note: the text of the left-hand column is partially cut off in the source slide; it is transcribed exactly as visible.)

- **Strategic DDD:** [...] level design decisions that align with the business strategy.
- **Focuses on:** [...] subdomains and the definition of Bounded Contexts.
- **Subdomains:** specific responsibilities.
- **Bounded Contexts:** a particular domain model applies.
- **Helps teams:** [...] business capabilities and reduce complexity.

> **[Diagram / Visual — (Slide 7)]:** A map of the **E-COMMERCE DOMAIN** composed of four bounded contexts.
>
> - **INVENTORY CONTEXT** (top, yellow): *Inventory Service* and *Inventory Database*.
> - **ORDER CONTEXT** (middle, red): *Order Service* and *Orders Database*.
> - **PAYMENT CONTEXT** (bottom left, blue): *Payment Service* and *Payment Database*.
> - **SHIPPING CONTEXT** (bottom right, green): *Shipping Service* and *Shipping Database*.
>
> Arrows between contexts:
>
> | Between | Flow label(s) |
> |---|---|
> | Inventory Context ↔ Order Context | *Stock information* and *Stock verification* |
> | Order Context ↔ Payment Context | *Payment request* and *Payment confirmation* |
> | Order Context ↔ Shipping Context | *Shipping request* and *Shipping status* |
>
> Takeaway: each context owns its own service and database; contexts interact only through explicit messages.

---

## 5.7 Types of Subdomains

### Types of Subdomains (Slide 8)

1. **Core Domain** — The key differentiating factor: where the business gains a competitive advantage.
2. **Supporting Domain** — Helps the core domain but is not the main differentiating factor.
3. **Generic Domain** — "Off-the-shelf" or "commodity" domains (e.g., authentication, email).

Understanding this makes it possible to **prioritize focus areas** and **resource allocation**.

> **[Diagram / Visual — (Slide 8)]:** Nested rectangles.
>
> - **Outermost — Generic Domain (Email / Notifications):** contains *Email Service* and *Notification Service*.
> - **Middle — Supporting Domain (e.g., Inventory, Shipping):** contains *Inventory Service* and *Shipping Service*.
> - **Innermost — Core Domain (e.g., Pricing, Order Management):** contains *Pricing Service* and *Order Management Service*.
>
> Takeaway: the core domain sits at the center of the business value, surrounded by supporting and generic domains.

**Footer banner (Slide 8):**

| Theme | Message |
|---|---|
| Focus | Invest more in what differentiates you. |
| Efficiency | Use shared/generic domains wisely. |
| Impact | Deliver value faster and with more clarity. |

---

## 5.8 Bounded Contexts and Context Mapping

### Bounded Context and Context Mapping (Slide 9)

Bounded Contexts keep your domain models focused. Context Mapping makes them work together.

#### 5.8.1 Bounded Context

- Defines where a particular domain model applies and is consistent.
- Different bounded contexts can have different models/languages, even for the same concept.

#### 5.8.2 Context Mapping

- Shows how bounded contexts are related and how they communicate (e.g., shared kernel, customer/supplier relationships).
- Important for avoiding model conflicts and ensuring clear integration points.

> **[Diagram / Visual — (Slide 9)]:** An example context map with four bounded contexts in a row, linked by labelled relationships:
>
> | Context | Description |
> |---|---|
> | Order Context | Manages orders and customers |
> | Payment Context | Manages payments and transactions |
> | Shipping Context | Manages shipments and deliveries (source text reads "Contre les expéditions et les livraisons") |
> | Inventory Context | Tracks stock and availability |
>
> Relationships between them (left to right):
>
> - Order Context ↔ Payment Context: **Shared kernel** (double-headed arrow)
> - Payment Context → Shipping Context: **Published language** (dashed arrow)
> - Shipping Context → Inventory Context: **Open host service** (arrow)
>
> Takeaway: a context map documents the type of relationship at each integration point between contexts.

**Footer banner (Slide 9):** Clear boundaries. Well-defined relationships. Successful integration.

- Avoid model conflicts
- Clear integration points
- Easier scalability and evolution
- Better maintainability and reliability

---

## 5.9 Defining Service Boundaries Using DDD and SRP Principles

### Defining Service Boundaries Using DDD and SRP Principles (Slide 10)

- Combine SRP's emphasis on single responsibility with DDD's bounded contexts and domains to define clear and meaningful service boundaries.
- Services should **align with business capabilities** and have a well-defined responsibility.
- **Boundaries will improve scalability, maintainability and team accountability.**

> **[Diagram / Visual — (Slide 10), upper right panel "DDD + SRP = Solid service boundaries":]** Three elements: **SRP** (*Single responsibility* — one service, one well-defined job) **+** **DDD** (*Bounded contexts* — understand the domain, define natural boundaries) leads to **Clear service boundaries** (*aligned, scalable and maintainable systems*).

#### 5.9.1 Example: E-Commerce Domain

> **[Diagram / Visual — (Slide 10), bottom panel "Example: E-Commerce Domain":]** Three teams, each owning one bounded context, one service, and three responsibilities.
>
> | # | Team | Bounded context | Service | Responsibilities |
> |---|---|---|---|---|
> | 1 | Orders Team | Orders bounded context | Order Service | Validate the order; Calculate the price; Save the order |
> | 2 | Payments Team | Payments bounded context | Payment Service | Process the payment; Validate the payment; Update the order service |
> | 3 | Shipping Team | Shipping bounded context | Shipping Service | Schedule the delivery; Track the shipment; Update the stock |
>
> Takeaway: each team owns one bounded context and one service made of a small set of related responsibilities.

**Footer banner (Slide 10):** Well-defined service boundaries lead to focused teams, independent evolution and business agility.

---

## 5.10 Chapter Summary: SRP, DDD and Service Boundaries

### In Summary (Slide 11)

- **Single Responsibility Principle (SRP)**
  - Every module or service should have a clear reason to change.
  - SRP reduces complexity, improves maintainability and promotes an evolvable design.
- **Domain-Driven Design (DDD)**
  - Bridges business complexity and software design by modeling the domain closely.
  - Emphasizes collaboration with domain experts and the use of a shared language.
- **Strategic concepts of DDD**
  - Subdomains: Core (competitive advantage), Supporting, and Generic.
  - Bounded Contexts: explicit boundaries within which models and language are consistent.
  - Context Mapping helps clarify the integration between bounded contexts.
- **Combining SRP and DDD for service boundaries**
  - Use SRP to keep each service focused on one module.
  - Use DDD to align services with business domains and contexts, ensuring clarity and domain ownership.
- **Expected outcome**
  - Designing services around domain boundaries and responsibilities leads to scalable, maintainable systems aligned with the business.
- **What's next**
  - Loose coupling and high cohesion

> **[Diagram / Visual — (Slide 11)]:** A vertical flow of five boxes connected by downward arrows:
>
> 1. **Single Responsibility Principle**
> 2. **Tactical DDD:** Aggregates, Entities, Value Objects
> 3. **Strategic DDD:** Subdomains and Bounded Contexts
> 4. **Define service boundaries aligned with the domain**
> 5. **Expected outcome:** Scalable, maintainable systems aligned with the business
>
> Takeaway: SRP and DDD (tactical, then strategic) are combined to produce domain-aligned service boundaries and, ultimately, evolvable systems.

---

## Table of Contents

*This module introduces the Single Responsibility Principle and Domain-Driven Design (building blocks, subdomains, bounded contexts, context mapping) as the foundation for defining clear, domain-aligned service boundaries.*

- [Chapter 5: Fundamental Principles of Functional Design](#chapter-5-fundamental-principles-of-functional-design)
  - [5.1 Chapter Opening: SRP and Bounded Context](#51-chapter-opening-srp-and-bounded-context)
    - [Title Slide (Slide 1)](#title-slide-slide-1)
    - [Section Opener: Single Responsibility Principle (SRP) and Bounded Context (Slide 2)](#section-opener-single-responsibility-principle-srp-and-bounded-context-slide-2)
  - [5.2 Defining the Single Responsibility Principle](#52-defining-the-single-responsibility-principle)
    - [What Is the Single Responsibility Principle (SRP)? (Slide 3)](#what-is-the-single-responsibility-principle-srp-slide-3)
  - [5.3 Why SRP Is Crucial for Defining Service Boundaries](#53-why-srp-is-crucial-for-defining-service-boundaries)
    - [Why SRP Is Crucial for Defining Service Boundaries (Slide 4)](#why-srp-is-crucial-for-defining-service-boundaries-slide-4)
  - [5.4 Introduction to Domain-Driven Design](#54-introduction-to-domain-driven-design)
    - [Introduction to Domain-Driven Design (DDD) (Slide 5)](#introduction-to-domain-driven-design-ddd-slide-5)
  - [5.5 Fundamental Building Blocks of DDD](#55-fundamental-building-blocks-of-ddd)
    - [Fundamental Building Blocks of DDD (Slide 6)](#fundamental-building-blocks-of-ddd-slide-6)
  - [5.6 Overview of Strategic Domain-Driven Design](#56-overview-of-strategic-domain-driven-design)
    - [Overview of Domain-Driven Design (Slide 7)](#overview-of-domain-driven-design-slide-7)
  - [5.7 Types of Subdomains](#57-types-of-subdomains)
    - [Types of Subdomains (Slide 8)](#types-of-subdomains-slide-8)
  - [5.8 Bounded Contexts and Context Mapping](#58-bounded-contexts-and-context-mapping)
    - [Bounded Context and Context Mapping (Slide 9)](#bounded-context-and-context-mapping-slide-9)
  - [5.9 Defining Service Boundaries Using DDD and SRP Principles](#59-defining-service-boundaries-using-ddd-and-srp-principles)
    - [Defining Service Boundaries Using DDD and SRP Principles (Slide 10)](#defining-service-boundaries-using-ddd-and-srp-principles-slide-10)
  - [5.10 Chapter Summary: SRP, DDD and Service Boundaries](#510-chapter-summary-srp-ddd-and-service-boundaries)
    - [In Summary (Slide 11)](#in-summary-slide-11)
