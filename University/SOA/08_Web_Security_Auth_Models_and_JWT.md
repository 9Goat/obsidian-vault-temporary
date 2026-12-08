---
title: "08: Web Security, Authentication Models, Cryptography, and JWT"
type: exam-note
course: SOA
module: Web Application Security with OAuth2 and Keycloak
status: to-study
confidence: low
source: Keycloak_OAuth2_Course_raw.md
source_section: "Sections 1.1–4.2 (Slides 1–11)"
tags:
  - exam-prep
  - soa
  - security
  - jwt
  - keycloak
---

# 08: Web Security, Authentication Models, Cryptography, and JWT

**Course:** SOA & Microservices Architecture (Document dated 17/11/2025)  
**Overview:** This note covers securing monolithic vs. distributed SOA/microservices applications, Single Sign-On (SSO) and Authentication Servers (Keycloak), Stateful vs. Stateless authentication, asymmetric cryptography, RSA vs. HMAC hashing, Base64 encoding, and the anatomy and claims of JSON Web Tokens (JWT).

## Quick Navigation
- [[#1.1–1.3 Monolithic vs. Distributed SOA Security & SSO]]
- [[#1.4 Authentication Servers & Why Keycloak]]
- [[#2.1 Authentication Models: Stateful vs. Stateless]]
- [[#2.2 JWT Generation and Verification]]
- [[#3.1–3.2 Asymmetric Cryptography & Hashing (RSA vs. HMAC)]]
- [[#3.3 Encoding and Base64]]
- [[#4.1–4.2 JWT Structure & Claims]]
- [[#Worked Examples]]
- [[#Active Recall Self-Quiz]]

---

## 1.1–1.3 Monolithic vs. Distributed SOA Security & SSO

### Securing Monolithic Applications (Slide 2)
In a monolith, HTML clients (`HTTP, HTML`) and React/Angular/Mobile clients (`REST: HTTP, JSON`) connect to a single **Application Server** (Web Layer, Business Layer, Data Access Layer) backed by one **SGBD** (DBMS).

Session- and cookie-based security (e.g., Spring Security + Thymeleaf) handles:
- Secure cookie management (against **Cross-Site Scripting, XSS**)
- Protection against **CSRF** (**Cross-Site Request Forgery**)
- Session security (expiration and secure storage)
- Authorization management (roles)
- Protection against brute-force attacks (limiting attempts)
- HTTPS everywhere

### Securing Distributed Service-Oriented Architectures (Slide 3)
Clients call a single **API Gateway** over REST; authentication is centralized in a dedicated **Authentication Server** (**OAuth2, OpenID Connect, JWT**) with its own SGBD; each microservice has its own SGBD; services communicate asynchronously via a **Broker** (Kafka, ActiveMQ, RabbitMQ).

> [!info] Definition: SSO (Single Sign-On)
> An authentication method that allows users to access several applications or systems with a **single identifier and password**, simplifying identity management while improving UX and security.
^def-sso

---

## 1.4 Authentication Servers & Why Keycloak

| Solution | Ideal For |
| :--- | :--- |
| **Keycloak** | Organizations looking for an **open-source, flexible, self-hosted, and customizable** solution. |
| **Okta** | Large enterprises looking for a robust cloud service that is easy to integrate. |
| **AWS Cognito** | Organizations already in the AWS ecosystem looking for an integrated, low-cost IAM. |
| **ForgeRock** | Large organizations with advanced IAM needs and substantial budgets. |
| **Azure AD** | Enterprises actively using the Microsoft ecosystem for seamless integration. |

**Why Keycloak?**
- Full control over the infrastructure and user data.
- Flexibility to customize and integrate extensions.
- Free, open-source alternative without proprietary cloud lock-in.

---

## 2.1 Authentication Models: Stateful vs. Stateless

| Feature | Stateful Authentication | Stateless Authentication |
| :--- | :--- | :--- |
| **Where session lives** | Stored on the **authentication server** (`Sessions` table: `S_ID`, `S_Val`) | Stored in a signed **authentication token (JWT)** delivered to the client |
| **Client storage** | **Cookies** (`sessionID = 123`) | **Local Storage** (or client token store) |
| **Request header** | `Cookie: sessionID = 123` | `Authorization: JWT` |
| **Server validation** | Calls `getSession(123)` + Authorization Check | **Verifies JWT signature** & restores session + Authorization Check |

```mermaid
sequenceDiagram
    participant C as Web Client
    participant S as Server
    participant DB as Database (BD)

    Note over C,DB: Stateless Authentication Flow
    C->>S: POST /login (UN=u1, PW=xxxx)
    S->>DB: SQL query
    DB-->>S: un, pw, roles
    S->>S: Check password & generate JWT (un, roles, Signature)
    S-->>C: 200 OK + Auth Token JWT
    C->>C: Store JWT (Local Storage)
    C->>S: POST /virement (Authorization: JWT)
    S->>S: Verify JWT signature & restore session + Auth Check
    S-->>C: 200 OK or 403 Forbidden
```

---

## 2.2 JWT Generation and Verification

1. User sends `login(username, password)` to **Auth Service**.
2. Auth Service validates credentials and runs `jwt.sign()`: `payload (userId: "12345") + Private Key = JWT`.
3. JWT is returned to the user and stored.
4. User sends `request + JWT` to **Another Service**.
5. **Another Service** runs `jwt.verify()`: `JWT + Public Key = (userId: "12345")`, without needing to contact the Auth Service on every request.

---

## 3.1–3.2 Asymmetric Cryptography & Hashing (RSA vs. HMAC)

### Asymmetric Cryptography (Slide 7)
Uses a **Private Key** and a **Public Key**:
- **Digital Signature → Authenticity:** Anne signs with her **private key** (*"Only Anne can have written this"*); Bob and Dylan verify with Anne's **public key**.
- **Encryption → Confidentiality:** Bob encrypts with Anne's **public key** (*"Only Anne can read this"*); **only** Anne can decrypt with her **private key**.

> [!warning] Exam Trap / Edge Case: Signing vs. Encrypting with Asymmetric Keys
> - **Signing:** Sign with **Private Key**, verify with **Public Key** → guarantees **authenticity/integrity**.
> - **Encryption:** Encrypt with **Public Key**, decrypt with **Private Key** → guarantees **confidentiality**.
> Swapping these is a classic exam trap!

### Hashing (Slide 8)

> [!info] Definition: Hashing
> A **one-way** cryptographic process that transforms data (text, password, file) into a fixed-length string called a **fingerprint** or **hash**. Unlike encryption, it is **impossible to recover** the original data from the hash.
^def-hashing

- **Asymmetric Hashing / Signing (RSA):**
  - *Signature:* `Data → Hash Function → Fingerprint → Encrypt with Private Key → Signature` (combined with data + certificate).
  - *Verification:* Hash the received Data → Fingerprint 1; decrypt Signature with **Public Key** → Fingerprint 2. If `Fingerprint 1 == Fingerprint 2`, the signature is valid.
- **Symmetric Hashing (HMAC):**
  - **Bob** and **Alice** share the **same secret key**. Bob sends `Data + HMAC-SHA256(Data, secret)`. Alice recomputes `HMAC-SHA256(Data, secret)` and compares the two values.

---

## 3.3 Encoding and Base64

> [!info] Definition: Encoding
> A mechanism for converting binary data (files, images) into an **ASCII character string (text)** for systems requiring text (URLs, emails, network protocols). *(Note: Encoding is reversible and provides NO security/confidentiality!)*
^def-encoding

**Base64 Example (Slide 9 — `ASD` → `QVNE`):**

| Step | Value 1 | Value 2 | Value 3 | Value 4 |
| :--- | :--- | :--- | :--- | :--- |
| Text | `A` | `S` | `D` | — |
| Hex (as printed on slide*) | `0x65` | `0x83` | `0x68` | — |
| Binary (8-bit bytes) | `01000001` | `01010011` | `01000100` | — |
| Grouped by 6-bits | `010000` | `010101` | `001101` | `000100` |
| Base64 Representation | `Q` | `V` | `N` | `E` |

*\*Slide note: Binary `01000001`, `01010011`, `01000100` actually corresponds to hex `0x41`, `0x53`, `0x44`; the printed hex row (`0x65`, `0x83`, `0x68`) is a minor slide inconsistency.*

---

## 4.1–4.2 JWT Structure & Claims

**JSON Web Token (JWT — RFC 7519)** is a **compact** and **self-contained** standard for securely transmitting JSON objects between applications, digitally signed for reliability. Format: **`xxx.yyy.zzz`** (`Header.Payload.Signature`).

### 1. Header (`xxx`)
```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```
Base64URL: `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9`

### 2. Payload (`yyy`)
```json
{
  "sub": "1234567890",
  "iss": "http://localhost:8080/auth",
  "aud": ["Web Front End", "Mobile App"],
  "exp": 54789005,
  "nbf": null,
  "iat": 49865432,
  "jti": "idr56543ftu8909876",
  "name": "med",
  "roles": ["admin", "author"]
}
```

### 3. Signature (`zzz`)
RSA (public/private key pair) or HMAC (shared secret key):
```text
HMACSHA256( base64UrlEncode(header) + "." + base64UrlEncode(payload), secret )
```

### Payload Claims (Slide 11)
1. **Registered Claims (Standard):**
   - `iss` (Issuer): Identifies the token issuer (e.g., auth server).
   - `sub` (Subject): Identifies the main subject (user/client).
   - `aud` (Audience): Intended recipient(s) of the token.
   - `exp` (Expiration Time): Moment when the token expires.
   - `nbf` (Not Before): Moment when the token becomes valid.
   - `iat` (Issued At): Time at which the token was issued.
   - `jti` (JWT ID): Unique token identifier (prevents reuse/replay).
2. **Public Claims:** e.g., `"role": "admin"`, `name`…
3. **Private Claims:** Custom app claims, e.g., `"user_id": "12345"`, `"permissions": ["read", "write"]`.

> [!warning] Exam Trap / Edge Case: JWT Payload Is Encoded, NOT Encrypted
> Anyone who intercepts a JWT can **Base64URL-decode** the Header and Payload and read all claims in plain JSON! The signature guarantees **integrity and authenticity** (cannot be tampered with), **not confidentiality** — never put passwords or secrets inside a JWT payload.

---

## Worked Examples

> [!example]- Worked Example: Verifying a Tampered JWT
> **Problem:** A user logs in and receives a JWT with `"roles": ["user"]`. Using a Base64URL decoder, they change the payload to `"roles": ["admin"]`, re-encode it in Base64URL, and send the modified `header.modifiedPayload.originalSignature` to a microservice. What happens?
>
> **Solution:**
> The microservice **rejects the request (`401 Unauthorized`)**:
> - The signature was computed over `base64UrlEncode(header) + "." + base64UrlEncode(originalPayload)`.
> - When the microservice verifies the signature (either by recomputing HMAC with the secret or decrypting the RSA signature with the Auth Service's Public Key and comparing hashes), the computed hash **does not match** the modified payload.

---

## Active Recall Self-Quiz

> [!question]- Q1: How does Stateless (JWT) authentication allow a microservice to verify a user without calling the Auth Service on every request?
> **Answer:** The Auth Service signs the JWT with its **Private Key**. Any microservice can fetch the Auth Service's **Public Key** once and locally run `jwt.verify()` to validate the signature and extract the user's identity and roles (`sub`, `roles`).

> [!question]- Q2: What is the difference between Encoding (Base64), Hashing, and Asymmetric Encryption?
> **Answer:** **Encoding** (Base64) converts binary to ASCII text and is trivially reversible (no security). **Hashing** is a one-way transformation into a fixed-length fingerprint (original data cannot be recovered). **Asymmetric Encryption** uses a public key to encrypt and a private key to decrypt for confidentiality.

> [!question]- Q3: Name the 7 Registered Claims of a JWT payload and explain `nbf` and `jti`.
> **Answer:** The 7 claims are `iss`, `sub`, `aud`, `exp`, `nbf`, `iat`, and `jti`. **`nbf` (Not Before)** specifies the timestamp before which the token must not be accepted; **`jti` (JWT ID)** provides a unique identifier for the token to prevent replay/reuse.

> [!question]- Q4: Why might an organization choose Keycloak over AWS Cognito or Okta?
> **Answer:** **Keycloak** is free, **open-source**, **self-hosted**, flexible, and customizable, giving the organization full control over its infrastructure and user data without proprietary cloud lock-in.
