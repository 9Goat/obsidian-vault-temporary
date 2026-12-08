---
title: "01: Introduction to Microservices Architecture"
type: exam-note
course: SOA
module: Chapter 4 - Introduction to Microservices Architecture
status: to-study
confidence: low
source: Chapter4_Microservices_raw.md
source_section: "Sections 4.1–4.12 (Slides 1–12)"
tags:
  - exam-prep
  - soa
  - microservices
---

# 01: Introduction to Microservices Architecture

**Course:** SOA & Microservices Architecture — Mme Najla Allouche, ISET Bizerte (2026/2027)  
**Overview:** This note covers the fundamentals of microservices architecture: what microservices are, how they compare to monoliths, modular monoliths, and traditional [[SOA]], their evolution, polyglot technology stacks, advantages, operational challenges, and decision criteria for when to use or avoid them.

## Quick Navigation
- [[#4.1–4.2 What Are Microservices?]]
- [[#4.3 Key Characteristics of Microservices]]
- [[#4.4 Monolithic vs. Microservices Architecture]]
- [[#4.5 Modular Monoliths]]
- [[#4.6 Microservices vs. SOA]]
- [[#4.7 Architecture Evolution]]
- [[#4.8 Technology-Independent Nature of Microservices]]
- [[#4.9 Advantages of Microservices]]
- [[#4.10 Challenges of Microservices]]
- [[#4.11–4.12 When to Use (and Not Use) Microservices]]
- [[#Worked Examples]]
- [[#Active Recall Self-Quiz]]

---

## 4.1–4.2 What Are Microservices?

> [!info] Definition: Microservice
> A **microservice** is a small, independently deployable service that performs a specific business function and communicates over a network.
>
> **Emphasis:** *"Small, focused, and independently deployable"*
^def-microservice

- **Monolithic:** One single large application that does everything.
- **Microservices:** Small independent services that work together.

**Four Key Properties:**
1. Independent deployment
2. Scalability per service
3. Failure isolation
4. Technology flexibility

> [!note]- Diagram Descriptions (Slides 1–2)
> - **Slide 1 (Title Illustration):** A central hexagonal cube icon surrounded by a ring of smaller hexagonal icons (a screen with `</>`, a gear, a cloud, a bar chart, a database, and a group of people), all connected by thin dotted lines, symbolizing interconnected services around a central system.
> - **Slide 2 (Before/After Comparison):** Left panel (*Monolithic*) shows one large blue cube ("One single large application that does everything"). An arrow points right to *Microservices*, showing several small cubes of different colors arranged in a ring and linked by dashed lines ("Small independent services that work together"). Four bottom icons: independent deployment (rocket), scalability per service (dashed-square scale), failure isolation (shield), technology flexibility (`</>`).

---

## 4.3 Key Characteristics of Microservices

Microservices are:
- **Independently deployable**
- **Loosely coupled, highly cohesive**
- **Organized around business capabilities**
- **Technology-independent**
- **Resilient and scalable**
- **Communicating via lightweight protocols** (e.g., HTTP/REST, gRPC, messaging — see [[06_Synchronous_and_Asynchronous_Communication|06: Sync & Async Communication]])

```mermaid
flowchart LR
    C[Client Applications<br/>Mobile & Web] -.-> M1[Microservice 1<br/>Web API + Container]
    C -.-> M2[Microservice 2<br/>Web API + Container]
    C -.-> M3[Microservice 3<br/>Web API + Container]
```

> [!note]- Diagram Description (Slide 3 — Microservices Architecture)
> On the left, **CLIENT APPLICATIONS** (mobile app + web app) fan out via three dashed arrows to **MICROSERVICE 1**, **MICROSERVICE 2**, and **MICROSERVICE 3**. Each box shows a **Web API** label above a **Container** icon. Core takeaway: clients call several independent, containerized services, each exposing its own web API.

---

## 4.4 Monolithic vs. Microservices Architecture

### Monolithic Architecture
- The entire application is a **single codebase**.
- Deployed as a **single unit**: even small changes require a full redeployment.
- Scaling means **replicating the entire application**.
- A **single bug or failure** can affect the whole system.
- Uses a **uniform technology stack** across the entire application.

### Microservices Architecture
- The application is broken down into **independent, autonomous services**.
- Each service can be **deployed independently**.
- Individual services can be **scaled as needed**.
- **Failures in one service** do not bring down the entire system.
- Services can use **different technology stacks** as needed.

> [!abstract] Key Takeaway
> Microservices differ from monoliths by breaking an application down into smaller, independent services that communicate via APIs, whereas a monolith is a single, unified unit in which all components are tightly coupled.

> [!note]- Diagram Description (Slide 4 — Side-by-Side Architecture)
> - **Left (Monolithic Architecture):** User Interface → single block (`Business logic` + `Data access layer`) → one shared `Database`.
> - **Right (Microservices Architecture):** User Interface → three arrows to `Microservice A`, `Microservice B`, and `Microservice C`, each with its own dedicated `Database` (three databases in total).

---

## 4.5 Modular Monoliths

> [!info] Definition: Modular Monolith
> A **modular monolith** is a well-structured monolith with internal modules.
^def-modular-monolith

- **Advantage:** Easier to maintain than monoliths made of spaghetti code.
- **Disadvantage:** Still **deployed as a single unit**.

> [!warning] Exam Trap / Edge Case: Modular Monolith Deployment
> **Wrong intuition:** "Because a modular monolith has separate internal modules with clean contracts (Inventory, Orders, Payment), each module can be deployed independently."  
> **Correct fact:** Clean internal structure does **not** change the deployment model — a modular monolith is still **deployed as a single unit**.

> [!note]- Diagram Description (Slide 5 — Modular Monolith)
> A large rounded frame titled **MODULAR MONOLITH** contains three side-by-side modules: *Inventory module*, *Orders module*, and *Payment module*. Each module has three stacked boxes: *Contracts*, *Implementation*, *Tests*. Crossing arrows link the modules' Contracts/Implementation boxes. A bar at the bottom connected to all three reads **DEPLOYED AS A SINGLE UNIT**.

---

## 4.6 Microservices vs. SOA

For foundational SOA concepts (contracts, WADL, ESB, service types), see [[SOA]].

### Service-Oriented Architecture (SOA)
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

**Granularity Comparison (Slide 6):**

| Architecture | Granularity |
| :--- | :--- |
| Monolithic | Single unit |
| SOA | Coarse granularity |
| Microservices | Fine granularity |

> [!warning] Exam Trap / Edge Case: ESB vs. Smart Endpoints
> SOA typically relies on an **Enterprise Service Bus (ESB)** with centralized governance and coarse-grained services, whereas Microservices avoid ESBs in favor of **smart endpoints and dumb/simple pipes** (lightweight protocols) with decentralized governance and fine granularity.

> [!note]- Diagram Description (Slide 6 — Monolithic vs. SOA vs. Microservices)
> Three columns: **Monolithic** (single large cube, *Single unit*), **SOA** (a few larger connected hexagonal nodes, *Coarse granularity*), **Microservices** (many small multicolored densely interconnected hexagonal nodes, *Fine granularity*).

---

## 4.7 Architecture Evolution

1. **Monolithic application** — Single codebase, deployed as one unit.
2. **Modular monolith** — Improved structure within one codebase.
3. **Service-Oriented Architecture (SOA)** — Services with well-defined interfaces, shared infrastructure.
4. **Microservices architecture** — Small independent services, loosely coupled and independently deployed.

**Evolution of Software Architectures:**

| Style | Description |
| :--- | :--- |
| Monolithic | One large application that does everything |
| Service-oriented | Services with shared infrastructure and standardized interfaces |
| Microservices | Small independent services that work together, loosely coupled and independently deployed |

**Benefits of Evolution:**

| Benefit | Description |
| :--- | :--- |
| Scalability | Adapt the scale to your needs |
| Resilience | A failure in one service does not affect the others |
| Agility | Faster development and deployment |
| Technology freedom | Use the best tool for each service |

> [!note]- Diagram Description (Slide 7 — Evolution Visual)
> Left: vertical flow 1 → 2 → 3 → 4. Right: three architecture diagrams linked `Monolithic → Service-oriented → Microservices`. Monolithic stacks UI, Access control, Business logic, Data layer over one DB. Service-oriented connects clients to a central shared-infrastructure bus (Messaging, Transport, Security, Transformation) linked to services (`Srv`) and a DB. Microservices connects one UI to interlinked `μS` nodes, each (or most) with its own DB.

---

## 4.8 Technology-Independent Nature of Microservices

Microservices can be built with:
- **Any language:** Java, Python, Go, Node.js, F#, etc.
- **Any database:** SQL, NoSQL, **polyglot persistence**
- **Any framework or platform:** Spring Boot, Express.js, ASP.NET Core, etc.

> [!abstract] Key Principle
> **Bounded Contexts determine the technology choices, not the other way around.**  
> **Key Takeaway:** Use the best tool for the job. Different problems may have different solutions — microservices let each service choose what fits best.

**Four Resulting Properties:**
- Freedom to choose the best-suited solution
- Technology decoupling
- Faster innovation
- Easier evolution

**Example: Different Technology Stacks Across Microservices (Slide 8):**

| Microservice | Technology / Platform | Data Store | Design / Notes |
| :--- | :--- | :--- | :--- |
| Microservice 1 | ASP.NET Core | SQL Server database | Simple CRUD design; Entity Framework Core |
| Microservice 2 | ASP.NET Core | SQL Server database | DDD and CQRS models / EF Core + Dapper |
| Microservice 3 | ASP.NET Core | DocDB/MongoDB | Projection of owners / DocDB/MongoDB API |
| Microservice 4 | .NET Core (NancyFx) | PostgreSQL database | Simple CRUD design; Massive |
| Microservice 5 | ASP.NET Core | Redis cache | Simple CRUD design; Redis API |
| Microservice 6 | Node.js | SQL database | Simple CRUD design |
| Microservice 7 | Python | MySQL database | Simple CRUD design |
| Microservice 8 | Java | Oracle database | DDD models |
| Microservice 9 | ASP.NET Core | Event Store database | Event Sourcing models / Event Store API |
| Microservice 10 | SignalR (.NET Core 2) | — | Hub for real-time communications |
| Microservice 11 | F# .NET Core | — | For calculus-focused work |
| Microservice 12 | Golang | — | Stateless process |

---

## 4.9 Advantages of Microservices

- **Scalability:** Services can be scaled individually, making it easier to handle increased traffic and demand on specific components.
- **Deployability:** Services can be deployed independently, reducing downtime and enabling frequent production releases.
- **Team autonomy:** Teams own specific services and work independently with minimal coordination, promoting faster development cycles.
- **Failure isolation:** The failure of one service does not bring the entire system down, improving reliability and availability.

*Four core themes:* Independent deployment · Technology freedom · Resilience by design · Built to evolve.

> [!note]- Diagram Description (Slide 9 — Gateway + Autonomous Services)
> A dashboard monitor connects to an **API Gateway** circle, which routes to four services, each with its own database cylinder: *Orders service*, *User service*, *Inventory service*, and *Payment service*.

---

## 4.10 Challenges of Microservices

1. **Complexity:** Additional complexity in architecture, management, and development due to the increased number of components.
2. **Distributed Data:** Managing data consistency across multiple services becomes harder with decentralized data storage.
3. **Observability:** Tracking performance and health requires advanced monitoring and observability tools.
4. **Operational Overhead:** Managing deployments, versioning, and service discovery (see [[04_Service_Discovery_in_Distributed_Systems|04: Service Discovery]]) requires robust DevOps practices.

**Summary:**
- Microservices offer speed and scalability, but come with complexity.
- The key is to balance agility with simplicity in design and operation.
- *Powerful advantages, real challenges. Plan. Build. Operate. Evolve.*

> [!note]- Diagram Description (Slide 10 — Four Challenge Cards)
> (1) *Complexity* — network of connected nodes; (2) *Distributed data* — two DB cylinders linked through a central one with a red warning triangle; (3) *Observability* — monitoring dashboard with a magnifying glass; (4) *Operational overhead* — `Build → Deploy → Version → Discover`.

---

## 4.11–4.12 When to Use (and Not Use) Microservices

### When to Use Microservices
1. **Large and complex applications:** Application spans multiple domains and requires frequent updates.
2. **Fast-growing teams:** Scaling development across multiple teams by letting each team own and deploy its services.
3. **Scalability needs:** Specific components must scale independently based on demand.

*(Benefits highlighted on Slide 11: Faster updates, Independent teams, Scale what matters, Resilience by design.)*

### When Not to Use Microservices
1. **Small applications:** Few features and low complexity — a monolithic approach is more efficient and cost-effective.
2. **Tight deadlines:** Microservices require careful planning and take longer, making them unsuitable for short deadlines.
3. **Limited resources:** Requires distributed-systems expertise and a dedicated DevOps team, which may not be feasible for small teams.

| Choice | When to Use |
| :--- | :--- |
| Microservices | Use when you need scalability, flexibility, and independent growth |
| Monolith | Use when simplicity, speed, and low cost are priorities |

---

## Worked Examples

> [!example]- Worked Example: Choosing Between Monolith, Modular Monolith, and Microservices
> **Problem:** A startup of 4 developers has a 6-week deadline to launch an MVP for a local bakery's online ordering app. A teammate proposes splitting the app into 5 microservices (Users, Orders, Menu, Payments, Notifications) with separate databases and Kubernetes. Is this the right choice?
>
> **Solution:**
> **No — choose a Monolith (or Modular Monolith).**
> 1. **Small application & low complexity:** A monolith is more efficient and cost-effective.
> 2. **Tight deadline (6 weeks):** Microservices require careful planning, service boundaries, and DevOps setup, which slows initial delivery.
> 3. **Limited resources (4 developers):** Managing distributed data, observability, and operational overhead requires distributed-systems expertise and dedicated DevOps practices.
> 4. If clean internal separation is desired for future growth without deployment overhead, a **Modular Monolith** gives clean internal contracts while remaining a single deployment unit.

---

## Active Recall Self-Quiz

> [!question]- Q1: How does a Modular Monolith differ from both a traditional Monolith and Microservices?
> **Answer:** Like a traditional monolith, a modular monolith is still **deployed as a single unit** (so a change still requires redeploying the whole unit). Unlike a spaghetti-code monolith, it is well-structured internally with clear modules and contracts, making it easier to maintain. Unlike microservices, its modules cannot be deployed or scaled independently.

> [!question]- Q2: Why does the course state "Bounded Contexts determine the technology choices, not the other way around"?
> **Answer:** In microservices, you first define service boundaries around business domains (Bounded Contexts) and then pick the language, framework, and database (polyglot persistence) that best fit each service's problem — rather than splitting services just because you want to use different technologies.

> [!question]- Q3: Compare SOA and Microservices on governance, communication protocols, and granularity.
> **Answer:** **SOA** uses centralized governance, heavy protocols (SOAP/XML), an ESB for orchestration, and **coarse-grained** services aimed at enterprise-wide integration. **Microservices** use decentralized governance, lightweight protocols (REST, gRPC, message queues), smart endpoints without an ESB, and **fine-grained** services focused on application-level speed and modularity.

> [!question]- Q4: What are the four main challenges introduced when migrating from a monolith to microservices?
> **Answer:**
> 1. **Complexity** (more components to architect, manage, and develop).
> 2. **Distributed Data** (harder to maintain consistency across decentralized databases).
> 3. **Observability** (requires advanced monitoring/tracing tools).
> 4. **Operational Overhead** (requires robust DevOps for deployments, versioning, and service discovery).
