---
title: "04: Service Discovery in Distributed Systems"
type: exam-note
course: SOA
module: Chapter 6 - Core Architectural Building Blocks and Integration
status: to-study
confidence: low
source: Chapter6_Core_Architectural_Building_Blocks_raw.md
source_section: "Sections 6.1–6.13 (Slides 1–13)"
tags:
  - exam-prep
  - soa
  - service-discovery
  - distributed-systems
---

# 04: Service Discovery in Distributed Systems

**Course:** SOA & Microservices Architecture — Mme Najla Allouche, ISET Bizerte (2026/2027)  
**Overview:** This note covers Service Discovery in distributed systems: why hard-coded IPs fail in dynamic container/cloud environments, core registry and health-check mechanics, Client-Side vs. Server-Side discovery, DNS-based discovery, decision criteria, and popular tools.

## Quick Navigation
- [[#6.1–6.4 Why Service Discovery Matters]]
- [[#6.5 Key Concepts & Registration Flow]]
- [[#6.6 Client-Side Service Discovery]]
- [[#6.7 Server-Side Service Discovery]]
- [[#6.8 Client-Side vs. Server-Side Comparison]]
- [[#6.9 Visual Flow: Registration, Health Checks, and Lookup]]
- [[#6.10 DNS-Based Service Discovery]]
- [[#6.11–6.12 Choosing an Approach & Popular Tools]]
- [[#6.13 Summary]]
- [[#Worked Examples]]
- [[#Active Recall Self-Quiz]]

---

## 6.1–6.4 Why Service Discovery Matters

In dynamic environments such as microservices and containers (e.g., Kubernetes), services are created, stopped, or scaled according to need. **Hard-coding IPs/ports is brittle** — services must find other services reliably.

**Core Ideas:** Dynamic service location · Resilience and scalability · Decouples clients from instances · Enables greater agility.

| Benefit | Explanation |
| :--- | :--- |
| **Location transparency** | Services do not need to know where the others are located. |
| **Dynamic scaling** | New instances are discovered automatically. |
| **Fault tolerance** | Traffic is routed to healthy, available instances. |

### Traditional Approach vs. Service Discovery (Slide 4)
- **Traditional approach (Before: Monolith):** Static configuration files, hard-coded IPs, rigid coupling, hard to modify and evolve.
- **Discovery-based (After: Microservices):** Services register themselves; others query a registry to discover and communicate.
- **Key advantages:** Loose coupling · Resilience · Scalability · Agility and flexibility.

> [!note]- Diagram Descriptions (Slides 1–4)
> - **Slide 1–2:** Service Discovery sits between **Client / Consumer**, **Registry / Repository**, and service instances (**Service A, B, C**).
> - **Slide 3:** *Static environment* (hard-coded IP `10.0.0.1` → brittle & fragile when IP changes) vs. *Dynamic environment* (Service B registers with Service Registry; Service A queries registry and gets current IP `10.0.0.X`).
> - **Slide 4:** Before (Monolith with internal call on single IP `10.0.0.1`) vs. After (Microservices where Service B registers with Discovery service and Service A performs `Lookup B`).

---

## 6.5 Key Concepts & Registration Flow

> [!info] Definition: Service Registry
> A **Service Registry** is a central database of the available (and healthy) service instances and their network locations (IP/port).
^def-service-registry

- **Service provider:** Registers itself in the registry.
- **Service consumer:** Looks up the target service in the registry.
- **Health checks:** The registry keeps only healthy services (via heartbeat signals).

**5-Step Flow (Slide 5):**
1. Service provider (**Service B**) registers itself with the **Service Registry** (e.g., Consul / Eureka).
2. The provider sends a **heartbeat signal** (health check) to the registry.
3. Service consumer (**Service A**) looks up Service B in the registry.
4. The registry returns an IP/port (e.g., `10.0.0.2:8080`).
5. The consumer sends a request directly to that address (`call 10.0.0.2:8080`).

*Example Registry Entries (Slide 5):* `Service B - 10.0.0.1:8080`, `Service B - 10.0.0.2:8080`, `Service B - 10.00.3:8080` *(sic, as written on slide)*.

---

## 6.6 Client-Side Service Discovery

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

---

## 6.7 Server-Side Service Discovery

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

---

## 6.8 Client-Side vs. Server-Side Comparison

| Criterion | Client-Side | Server-Side |
| :--- | :--- | :--- |
| **1. Responsibility** | The **client** handles the discovery logic. | The **server or middleware** (LB/Gateway) handles discovery. |
| **2. Load balancing** | Performed **in the client**. | **Centralized** load balancing. |
| **3. Complexity** | More logic and configuration on the **client side**. | **Simplified client**, less dependent on infrastructure. |

> [!warning] Exam Trap / Edge Case: Who Queries the Registry?
> In **both** patterns, services still register with the Service Registry. The **only** architectural difference is **who queries the registry and chooses the instance**: the **Client** (Client-Side) vs. the **Load Balancer / API Gateway** (Server-Side).

---

## 6.9 Visual Flow: Registration, Health Checks, and Lookup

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

*(Slide 9 Legend: Services register themselves → Unhealthy instances are removed → Client request triggers lookup → Gateway receives only healthy instances → Request is routed to a healthy instance.)*

---

## 6.10 DNS-Based Service Discovery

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

> [!warning] Exam Trap / Edge Case: DNS TTL & Stale IPs
> Because DNS relies on **TTL (Time-To-Live)** caching and lacks native application health-check integration unless extended, clients may briefly cache stale IP addresses when instances scale down or fail.

---

## 6.11–6.12 Choosing an Approach & Popular Tools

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

### Popular Tools (Slide 12)

| Category | Tools |
| :--- | :--- |
| **1. Client-side discovery** | Netflix Eureka / Consul |
| **2. Server-side discovery** | AWS ELB / NGINX, HAProxy |
| **3. DNS-based discovery** | CoreDNS (Kubernetes) / AWS Route 53 |
| **4. Note on Kubernetes** | Uses DNS-based discovery internally / automatic registration and routing of services |

---

## 6.13 Summary

| Benefit | Explanation |
| :--- | :--- |
| **Better scalability** | Services adapt without interruption. |
| **High availability** | Traffic goes to healthy instances. |
| **Resilient systems** | Fast recovery after failure. |

*Key Takeaways:* Choose client-side or server-side according to control and complexity. Discovery is tightly linked to load balancing and resilience.

---

## Worked Examples

> [!example]- Worked Example: Selecting a Discovery Strategy for Polyglot Clients
> **Problem:** Your platform exposes microservices to external mobile apps, third-party partner integrations, and internal web apps written in Python, Java, and Go. You also need centralized retry policies and security enforcement. Should you choose Client-Side or Server-Side discovery?
>
> **Solution:**
> **Use Server-Side Service Discovery.**
> 1. You do **not** control all the clients (external mobile & third-party apps) — the decision tree immediately points to **Server-Side Discovery**.
> 2. Even for internal polyglot services (Python, Java, Go), maintaining registry/load-balancing logic in every language's client is tedious.
> 3. You require **centralized control of routing, retries, and security**, which a Load Balancer / API Gateway (e.g., NGINX, AWS ELB, HAProxy) provides out of the box.

---

## Active Recall Self-Quiz

> [!question]- Q1: What happens in the Service Registry when a service instance stops sending heartbeat signals?
> **Answer:** The health check fails, so the Service Registry marks that instance as **unhealthy** and removes it from the list of active instances. Subsequent lookups return only healthy instances, ensuring fault tolerance.

> [!question]- Q2: What is the main trade-off between Client-Side and Server-Side Service Discovery?
> **Answer:** **Client-Side** avoids an extra network hop and gives clients direct control over load balancing, but couples clients to registry logic (harder to update across languages). **Server-Side** keeps clients simple and centralizes routing/security, at the cost of an extra network hop and maintaining the load balancer/gateway dependency.

> [!question]- Q3: Why might DNS-based discovery alone be insufficient without health-check extensions?
> **Answer:** Standard DNS has **limited TTL control** (clients may cache outdated IPs) and **no built-in health-check integration** unless extended by an orchestrator (like Kubernetes).

> [!question]- Q4: According to the Slide 11 decision tree, when is Client-Side Discovery appropriate?
> **Answer:** Only when **both** conditions hold: (1) you control all the clients, **and** (2) you do **not** need centralized control of routing.
