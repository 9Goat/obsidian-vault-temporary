---
title: SOA and Microservices Architecture - Master MOC
type: moc
scope: course
course: SOA
tags:
  - moc
  - course
  - exam-prep
  - soa
---

# SOA and Microservices Architecture — Master MOC

Master index for the **SOA & Microservices Architecture** exam study guide (ISET Bizerte 2026/2027, Mme Najla Allouche), covering all 5 source documents in `AI Resources to read/SOA/`.

For earlier foundational notes (Services, HTTP, REST, WADL, Distributed Systems), see [[SOA]].

---

## Syllabus

| Module | Chapter Note | Key Topics | Status |
| :--- | :--- | :--- | :--- |
| **Chapter 4 (Part 1)** | [[01_Introduction_to_Microservices_Architecture\|01: Introduction to Microservices]] | Microservices definition, Monolith vs. Modular Monolith vs. SOA vs. Microservices, architecture evolution, polyglot stacks, advantages, challenges, when to use/avoid | `to-study` |
| **Chapter 4 (Part 2)** | [[02_Microservices_Mindset_Teams_and_DevOps\|02: Mindset, Teams & DevOps]] | Mindset, service boundaries, cross-functional autonomous teams, DevOps ("You build it, you run it"), CI/CD properties, infrastructure ownership | `to-study` |
| **Chapter 5** | [[03_Functional_Design_SRP_and_DDD\|03: Functional Design — SRP & DDD]] | Single Responsibility Principle (SRP), Tactical DDD (Entities, Value Objects, Aggregates, Repositories, Domain Services, Events), Strategic DDD (Core/Supporting/Generic subdomains, Bounded Contexts, Context Mapping) | `to-study` |
| **Chapter 6 (Part 1)** | [[04_Service_Discovery_in_Distributed_Systems\|04: Service Discovery]] | Service Registry & health checks, Client-Side vs. Server-Side discovery, registration/lookup flow, DNS-based discovery (CoreDNS/K8s), decision tree, Eureka/Consul/ELB/NGINX | `to-study` |
| **Chapter 6 (Part 2)** | [[05_API_Gateway_and_Edge_Services\|05: API Gateway & Edge Services]] | API Gateway roles (routing, rate limiting, auth, protocol translation, caching), Gateway vs. BFF, 4 anti-patterns, request flow (`401`/`429`), Kong/NGINX/Envoy | `to-study` |
| **Communication (Part 1)** | [[06_Synchronous_and_Asynchronous_Communication\|06: Sync & Async Communication]] | Sync vs. Async, `FeignClient`, `RestTemplate` (deprecated in Spring 7 → `RestClient`/`WebClient`), Req/Resp vs. Fire-and-Forget & Pub/Sub, Topologies, HTTP vs. Kafka, JMS vs. RabbitMQ vs. Kafka, decision flowcharts | `to-study` |
| **Communication (Part 2)** | [[07_Service_Coordination_Choreography_vs_Orchestration\|07: Choreography vs. Orchestration]] | Distributed workflow coordination, Choreography (event-driven, event storms), Orchestration (central controller, SPOF, compensations), e-commerce comparison, decision tree | `to-study` |
| **Security (Part 1)** | [[08_Web_Security_Auth_Models_and_JWT\|08: Auth Models, Crypto & JWT]] | Monolith vs. SOA security, SSO & Keycloak, Stateful vs. Stateless auth, asymmetric crypto (signing vs. encryption), RSA vs. HMAC, Base64, JWT structure & claims | `to-study` |
| **Security (Part 2)** | [[09_CSRF_CORS_OAuth2_and_OIDC\|09: CSRF, CORS, OAuth2 & OIDC]] | CSRF attack & Synchronizer Token defense, CORS `OPTIONS` preflight, OAuth2 flows (Implicit, Auth Code, PKCE), OIDC (ID/Access/Refresh tokens & local JWT verification) | `to-study` |
| **Exam Review** | [[10_SOA_Exam_Review_QA_and_Cheat_Sheet\|10: Exam Review, Cheat Sheet & Q&A]] | Master summary tables, architecture comparison matrix, top 10 exam traps, and 20-question active recall bank | `to-study` |

---

## Exam Checklist

- [ ] Compare **Monolith**, **Modular Monolith**, **SOA** (ESB, coarse-grained), and **Microservices** (smart endpoints, fine-grained).
- [ ] Explain why **mindset**, **cross-functional teams**, **DevOps**, and **CI/CD** are mandatory for microservices.
- [ ] Apply **SRP** and **DDD** (Entities vs. Value Objects vs. Aggregates; Core/Supporting/Generic subdomains; Bounded Contexts & Context Mapping).
- [ ] Distinguish **Client-Side**, **Server-Side**, and **DNS-Based** Service Discovery and trace the health-check/lookup flow.
- [ ] List the 5 roles of an **API Gateway**, compare it with **BFF**, and identify the **4 Gateway Anti-Patterns**.
- [ ] Choose between **Synchronous** (`FeignClient`, `RestClient`, `WebClient`) and **Asynchronous** (RabbitMQ, Kafka, JMS) communication using the decision trees.
- [ ] Contrast **Choreography** vs. **Orchestration** (especially for compensating transactions / rollbacks vs. event decoupling).
- [ ] Contrast **Stateful** vs. **Stateless (JWT)** auth, explain **Asymmetric Signing vs. Encryption**, and decode **JWT Header/Payload/Signature** + 7 Registered Claims.
- [ ] Trace **CSRF** (and Synchronizer Token), **CORS `OPTIONS` preflight**, **OAuth2 Authorization-Code Flow**, and **OIDC**.
- [ ] Review the **Top 10 Exam Traps** and test yourself on the **20 Master Active Recall Questions** in [[10_SOA_Exam_Review_QA_and_Cheat_Sheet|10: Exam Review, Cheat Sheet & Q&A]].
- [ ] Complete all Active Recall Self-Quizzes across notes `01`–`09`.

---

## Definition & Concept Index

- **Architecture & Design (`01`–`03`):**
  - [[01_Introduction_to_Microservices_Architecture#^def-microservice|Microservice]]
  - [[01_Introduction_to_Microservices_Architecture#^def-modular-monolith|Modular Monolith]]
  - [[03_Functional_Design_SRP_and_DDD#^def-srp|Single Responsibility Principle (SRP)]]
  - [[03_Functional_Design_SRP_and_DDD#^def-bounded-context|Bounded Context]]
  - [[03_Functional_Design_SRP_and_DDD#^def-context-mapping|Context Mapping]]
- **Building Blocks & Integration (`04`–`05`):**
  - [[04_Service_Discovery_in_Distributed_Systems#^def-service-registry|Service Registry]]
  - [[04_Service_Discovery_in_Distributed_Systems#^def-client-side-discovery|Client-Side Service Discovery]]
  - [[04_Service_Discovery_in_Distributed_Systems#^def-server-side-discovery|Server-Side Service Discovery]]
  - [[05_API_Gateway_and_Edge_Services#^def-api-gateway|API Gateway]]
- **Communication & Coordination (`06`–`07`):**
  - [[06_Synchronous_and_Asynchronous_Communication#^def-sync-comm|Synchronous Communication]]
  - [[06_Synchronous_and_Asynchronous_Communication#^def-feignclient|FeignClient]]
  - [[06_Synchronous_and_Asynchronous_Communication#^def-resttemplate|RestTemplate]]
  - [[06_Synchronous_and_Asynchronous_Communication#^def-async-comm|Asynchronous Communication]]
  - [[06_Synchronous_and_Asynchronous_Communication#^def-messaging|Messaging Solutions]]
  - [[07_Service_Coordination_Choreography_vs_Orchestration#^def-choreography|Choreography]]
  - [[07_Service_Coordination_Choreography_vs_Orchestration#^def-orchestration|Orchestration]]
- **Web Security, OAuth2 & OIDC (`08`–`09`):**
  - [[08_Web_Security_Auth_Models_and_JWT#^def-sso|Single Sign-On (SSO)]]
  - [[08_Web_Security_Auth_Models_and_JWT#^def-hashing|Hashing]]
  - [[08_Web_Security_Auth_Models_and_JWT#^def-encoding|Encoding]]
  - [[09_CSRF_CORS_OAuth2_and_OIDC#^def-csrf|Cross-Site Request Forgery (CSRF)]]
  - [[09_CSRF_CORS_OAuth2_and_OIDC#^def-oauth2|OAuth2]]
  - [[09_CSRF_CORS_OAuth2_and_OIDC#^def-oidc|OpenID Connect (OIDC)]]
