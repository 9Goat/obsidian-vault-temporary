---
title: "05: API Gateway and Edge Services"
type: exam-note
course: SOA
module: Chapter 6 - Core Architectural Building Blocks and Integration
status: to-study
confidence: low
source: Chapter6_Core_Architectural_Building_Blocks_raw.md
source_section: "Sections 6.14–6.21 (Slides 14–21)"
tags:
  - exam-prep
  - soa
  - api-gateway
  - bff
---

# 05: API Gateway and Edge Services

**Course:** SOA & Microservices Architecture — Mme Najla Allouche, ISET Bizerte (2026/2027)  
**Overview:** This note covers the API Gateway and Edge Services pattern: its definition, core cross-cutting roles, comparison with Backend-for-Frontend (BFF), common gateway anti-patterns, end-to-end request flow, benefits, and industry tools.

## Quick Navigation
- [[#6.14–6.15 What Is an API Gateway?]]
- [[#6.16 Core Roles of an API Gateway]]
- [[#6.17 API Gateway vs. Backend-for-Frontend (BFF)]]
- [[#6.18 Common Gateway Anti-Patterns]]
- [[#6.19 Visualizing API Gateway Integration in Request Flow]]
- [[#6.20–6.21 Benefits, Tools, and Summary]]
- [[#Worked Examples]]
- [[#Active Recall Self-Quiz]]

---

## 6.14–6.15 What Is an API Gateway?

**Five Edge Service Topics (Slide 14):** Security · Routing · Policy & Control · Observability · Edge Services.

> [!info] Definition: API Gateway
> An **API Gateway** is a **single entry point** for client requests to multiple backend services. It handles **cross-cutting concerns** (routing, authentication, rate limiting, protocol translation) and offloads them from backend microservices.
^def-api-gateway

**Why Use an API Gateway?**
- Centralized Security & Policy Enforcement
- Better Performance & Scalability
- Observability & Monitoring
- Simplifies Client Integrations

---

## 6.16 Core Roles of an API Gateway

1. **Routing:** Directs incoming requests to appropriate backend services (often combined with [[04_Service_Discovery_in_Distributed_Systems|04: Service Discovery]]).
2. **Rate Limiting:** Controls request traffic to prevent abuse and overload.
3. **Authentication & Authorization:** Validates user identity and access rights (see [[08_Web_Security_Auth_Models_and_JWT|08: Auth Models & JWT]]).
4. **Protocol Translation:** Converts requests/responses between formats (e.g., HTTP to gRPC).
5. **Caching:** Improves performance by caching frequent responses.

```mermaid
flowchart LR
    subgraph Clients
        W[Web App]
        M[Mobile App]
        T[Third-Party Apps]
    end
    GW["API Gateway<br/>Routing | Rate Limiting | Auth | Protocol Translation | Caching"]
    subgraph Backend Services
        S1[User Service]
        S2[Order Service]
        S3[Payment Service]
        S4[Inventory Service]
        S5[Analytics Service]
    end
    W & M & T --> GW
    GW --> S1 & S2 & S3 & S4 & S5
```

---

## 6.17 API Gateway vs. Backend-for-Frontend (BFF)

| Aspect          | Single API Gateway                        | Backend-for-Frontend (BFF)                                                           |
| :-------------- | :---------------------------------------- | :----------------------------------------------------------------------------------- |
| **Structure**   | **Single gateway** for all clients        | **Client-specific** backend layers tailored for UI needs (e.g., mobile BFF, web BFF) |
| **Focus**       | Generic cross-cutting concerns            | Tailored APIs optimizing client performance and UX                                   |
| **When to use** | Simplicity and common cross-cutting needs | Clients have unique requirements and need optimized experiences                      |

*Real-world BFF adopters (Slide 20):* **Netflix**, **Airbnb**.

> [!note]- Diagram Description (Slide 17 — Multiple BFFs vs. Single API Gateway)
> - **Left (Multiple BFFs):** Client 1 → `BFF for Client 1`, Client 2 → `BFF for Client 2`, Client 3 → `BFF for Client 3`; each BFF connects to Service A and Service B.
> - **Right (Single API Gateway):** Client 1, Client 2, Client 3 all connect to one `API Gateway`, which connects to Service A and Service B.

---

## 6.18 Common Gateway Anti-Patterns

*Keep the gateway thin, focused, secure, and scalable. Let it route, secure, and observe — not run your business logic.*

| # | Anti-Pattern | Description | Impact |
| :--- | :--- | :--- | :--- |
| **01** | **Gateway as a Monolith** | Adding too much **business logic** in the gateway, making it complex and hard to maintain. | Tight coupling, slower releases, and harder debugging. |
| **02** | **Overloaded Gateway** | Gateway becomes a **bottleneck** due to too many responsibilities. | Performance degradation and **single point of failure (SPOF)**. |
| **03** | **Ignoring Security** | Gateway lacks proper authentication/authorization, exposing backend risks. | Unauthorized access, data leaks, and compliance violations. |
| **04** | **Poor Scalability** | Gateway is not designed to scale with traffic demand. | High latency, request failures, and poor user experience. |

> [!warning] Exam Trap / Edge Case: Business Logic in the Gateway
> **Wrong intuition:** "Since the API Gateway already intercepts every request, let's put order validation and pricing rules inside it to save a hop."  
> **Correct fact:** Putting business logic inside the gateway turns it into the **Gateway as a Monolith** anti-pattern — causing tight coupling, slower releases, and harder debugging.

---

## 6.19 Visualizing API Gateway Integration in Request Flow

**4-Step Request Flow (Slide 19):**
1. **Client sends request** to API Gateway (`/api/resource`).
2. **Gateway authenticates and applies rate limiting** & policies.
3. **Gateway routes request** to the appropriate backend service or BFF.
4. **Backend responds** through the gateway to the client.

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

---

## 6.20–6.21 Benefits, Tools, and Summary

**Benefits of API Gateway & Edge Services:**
1. Centralized control over API traffic.
2. Improved security and compliance.
3. Simplifies client applications by offloading common logic.
4. Enables protocol and data transformation.
5. Facilitates monitoring and analytics at the edge.

**Popular API Gateway Tools:** **Kong**, **NGINX**, **AWS API Gateway**, **Apigee**, **Envoy**.

- **What's next:** Service Communication Patterns (see [[06_Synchronous_and_Asynchronous_Communication|06: Sync & Async Communication]]).

---

## Worked Examples

> [!example]- Worked Example: Diagnosing Request Failure Codes at the API Gateway
> **Problem:** During load testing, a mobile client receives HTTP `401 Unauthorized` on some requests and HTTP `429 Too Many Requests` on others, without the Backend Service logs showing any incoming traffic. Explain what is happening at the API Gateway.
>
> **Solution:**
> Both responses are generated **at the edge by the API Gateway** before reaching the Backend Service:
> - **`401 Unauthorized`:** In Step 2, the API Gateway called the **Auth Service** to validate the token, which returned `Invalid` (Auth Failed branch).
> - **`429 Too Many Requests`:** The token was valid, so the Gateway checked the **Rate Limiter** quota, which returned `Blocked` (Rate Limit Exceeded branch).
> This demonstrates how the API Gateway shields backend services from unauthorized and abusive traffic.

---

## Active Recall Self-Quiz

> [!question]- Q1: What are the five core roles of an API Gateway?
> **Answer:** **Routing**, **Rate Limiting**, **Authentication & Authorization**, **Protocol Translation** (e.g., HTTP to gRPC), and **Caching**.

> [!question]- Q2: When should you choose a Backend-for-Frontend (BFF) pattern instead of a single "one-size-fits-all" API Gateway?
> **Answer:** Choose **BFFs** when different clients (e.g., Mobile vs. Web vs. Third-Party) have **unique UI/data requirements** and need tailored APIs to optimize payload size, performance, and user experience. Use a single API Gateway when simplicity and shared cross-cutting concerns are sufficient.

> [!question]- Q3: Why is the "Gateway as a Monolith" anti-pattern dangerous in a microservices architecture?
> **Answer:** Embedding business logic into the API Gateway creates **tight coupling** between services and the gateway, slows down independent releases, and makes debugging much harder—defeating the core benefits of microservices.

> [!question]- Q4: In the API Gateway request flow, in what order are Authentication and Rate Limiting checked, and what HTTP status codes are returned if each fails?
> **Answer:** First **Authentication** is checked via the Auth Service (failure returns **`401 Unauthorized`**); if valid, **Rate Limiting** checks the quota (exceeding it returns **`429 Too Many Requests`**) before forwarding to the backend service.
