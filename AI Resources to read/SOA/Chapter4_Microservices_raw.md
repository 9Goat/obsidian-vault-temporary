# Chapter 4: Introduction to Microservices Architecture

**Source file(s):** Chapter 4 – Introduction to Microservices Architecture (course PDF, 9 PDF pages / 18 slides; original language: French)
**Author / Institution:** Mme Najla Allouche — ISET Bizerte, 2026/2027

---

## 4.1 Chapter Title and Course Information

(Slide 1)

Chapter 4: Introduction to Microservices Architecture

Mme Najla Allouche
ISET Bizerte 2026/2027

> **[Diagram / Visual — (Slide 1)]:** Decorative title illustration: a central hexagonal cube icon surrounded by a ring of smaller hexagonal icons (a screen with a code symbol "</>", a gear, a cloud, a bar chart, a database, and a group of people), all connected by thin dotted lines, symbolizing a set of interconnected services around a central system.

---

## 4.2 What Are Microservices?

(Slide 2)

> **Definition — Microservice:** A microservice is a small, independently deployable service that performs a specific business function and communicates over a network.

**Emphasis:** "Small, focused, and independently deployable"

**Monolithic:** One single large application that does everything.

**Microservices:** Small independent services that work together.

Four key properties (bottom of the slide):

- Independent deployment
- Scalability per service
- Failure isolation
- Technology flexibility

> **[Diagram / Visual — (Slide 2)]:** A before/after comparison. On the left, a panel labeled "Monolithic" shows one large blue cube with the caption "One single large application that does everything". An arrow points right to a panel labeled "Microservices", which shows several small cubes of different colors (green, blue, pink, orange, yellow) arranged in a ring and linked by dashed lines, with the caption "Small independent services that work together". A row of four icons at the bottom lists: independent deployment (rocket), scalability per service (dashed-square scale icon), failure isolation (shield), technology flexibility (code symbol "</>"). Core takeaway: a microservices system splits one big application into many small cooperating ones.

---

## 4.3 Key Characteristics of Microservices

(Slide 3)

Microservices are:

- Independently deployable
- Loosely coupled, highly cohesive
- Organized around business capabilities
- Technology-independent
- Resilient and scalable
- Communicating via lightweight protocols (e.g., HTTP/REST, gRPC, messaging)

> **[Diagram / Visual — (Slide 3)]:** Diagram titled "MICROSERVICES ARCHITECTURE". On the left, "CLIENT APPLICATIONS" are shown as a mobile application and a web application. From a single point next to them, three dashed arrows fan out to three boxes on the right: MICROSERVICE 1, MICROSERVICE 2 and MICROSERVICE 3. Each box shows a "Web API" label above a "Container" icon (each in a different color: blue/teal, green, red). Core takeaway: clients call several independent, containerized services, each exposing its own web API.

---

## 4.4 How Do Microservices Differ from Monoliths?

(Slide 4)

### 4.4.1 Monolithic Architecture

- The entire application is a single codebase
- Deployed as a single unit: even small changes require a full redeployment
- Scaling means replicating the entire application
- A single bug or failure can affect the whole system
- Uses a uniform technology stack across the entire application

### 4.4.2 Microservices Architecture

- The application is broken down into independent, autonomous services
- Each service can be deployed independently
- Individual services can be scaled as needed
- Failures in one service do not bring down the entire system
- Services can use different technology stacks as needed

> **Key takeaway:** Microservices differ from monoliths by breaking an application down into smaller, independent services that communicate via APIs, whereas a monolith is a single, unified unit in which all components are tightly coupled.

> **[Diagram / Visual — (Slide 4)]:** Side-by-side architecture diagram. Left, "Monolithic Architecture": a "User Interface" icon points down to a single block containing "Business logic" and "Data access layer", which in turn points down to one "Database". Right, "Microservices Architecture": a "User Interface" icon points down with three arrows to three services, "Microservice A", "Microservice B" and "Microservice C"; each service has its own arrow down to its own "Database" (three databases in total). Core takeaway: one shared stack and database versus several independent services, each with its own data store.

---

## 4.5 What About Modular Monoliths?

(Slide 5)

> **Definition — Modular monolith:** A modular monolith = a well-structured monolith with internal modules.

- **Advantages:** Easier to maintain than monoliths made of spaghetti code.
- **Disadvantage:** Still deployed as a single unit.

> **[Diagram / Visual — (Slide 5)]:** A large rounded frame titled "MODULAR MONOLITH" contains three side-by-side modules: "Inventory module", "Orders module" and "Payment module". Each module is made of three stacked boxes: Contracts, Implementation, Tests. Crossing arrows link the modules' Contracts/Implementation boxes, showing that modules interact through their contracts. A bar at the bottom, connected to all three modules, reads "DEPLOYED AS A SINGLE UNIT". Core takeaway: clean internal structure, but a single deployment unit.

---

## 4.6 How Do Microservices Differ from SOA (Service-Oriented Architecture)?

(Slide 6)

### 4.6.1 Service-Oriented Architecture (SOA)

- Designed for enterprise-wide integration
- Often uses heavy protocols such as SOAP/XML
- Generally involves centralized governance and service management
- Services are larger and more coarsely grained
- An Enterprise Service Bus (ESB) is generally used for orchestration

### 4.6.2 Microservices Compared with SOA

- Designed for modularity and speed at the application level
- Use lightweight protocols such as REST, gRPC or message queues
- Favor decentralized governance and team autonomy
- Services are smaller and focused on specific business capabilities
- Favor smart endpoints and simple communication channels, avoiding ESBs

**Monolithic vs SOA vs Microservices**

| Architecture | Granularity |
|---|---|
| Monolithic | Single unit |
| SOA | Coarse granularity |
| Microservices | Fine granularity |

> **[Diagram / Visual — (Slide 6)]:** Panel titled "Monolithic vs SOA vs Microservices" with three columns. Monolithic: a single large cube, labeled "Single unit". SOA: a few larger hexagonal nodes connected together, labeled "Coarse granularity". Microservices: many small multicolored hexagonal nodes densely interconnected, labeled "Fine granularity". Core takeaway: granularity goes from one block (monolith), to a few large services (SOA), to many small services (microservices).

---

## 4.7 Architecture Evolution: Visual Overview

(Slide 7)

Evolution steps (left column):

1. **Monolithic application** — Single codebase, deployed as one unit
2. **Modular monolith** — Improved structure within one codebase
3. **Service-Oriented Architecture (SOA)** — Services with well-defined interfaces, shared infrastructure
4. **Microservices architecture** — Small independent services, loosely coupled and independently deployed

**Evolution of software architectures**

| Style | Description |
|---|---|
| Monolithic | One large application that does everything |
| Service-oriented | Services with shared infrastructure and standardized interfaces |
| Microservices | Small independent services that work together, loosely coupled and independently deployed |

Benefits shown at the bottom:

| Benefit | Description |
|---|---|
| Scalability | Adapt the scale to your needs |
| Resilience | A failure in one service does not affect the others |
| Agility | Faster development and deployment |
| Technology freedom | Use the best tool for each service |

> **[Diagram / Visual — (Slide 7)]:** Left: a vertical flow of four boxes (1 → 2 → 3 → 4) with downward arrows. Right: three architecture diagrams under the heading "Evolution of software architectures", linked by arrows labeled Monolithic → Service-oriented → Microservices. Monolithic: a single block stacking UI, Access control, Business logic and Data layer, above one database. Service-oriented: clients (Web, Mobile, App) connect to a central shared-infrastructure bus containing Messaging, Transport, Security and Transformation, which connects to services ("Srv", "Srv") and a database. Microservices: one UI at the top with arrows to several small "μS" nodes, interlinked with each other, each (or most) with its own database below. Core takeaway: progressive decomposition of the application and decentralization of infrastructure and data.

---

## 4.8 Technology-Independent Nature of Microservices

(Slide 8)

Microservices can be built with:

- Any language (Java, Python, Go, Node.js)
- Any database (SQL, NoSQL, polyglot persistence)
- Any framework or platform (Spring Boot, Express.js, etc.)

Bounded Contexts determine the technology choices, not the other way around.

Four properties shown at the bottom of the slide:

- Freedom to choose the best-suited solution
- Technology decoupling
- Faster innovation
- Easier evolution

**Example: different technology stacks across microservices**

| Microservice | Technology / Platform | Data store | Design / Notes |
|---|---|---|---|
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

> **Key Takeaway:** Use the best tool for the job. Different problems may have different solutions — microservices let each service choose what fits best.

> **[Diagram / Visual — (Slide 8)]:** A banner titled "EXAMPLE: DIFFERENT TECHNOLOGY STACKS ACROSS MICROSERVICES" above a grid of twelve numbered cards (Microservice 1 to 12). Each card shows a framework/language logo, an arrow to a data-store icon (SQL Server, MongoDB, PostgreSQL, Redis, SQL, MySQL, Oracle, Event Store), and short bullet notes, as listed in the table above. At the bottom, four icons with captions (Freedom to choose the best-suited solution, Technology decoupling, Faster innovation, Easier evolution) sit beside a "Key Takeaway" box. Core takeaway: each service can use a different language, database and design pattern.

---

## 4.9 Advantages of Microservices

(Slide 9)

- **Scalability:** Microservices allow services to be scaled individually, which makes it easier to handle increased traffic and demand on specific components.
- **Deployability:** Services can be deployed independently, which reduces downtime and enables frequent production releases.
- **Team autonomy:** Teams can be responsible for specific services and work on them independently with minimal coordination, which promotes faster development cycles.
- **Failure isolation:** The failure of one service does not bring the entire system down, which improves system reliability and availability.

Four icons at the bottom of the diagram: Independent deployment, Technology freedom, Resilience by design, Built to evolve.

> **[Diagram / Visual — (Slide 9)]:** A monitor with a dashboard sits on top and connects to an "API Gateway" circle. From the gateway, four lines lead to four services, each with its own database cylinder: Orders service (cart icon, green), User service (person icon, blue), Inventory service (box icon, purple), Payment service (card icon, orange). Below them, a strip of four icons: Independent deployment, Technology freedom, Resilience by design, Built to evolve. Core takeaway: an API gateway routes requests to autonomous services, each owning its own data.

---

## 4.10 Challenges of Microservices

(Slide 10)

### 4.10.1 Complexity

Microservices introduce additional complexity in architecture, management and development because of the increased number of components.

### 4.10.2 Distributed Data

Managing data consistency across multiple services becomes harder with decentralized data storage.

### 4.10.3 Observability

Tracking the performance and health of microservices requires advanced monitoring and observability tools.

### 4.10.4 Operational Overhead

Managing deployments, versioning and service discovery requires robust DevOps practices, which often increases operational overhead.

Summary statements:

- Microservices offer speed and scalability, but come with complexity.
- The key is to balance agility with simplicity in design and operation.

Side message: **Powerful advantages, real challenges. Plan. Build. Operate. Evolve.**

> **[Diagram / Visual — (Slide 10)]:** Four stacked horizontal cards (1 to 4), each with an icon and a small illustration: (1) Complexity — a network of connected nodes with code, gear, database and screen icons; (2) Distributed data — two database cylinders linked through a central one with a red warning triangle; (3) Observability — a monitoring dashboard with a magnifying glass; (4) Operational overhead — a four-step flow of icons labeled Build → Deploy → Version → Discover. On the right, a cluster of cubes surrounded by cloud, gear, shield and chart icons, with the text "Powerful advantages, real challenges. Plan. Build. Operate. Evolve." Two takeaway boxes at the bottom restate the summary statements above.

---

## 4.11 When to Use Microservices

(Slide 11)

1. **Large and complex applications:** Microservices are ideal when your application spans multiple domains and requires frequent updates.
2. **Fast-growing teams:** When you need to scale development by distributing work across multiple teams, microservices can help by allowing each team to own and deploy its services.
3. **Scalability needs:** If your application needs to scale certain components independently based on demand, microservices offer the necessary flexibility.

> **[Diagram / Visual — (Slide 11)]:** An "Application" (laptop icon) at the top connects with dashed lines to four services at the bottom: Orders service, User service, Payment service, Inventory service. Surrounding annotations: "Faster updates" (rocket), "Independent teams" (group of people), "Scale what matters / Scale components according to demand", and "Resilience by design — A failure in one service does not bring down the entire system" (shield with check mark). Core takeaway: independent services bring faster updates, independent teams, targeted scaling and resilience.

---

## 4.12 When Not to Use Microservices

(Slide 12)

1. **Small applications:** For small applications with few features and low complexity, a monolithic approach can be more efficient and more cost-effective.
2. **Tight deadlines:** Building a microservices architecture requires careful planning and can take longer, which makes it unsuitable for projects with short deadlines.
3. **Limited resources:** Managing microservices requires distributed-systems expertise and a dedicated DevOps team, which may not be feasible for small teams.

> The microservices offer many benefits, but are not always the right choice. Choose the architecture best suited to the size, schedule, team and objectives of your project.

| Choice | When to use |
|---|---|
| Microservices | Use when you need scalability, flexibility and independent growth |
| Monolith | Use when simplicity, speed and low cost are priorities |

> **[Diagram / Visual — (Slide 12)]:** A balance scale. The left pan holds a cluster of small cubes labeled "MICROSERVICES" with a check mark and the caption "Use when you need scalability, flexibility and independent growth". The right pan holds a single orange cube labeled "MONOLITH" with a check mark and the caption "Use when simplicity, speed and low cost are priorities". Core takeaway: neither architecture is universally better; the choice depends on context.

---

## 4.13 Why Mindset Matters

(Slide 13)

1. **Change of perspective:** Microservices are not only a technical choice: they require rethinking how teams are organized and operate.
2. **Impact of mindset:** Mindset influences boundaries, responsibility, communication and delivery speed.

The right mindset turns microservices from a source of complexity into a capability.

**Technology makes microservices possible. Mindset makes them perform.**

> **[Diagram / Visual — (Slide 13)]:** A jigsaw puzzle of six interlocking colored pieces arranged in two rows of three. Top row: Boundaries (purple, group icon), Responsibility (green, person icon), Communication (orange, speech-bubble icon). Bottom row: Trust (yellow, shield with check), Delivery speed (red, speedometer), Continuous improvement (blue, rising bar chart). Core takeaway: successful microservices depend on organizational and cultural factors fitting together, not only on technology.

---

## 4.14 Defining Service Boundaries

(Slide 14)

- Services should align with **business domains** (Domain-Driven Design, DDD – bounded contexts).
- Avoid separation based on **technical layers** (e.g., a "user service" does not simply mean "all user-related things" without clarity).
- Independent services = independent teams.

> **In summary:** Design service boundaries around business capabilities, not implementation details. Clear boundaries lead to independent deployment, scaling and team accountability.

> **[Diagram / Visual — (Slide 14)]:** Two dashed rectangles, each labeled "Bounded context". Each contains a "Service" box with an arrow down to its own "DB" cylinder. A cloud-shaped double-headed arrow connects the two services, indicating communication between contexts. Below each context is an icon labeled "Independent team A" and "Independent team B". Core takeaway: one bounded context = one service + its own database + one independent team.

---

## 4.15 Cross-Functional Teams, Autonomous Teams

(Slide 15)

Teams must be:

- Cross-functional (Dev, QA, Ops, Product)
- Responsible for the full lifecycle (build → run)
- Able to be deployed independently

**Advantages:** Faster cycles, less coordination, true ownership.

> **[Diagram / Visual — (Slide 15)]:** Comparison titled "FUNCTIONAL vs CROSS-FUNCTIONAL". Left, "FUNCTIONAL — common functional expertise": separate groups of people labeled System analysts, Testers and Developers. Right, "CROSS-FUNCTIONAL — representatives from different functions": one mixed group of multicolored people labeled "Development team". A "VS" circle sits between them. At the bottom, three icons: Faster cycles, Less coordination, True ownership. Core takeaway: a mixed-skill team can deliver a service end to end without hand-offs between specialist groups.

---

## 4.16 DevOps Culture in Microservices

(Slide 16)

Build and run software as a single responsibility.

- **"You build it, you run it":** Teams handle deployment, monitoring and scaling.
- **Automation and tools become essential.**
- **Cultural change:** Move from "hand it to the next team without feedback" to ownership.

**Main benefits:** Faster delivery, increased reliability, better scalability, empowered teams.

> **[Diagram / Visual — (Slide 16)]:** A large infinity (∞) loop with "Dev" on the left half and "Ops" on the right half. The loop's stages, in order, are: Plan, Code, Build, Test, Publish (Release), Deploy, Operate, Monitor. Around the loop are supporting practices, each in a small card: Source code, Version control, Infrastructure as Code, Provisioning, Configuration management, Development, Automation, Quality control, Continuous Integration / Continuous Delivery (CI/CD), Visualizations, Logs, Virtualization, Containerization. Left side boxes: "You build it, you run it", "Automation and tools become essential", "Cultural change", and a "Main benefits" strip (Faster delivery, Increased reliability, Better scalability, Empowered teams). Core takeaway: development and operations form one continuous loop owned by the same team.

---

## 4.17 CI/CD Is Essential

(Slide 17)

- Continuous integration and continuous delivery pipelines are essential
- Enable fast, safe and independent deployments
- Support experimentation, rollback and version control

| Property | Description |
|---|---|
| Fast | Faster delivery of value |
| Safe | Automated tests and quality checks |
| Independent | Teams that deploy with confidence |
| Resilient | Easy rollback and canary deployments |

> **[Diagram / Visual — (Slide 17)]:** An infinity loop split into "CI — CONTINUOUS INTEGRATION" (left) and "CD — CONTINUOUS DELIVERY" (right). Stages around the loop: Code, Plan, Build, Test, Publish, Deploy, Operate, Measure. Four icons at the bottom correspond to the table above (Fast, Safe, Independent, Resilient). Core takeaway: CI/CD forms a continuous loop of building, testing, publishing, deploying, operating and measuring.

---

## 4.18 Infrastructure Ownership and Accountability

(Slide 18)

The right ownership model keeps teams focused, systems healthy and delivery predictable.

**Teams should own:**

| Ownership area | What it covers |
|---|---|
| Deployment pipelines | Automate, publish and manage deployments. |
| Infrastructure definitions | IaC, containers, etc. for consistent environments. |
| Monitoring and alerting | Ensure availability, performance and rapid problem detection. |

**Resulting benefits:** Faster delivery, more reliable systems, increased accountability, better performance.

> **Key point:** Give teams ownership where they have the right context and expertise. This strengthens accountability, speeds up delivery and improves reliability.

> **[Diagram / Visual — (Slide 18)]:** A central box labeled "TEAM OWNERSHIP" with three people icons above it. Three surrounding cards connect to it: "Deployment pipelines", "Infrastructure as Code", and "Monitoring and Alerting". To the right is a stack of servers with a cloud, and a checklist: Faster delivery, More reliable systems, Increased accountability, Better performance. Core takeaway: the team owns pipelines, infrastructure definitions and monitoring.

---

## Table of Contents

*This module introduces microservices architecture: its definition and characteristics, how it compares with monoliths, modular monoliths and SOA, its advantages and challenges, when to use it, and the organizational mindset, team structure, DevOps culture, CI/CD and ownership practices it requires.*

- [Chapter 4: Introduction to Microservices Architecture](#chapter-4-introduction-to-microservices-architecture)
  - [4.1 Chapter Title and Course Information](#41-chapter-title-and-course-information)
  - [4.2 What Are Microservices?](#42-what-are-microservices)
  - [4.3 Key Characteristics of Microservices](#43-key-characteristics-of-microservices)
  - [4.4 How Do Microservices Differ from Monoliths?](#44-how-do-microservices-differ-from-monoliths)
    - [4.4.1 Monolithic Architecture](#441-monolithic-architecture)
    - [4.4.2 Microservices Architecture](#442-microservices-architecture)
  - [4.5 What About Modular Monoliths?](#45-what-about-modular-monoliths)
  - [4.6 How Do Microservices Differ from SOA (Service-Oriented Architecture)?](#46-how-do-microservices-differ-from-soa-service-oriented-architecture)
    - [4.6.1 Service-Oriented Architecture (SOA)](#461-service-oriented-architecture-soa)
    - [4.6.2 Microservices Compared with SOA](#462-microservices-compared-with-soa)
  - [4.7 Architecture Evolution: Visual Overview](#47-architecture-evolution-visual-overview)
  - [4.8 Technology-Independent Nature of Microservices](#48-technology-independent-nature-of-microservices)
  - [4.9 Advantages of Microservices](#49-advantages-of-microservices)
  - [4.10 Challenges of Microservices](#410-challenges-of-microservices)
    - [4.10.1 Complexity](#4101-complexity)
    - [4.10.2 Distributed Data](#4102-distributed-data)
    - [4.10.3 Observability](#4103-observability)
    - [4.10.4 Operational Overhead](#4104-operational-overhead)
  - [4.11 When to Use Microservices](#411-when-to-use-microservices)
  - [4.12 When Not to Use Microservices](#412-when-not-to-use-microservices)
  - [4.13 Why Mindset Matters](#413-why-mindset-matters)
  - [4.14 Defining Service Boundaries](#414-defining-service-boundaries)
  - [4.15 Cross-Functional Teams, Autonomous Teams](#415-cross-functional-teams-autonomous-teams)
  - [4.16 DevOps Culture in Microservices](#416-devops-culture-in-microservices)
  - [4.17 CI/CD Is Essential](#417-cicd-is-essential)
  - [4.18 Infrastructure Ownership and Accountability](#418-infrastructure-ownership-and-accountability)
