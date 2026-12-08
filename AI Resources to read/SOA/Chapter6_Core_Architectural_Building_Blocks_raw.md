# Chapter 6: Core Architectural Building Blocks and Integration

**Source:** Chapter 6 course PDF (21 slides on 11 PDF pages), lecturer Mme Najla Allouche, ISET Bizerte, 2026/2027 (original in French; slides 14–21 are already in English).

---

## 6.1 Title Slide (Slide 1)

**Chapter 6: Core Architectural Building Blocks and Integration**

Mme Najla Allouche
ISET Bizerte 2026/2027

> **[Diagram / Visual — (Slide 1)]:** Decorative cover illustration: a central hexagonal "cube/network" icon surrounded by a ring of smaller hexagonal icons (a code window, a gear, a cloud, a bar chart, a database, a group of people), all connected by thin dotted lines. It conveys that the chapter covers the core building blocks of an architecture and how they integrate.

---

## 6.2 Service Discovery in Distributed Systems: Overview (Slide 2)

**Service Discovery in Distributed Systems**

*Why it matters, how it works, and the tools to use*

Core architectural building blocks and integration.

Four key ideas shown at the bottom of the slide:

- Dynamic service location
- Resilience and scalability
- Decouples clients from instances
- Enables greater agility

> **[Diagram / Visual — (Slide 2)]:** A magnifying glass over a database icon sits at the top, representing lookup. Below it is a central box labeled "Service Discovery". On its left is "Client / Consumer" (connected by a double-headed arrow); on its right is "Registry / Repository" (also double-headed). Three arrows go down from the Service Discovery box to three services: Service A (blue cube), Service B (green cube) and Service C (orange cube), each labeled "Instance 1". Takeaway: service discovery sits between clients, the registry and the service instances.

---

## 6.3 Why Service Discovery Matters (Slide 3)

**Why? Service discovery is important**

- In dynamic environments such as microservices and containers (e.g., Kubernetes), services are created, stopped or scaled according to need.
- Hard-coding IPs/ports is a problem — services must find other services reliably.
- Service discovery enables:
  - Location transparency
  - Dynamic scaling
  - Fault tolerance

**The three benefits (bottom of slide):**

| Benefit | Explanation |
|---|---|
| Location transparency | Services do not need to know where the others are located. |
| Dynamic scaling | New instances are discovered automatically. |
| Fault tolerance | Traffic is routed to healthy, available instances. |

> **[Diagram / Visual — (Slide 3)]:** Two panels side by side.
> **Static environment ("ENVIRONNEMENT STATIQUE") — hard-coded IPs:** Service A points with a dashed arrow to Service B (IP: 10.0.0.1). A red "X" under the arrow is labeled "Brittle & Fragile when the IP changes".
> **Dynamic environment ("ENVIRONNEMENT DYNAMIQUE"):** Service A calls "via IP" to Service B (IP: 10.0.0.X). Service B "registers itself" ("S'enregistre") with a Service Registry. Service B "queries" ("Interroge B") the registry and the registry "returns the IP" ("Renvoie l'IP") to Service A.
> Takeaway: with a registry, IP changes no longer break the system.

---

## 6.4 Traditional Approach vs. Service Discovery (Slide 4)

**Traditional approach vs. Service discovery**

*From static configuration to dynamic, self-registering services*

**Traditional approach (Before: monolith)**

- Static configuration files, hard-coded IPs
- Rigid coupling, hard to modify and evolve

**Discovery-based (After: microservices)**

- Services register themselves
- Others query a registry to discover and communicate

**Key advantages:** Loose coupling · Resilience · Scalability · Agility and flexibility

> **[Diagram / Visual — (Slide 4)]:** Left: two boxes separated by "VS." (traditional in red, discovery-based in green). Right, top panel "BEFORE: MONOLITH": a "Monolithic Application" box with a direct "internal call" arrow to an "Internal function/module" and a dashed line labeled "Single IP/unit" to "IP: 10.0.0.1". Right, bottom panel "AFTER: MICROSERVICES": Service A sends "Call B" to Service B; Service B "registers" with the "Discovery service"; Service A performs "Lookup B" in the discovery service, which returns "B's IP". Bottom bar lists the key advantages above.

---

## 6.5 Key Concepts of Service Discovery (Slide 5)

**Key concepts of service discovery**

- **Service registry:** Central database of the available service instances.
- **Service provider:** Registers itself in the registry.
- **Service consumer:** Looks up the service in the registry.
- **Health checks:** The registry keeps only healthy services.

**Why is it important?** Service discovery enables dynamic, resilient environments and loose coupling between services.

**Flow shown in the diagram:**

1. The service provider (Service B) registers itself ("S'enregistre") with the service registry (e.g., Consul / Eureka).
2. The provider sends a heartbeat signal (health check) to the registry.
3. The service consumer (Service A) looks up Service B in the registry.
4. The registry returns an IP/port (e.g., 10.0.0.2:8080).
5. The consumer sends a request directly to that address (call 10.0.0.2:8080).

Registry contents shown:

| Registry entry |
|---|
| Service B - 10.0.0.1:8080 |
| Service B - 10.0.0.2:8080 |
| Service B - 10.00.3:8080 [sic, as written on the slide] |
| ... |

Bottom badges: Dynamic service discovery · Fault tolerance and resilience · Scalable and elastic systems · Loose coupling between services.

> **[Diagram / Visual — (Slide 5)]:** Three columns: "Service provider (Service B)" on the left, "Service registry (Consul / Eureka)" with a "Registry" list in the center, and "Service consumer (Service A)" on the right. Arrows: provider → registry "Registers"; registry ⇢ provider "Heartbeat signal (health check)"; consumer → registry "Looks up Service B"; registry ⇢ consumer "Returns IP/Port (e.g., 10.0.0.2:8080)"; a long arrow from the consumer back to the provider labeled "Request (call 10.0.0.2:8080)". Registry entries have green check marks (healthy).

---

## 6.6 Client-Side Service Discovery (Slide 6)

**Service discovery — client-side**

- **The client queries the registry** to find an instance of the target service.
- **The client decides** which instance to call (client-side load balancing).
- **Example tools:** Netflix Eureka (Spring Cloud clients), DNS-based discovery.
- **Advantages:**
  - Simpler, avoids an extra hop
  - Direct control over load balancing
- **Disadvantages:**
  - Clients must know the registry logic
  - Updating every client is tedious

**The client is smart. It discovers, decides and connects.**

> **[Diagram / Visual — (Slide 6)]:** A "Service registry" box lists Service A 10.11.1:8080, Service B 10.11.2:8080, Service C 10.11.3:8080 [addresses as written on the slide]. Numbered steps: (1) "The client queries the registry for the service instances"; (2) "The registry returns the available instances" (dashed arrow back to the client); (3) "The client chooses an instance (client-side load balancing)", sending the request through an "API Gateway" icon to Service A (10.11.1:8080), Service B (10.11.2:8080) or Service C (10.11.3:8080). Takeaway: the logic of discovery and selection lives in the client.

---

## 6.7 Server-Side Service Discovery (Slide 7)

**Service discovery — server-side**

**How it works**

1. The client calls a load balancer or gateway, not the service directly.
2. The LB queries the registry and forwards the request.

**Advantages**

- Clients stay simple
- Centralized control of routing & retries

**Disadvantages**

- Extra network hop
- The load balancer is a new dependency

The load balancer or gateway acts on behalf of the clients and hides the service instances.

Bottom badges: Centralized routing · Centralized routing · Policy and security enforcement · Observability and monitoring.

> **[Diagram / Visual — (Slide 7)]:** "Client" sends a request to a box "Load balancer / API Gateway" ("Queries the registry and forwards the requests"). A dashed vertical double arrow connects the gateway with the "Service registry" ("Stores the available services and their instances") above it. From the gateway, arrows lead to Service A, Service B and Service C (each labeled "Instance(s)"). Takeaway: the load balancer/gateway performs discovery for the client.

---

## 6.8 Client-Side vs. Server-Side Service Discovery (Slide 8)

**Service discovery: client-side vs. server-side**

| Criterion | Client-side | Server-side |
|---|---|---|
| 1. Responsibility | The client handles the discovery logic. | The server or middleware handles discovery. |
| 2. Load balancing | Performed in the client. | Centralized load balancing. |
| 3. Complexity | More logic and configuration on the client side. | Simplified client, less dependent on the infrastructure. |

**Client-side discovery:** The client queries the registry, selects a service instance and calls via the gateway. Load balancing is performed in the client.

**Server-side discovery:** The gateway queries the registry, selects a service instance and routes the request. Load balancing is centralized.

Summary badges:

- **Client-side:** More client control, but more logic to manage.
- **Server-side:** Simpler clients, more infrastructure to maintain.
- **Choose according to** your needs, scale and operational model.

> **[Diagram / Visual — (Slide 8)]:** Two side-by-side panels. Left ("CLIENT-SIDE DISCOVERY", teal): Client has an arrow up to "Service registry" and another through an "API Gateway" to Service A, B, C. Right ("SERVER-SIDE DISCOVERY", blue): Client → API Gateway; the gateway has an arrow up to "Service registry" and arrows to Service A, B, C. Takeaway: the only difference is who queries the registry (client vs. gateway).

---

## 6.9 Visual Flow: Service Registration and Lookup (Slide 9)

**Visual flow — Service registration and lookup**

*Services register with the registry. Clients discover healthy instances via the API Gateway.*

Legend:

- Services register themselves.
- Unhealthy instances are removed.
- The client request triggers a lookup.
- The gateway returns only healthy instances.
- The request is routed to a healthy instance.

> **[Diagram / Visual — (Slide 9)]:** Top part (architecture): "Client" → "API Gateway". The gateway sends a "Request for a service" to the "Service Registry". Four service boxes register themselves ("Register", dashed arrows from each to the registry): Service A (Healthy, green), Service B (Unhealthy, red), Service B (Healthy, green), Service C (Healthy, green).
> Bottom part (sequence diagram) with participants Service B (instance 1), Service Registry, API Gateway, Service B (instance 2):
> 1. Service B (instance 1) registers and sends heartbeat signals to the registry; the registry replies ACK.
> 2. The health check fails on B1; the registry marks it as unhealthy and removes it from the registry.
> 3. The API Gateway sends a "Request for Service B" to the registry.
> 4. The registry "Returns only healthy instances (B2 only)".
> 5. The gateway forwards the request to Service B (instance 2).

---

## 6.10 DNS-Based Service Discovery (Slide 10)

**DNS-based service discovery**

- Uses standard DNS records.
- Often used in containerized environments.
- Kubernetes uses DNS-based service discovery via kube-dns or CoreDNS.

**Advantages:**

- Works with standard libraries / no extra code for discovery

**Disadvantages:**

- Limited TTL control / no health-check integration (unless extended)

**How it works:** the client queries DNS for a service name → DNS returns the IP addresses → the client calls the service via the API Gateway.

**Commonly used with:**

| Environment | Detail |
|---|---|
| Kubernetes | (kube-dns/CoreDNS) |
| Docker | Swarm |
| Cloud-native environments | Environments |

> **[Diagram / Visual — (Slide 10)]:** A "Client" box ("Looks up the service name, e.g., service-b.default.svc.cluster.local") sends a "DNS query" up to a "DNS server" ("Resolves service names to IP addresses"). The client then goes through an "API Gateway" to the "Discovered services": Service A 10.0.1.10:8080, Service B 10.0.1.11:8080, Service C 10.0.1.11:8080 [addresses as written on the slide].

---

## 6.11 Choosing the Right Approach (Slide 11)

**Choosing the right approach**

**Decision factors:**

- **Environment** (cloud, on-premises)
- **Programming** language and stack
- **Operational** additional load

**Remember:** Choose according to your environment, your level of control and your operational objectives.

**Decision tree (reconstructed):**

| Question | Answer | Result |
|---|---|---|
| Do you control all the clients? | No | Use server-side discovery |
| Do you control all the clients? | Yes → next question | — |
| Do you need centralized control of routing? | Yes | Use server-side discovery |
| Do you need centralized control of routing? | No | Use client-side discovery |

> **[Diagram / Visual — (Slide 11)]:** A flowchart starting at "Do you control all the clients?". The "Yes" branch leads to "Do you need centralized control of routing?", which splits into "Yes" → "Use server-side discovery" and "No" → "Use client-side discovery". The "No" branch of the first question leads directly to "Use server-side discovery". A light-blue "To remember" banner sits below.

---

## 6.12 Popular Tools for Service Discovery (Slide 12)

**Popular tools for service discovery**

| Category | Tools |
|---|---|
| 1. Client-side discovery | Netflix Eureka / Consul |
| 2. Server-side discovery | AWS ELB / Nginx, HAProxy |
| 3. DNS-based discovery | CoreDNS (Kubernetes) / AWS Route 53 |
| 4. Note on Kubernetes | Uses DNS-based discovery internally / automatic registration and routing of services |

Logos shown: Eureka, Consul, AWS ELB, NGINX, HAProxy, CoreDNS, Route 53, Kubernetes.

Diagram caption: Enables dynamic routing, scalability and high availability.

> **[Diagram / Visual — (Slide 12)]:** A "Service registry" ("Stores the service instances and metadata") connects with a dashed double arrow to a "Load balancer / gateway", labeled "Queries the registry to find healthy instances". The "Client" sends requests to the load balancer/gateway, which forwards them to Service A, Service B and Service C. A banner reads "Enables dynamic routing, scalability and high availability".

---

## 6.13 Summary: Service Discovery (Slide 13)

**To summarize**

- Service discovery for distributed systems.
- Choose client-side or server-side according to control and complexity.
- Tools: Consul, Eureka and DNS simplify service lookup.
- Discovery is linked to load balancing and resilience.

**Overview benefits:**

| Benefit | Explanation |
|---|---|
| Better scalability | Services adapt without interruption. |
| High availability | Traffic goes to healthy instances. |
| Resilient systems | Fast recovery after failure. |

Closing messages: *Effective service discovery enables adaptable, resilient, future-ready microservices.* · *Design with flexibility. Prepare for change.*

> **[Diagram / Visual — (Slide 13)]:** "OVERVIEW": Client → API Gateway / load balancer → Service A, B, C. On the right, a "Registry" lists Service A 10.0.0.1, Service B 10.0.2, Service C 10.0.3 [as written on the slide]. Arrows: "Register / signal" (double arrow between the services and the registry), "Discover" (dashed arrow from the gateway to the registry) and "Respond" (dashed arrow back to the gateway).

---

## 6.14 Section Title: API Gateway and Edge Services (Slide 14)

**API Gateway and Edge Services**

*Roles, Patterns, and Best Practices*

Core Architectural Building Blocks & Integration

Five topics: Security · Routing · Policy & Control · Observability · Edge Services

> **[Diagram / Visual — (Slide 14)]:** Section title slide with a horizontal chain of five circular icons connected by dotted lines: a shield/lock (Security), crossing arrows (Routing), a gear (Policy & Control), a bar chart with an arrow (Observability) and a cloud (Edge Services).

---

## 6.15 What Is an API Gateway? (Slide 15)

**What is an API Gateway?**

- **Single Entry Point:** Acts as a single entry point for client requests to multiple backend services.
- **Cross-Cutting Concerns:** Handles routing, authentication, rate limiting, and protocol translation.
- **Simplifies Backend Services:** Offloads cross-cutting concerns from backend services.

**Why API Gateway?**

- Centralized Security & Policy Enforcement
- Better Performance & Scalability
- Observability & Monitoring
- Simplifies Client Integrations

> **[Diagram / Visual — (Slide 15)]:** "Client" → "API Gateway" box listing Routing, Authentication, Rate Limiting, Protocol Translation, "..." → arrows to Service A, Service B and Service C (each labeled "Backend Service"). Takeaway: one gateway fronts all backend services and handles shared concerns.

---

## 6.16 Core Roles of an API Gateway (Slide 16)

**Core roles of an API Gateway**

- **Routing:** Directs incoming requests to appropriate backend services.
- **Rate Limiting:** Controls request traffic to prevent abuse and overload.
- **Authentication & Authorization:** Validates user identity and access rights.
- **Protocol Translation:** Converts requests/responses between formats (e.g., HTTP to gRPC).
- **Caching:** Improves performance by caching frequent responses.

API Gateway is the intelligent entry point that secures, optimizes, and simplifies access to your microservices.

> **[Diagram / Visual — (Slide 16)]:** Left column "Clients": Web App, Mobile App, Third-Party Apps. Center: "API Gateway" with modules Routing, Rate Limiting, Authentication & Authorization, Protocol Translation, Caching. Right column "Backend Services": User Service, Order Service, Payment Service, Inventory Service, Analytics Service. Dotted arrows run from clients to the gateway and from the gateway to each backend service.

---

## 6.17 Gateway vs. Backend-for-Frontend (BFF) (Slide 17)

**Gateway vs. Backend-for-Frontend (BFF)**

- **API Gateway:** Single gateway for all clients, handling generic cross-cutting concerns.
- **BFF:** Client-specific backend layers tailored for UI needs (e.g., mobile BFF, web BFF).
- **BFFs:** Provide tailored APIs, optimizing for client performance and experience.

**When to use what?**

- Use a single API Gateway for simplicity and common cross-cutting needs.
- Use BFFs when clients have unique requirements and need optimized experiences.

Takeaway: Better UX. Better Performance. Tailored for Every Client.

> **[Diagram / Visual — (Slide 17)]:** Two panels separated by "VS". Left, "Multiple BFFs (Client-Specific Backends)": Client 1, Client 2 and Client 3 each connect to their own "BFF for Client 1/2/3", and the BFFs connect to Service A and Service B. Right, "Single API Gateway (One Size for All)": Client 1, Client 2 and Client 3 all connect to one "API Gateway", which connects to Service A and Service B.

---

## 6.18 Common Gateway Anti-Patterns (Slide 18)

**Common gateway anti-patterns**

*Avoid these pitfalls to keep your gateway lightweight, secure, and scalable.*

| # | Anti-pattern | Description | Impact |
|---|---|---|---|
| 01 | Gateway as a Monolith | Adding too much business logic in the gateway, making it complex and hard to maintain. | Tight coupling, slower releases, and harder debugging. |
| 02 | Overloaded Gateway | Gateway becomes a bottleneck due to too many responsibilities. | Performance degradation and single point of failure. |
| 03 | Ignoring Security | Gateway lacks proper authentication/authorization, exposing backend risks. | Unauthorized access, data leaks, and compliance violations. |
| 04 | Poor Scalability | Gateway is not designed to scale with traffic demand. | High latency, request failures, and poor user experience. |

Takeaways:

- Keep the gateway thin, focused, secure, and scalable.
- Let it route, secure, and observe — not run your business logic.

> **[Diagram / Visual — (Slide 18)]:** Four numbered rows (01–04), each with an icon on the left (brick wall, overloaded speedometer, shield with lock, cloud with upload arrow), the anti-pattern and description in the middle, and a colored "Impact" panel on the right with its own icon. A banner at the bottom summarizes the two takeaways.

---

## 6.19 Visualizing API Gateway Integration in Request Flow (Slide 19)

**Visualizing API Gateway integration in request flow**

- **Step 1: Client sends request** — Client sends request to API Gateway.
- **Step 2: Gateway authenticates and applies rate limiting** — Gateway authenticates the client and applies rate limiting & policies.
- **Step 3: Gateway routes request to appropriate backend service** — Gateway routes request to the appropriate backend service or BFF.
- **Step 4: Backend responds through the gateway to client** — Backend processes the request and the response is returned to client through the gateway.

**Key Takeaway:** The API Gateway is the single entry point that secures, controls, and intelligently routes requests while shielding backend services. (Secure · Controlled · Routed · Scalable)

> **[Diagram / Visual — (Slide 19)]:** Sequence diagram with five participants: Client, API Gateway, Auth Service, Rate Limiter, Backend Service. Flow:
> 1. Client → API Gateway: "Request /api/resource".
> 2. API Gateway → Auth Service: "Validate Token".
> 3. Auth Service returns "[Auth Success]" (Valid).
> 4. Within an "alt" block: API Gateway → Rate Limiter: "Check quota".
> 5. Rate Limiter returns "[Within Limit]".
> 6. API Gateway → Backend Service: "Forward request"; Backend Service returns "Response"; the gateway returns "Response" to the client.
> 7. Alternative branch "[Rate Limit Exceeded]": Rate Limiter returns "Blocked"; the gateway returns "429 Too Many Requests" to the client.
> 8. Alternative branch "[Auth Failed]": Auth Service returns "Invalid"; the gateway returns "401 Unauthorized" to the client.

---

## 6.20 Benefits of Using API Gateway and Edge Services (Slide 20)

**Benefits of using API Gateway and Edge Services**

1. Centralized control over API traffic.
2. Improved security and compliance.
3. Simplifies client applications by offloading common logic.
4. Enables protocol and data transformation.
5. Facilitates monitoring and analytics at the edge.
6. Real-world examples and tools:
   - Popular API Gateway tools: Kong, NGINX, AWS API Gateway, Apigee, Envoy
   - BFF patterns used in large-scale applications (Netflix, Airbnb, etc.)

**Popular API Gateway tools:** Kong, NGINX, AWS API Gateway, Apigee, Envoy.

**BFF patterns used by:** Netflix, Airbnb.

> **[Diagram / Visual — (Slide 20)]:** "Clients" (Web, Mobile, Partners, IoT) → "API Gateway (Edge Services)" box listing Routing, Authentication, Rate Limiting, Protocol Conversion, Data Transformation, Caching, Monitoring & Analytics → "Backend Services": Service A (Users), Service B (Orders), Service C (Payments). A bottom strip shows the logos of the popular gateway tools and, separately, the Netflix and Airbnb logos.

---

## 6.21 Summary: API Gateway and Key Takeaways (Slide 21)

**Summary & key takeaways**

- API Gateways are critical edge components managing routing, security, and traffic control.
- BFFs tailor backend APIs for specific client needs, enhancing UX and performance.
- Avoid gateway anti-patterns by keeping concerns separated and ensuring scalability.
- **What's next:** Service Communication Patterns

**Key Idea:** Build gateways smartly, tailor experiences with BFFs, and keep architecture clean, scalable, and future-ready.

> **[Diagram / Visual — (Slide 21)]:** Three client icons (laptop, mobile phone, globe/web) connect through a central "API Gateway" device (lock/shield icon) to four backend services: User Service, Order Service, Payment Service and Analytics Service.

---

## Table of Contents

*This module introduces service discovery (client-side, server-side and DNS-based) in distributed systems, then covers the API Gateway and Edge Services pattern, including the Backend-for-Frontend alternative, anti-patterns, request flow and benefits.*

- [Chapter 6: Core Architectural Building Blocks and Integration](#chapter-6-core-architectural-building-blocks-and-integration)
  - [6.1 Title Slide (Slide 1)](#61-title-slide-slide-1)
  - [6.2 Service Discovery in Distributed Systems: Overview (Slide 2)](#62-service-discovery-in-distributed-systems-overview-slide-2)
  - [6.3 Why Service Discovery Matters (Slide 3)](#63-why-service-discovery-matters-slide-3)
  - [6.4 Traditional Approach vs. Service Discovery (Slide 4)](#64-traditional-approach-vs-service-discovery-slide-4)
  - [6.5 Key Concepts of Service Discovery (Slide 5)](#65-key-concepts-of-service-discovery-slide-5)
  - [6.6 Client-Side Service Discovery (Slide 6)](#66-client-side-service-discovery-slide-6)
  - [6.7 Server-Side Service Discovery (Slide 7)](#67-server-side-service-discovery-slide-7)
  - [6.8 Client-Side vs. Server-Side Service Discovery (Slide 8)](#68-client-side-vs-server-side-service-discovery-slide-8)
  - [6.9 Visual Flow: Service Registration and Lookup (Slide 9)](#69-visual-flow-service-registration-and-lookup-slide-9)
  - [6.10 DNS-Based Service Discovery (Slide 10)](#610-dns-based-service-discovery-slide-10)
  - [6.11 Choosing the Right Approach (Slide 11)](#611-choosing-the-right-approach-slide-11)
  - [6.12 Popular Tools for Service Discovery (Slide 12)](#612-popular-tools-for-service-discovery-slide-12)
  - [6.13 Summary: Service Discovery (Slide 13)](#613-summary-service-discovery-slide-13)
  - [6.14 Section Title: API Gateway and Edge Services (Slide 14)](#614-section-title-api-gateway-and-edge-services-slide-14)
  - [6.15 What Is an API Gateway? (Slide 15)](#615-what-is-an-api-gateway-slide-15)
  - [6.16 Core Roles of an API Gateway (Slide 16)](#616-core-roles-of-an-api-gateway-slide-16)
  - [6.17 Gateway vs. Backend-for-Frontend (BFF) (Slide 17)](#617-gateway-vs-backend-for-frontend-bff-slide-17)
  - [6.18 Common Gateway Anti-Patterns (Slide 18)](#618-common-gateway-anti-patterns-slide-18)
  - [6.19 Visualizing API Gateway Integration in Request Flow (Slide 19)](#619-visualizing-api-gateway-integration-in-request-flow-slide-19)
  - [6.20 Benefits of Using API Gateway and Edge Services (Slide 20)](#620-benefits-of-using-api-gateway-and-edge-services-slide-20)
  - [6.21 Summary: API Gateway and Key Takeaways (Slide 21)](#621-summary-api-gateway-and-key-takeaways-slide-21)
