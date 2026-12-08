---
title: "09: Web Vulnerabilities (CSRF & CORS), OAuth2, and OIDC"
type: exam-note
course: SOA
module: Web Application Security with OAuth2 and Keycloak
status: to-study
confidence: low
source: Keycloak_OAuth2_Course_raw.md
source_section: "Sections 5.1–6.2 (Slides 12–16)"
tags:
  - exam-prep
  - soa
  - security
  - oauth2
  - oidc
  - csrf
  - cors
---

# 09: Web Vulnerabilities (CSRF & CORS), OAuth2, and OIDC

**Course:** SOA & Microservices Architecture (Document dated 17/11/2025)  
**Overview:** This note covers Cross-Site Request Forgery (CSRF) attacks and defenses, Cross-Origin Resource Sharing (CORS) preflight requests, the OAuth2 authorization delegation framework and flows (Implicit, Authorization Code, PKCE), and OpenID Connect (OIDC) with ID, Access, and Refresh tokens.

## Quick Navigation
- [[#5.1 Cross-Site Request Forgery (CSRF)]]
- [[#5.2 Prevention Against CSRF]]
- [[#5.3 Cross-Origin Resource Sharing (CORS)]]
- [[#6.1 OAuth2 Architecture & Flows]]
- [[#6.2 OAuth2 + OpenID Connect (OIDC)]]
- [[#Worked Examples]]
- [[#Active Recall Self-Quiz]]

---

## 5.1 Cross-Site Request Forgery (CSRF)

> [!info] Definition: CSRF (Cross-Site Request Forgery)
> A web authentication vulnerability where an attacker tricks an **already-authenticated user** into executing a **forged HTTP request** targeting an internal action of a trusted site—without the user's awareness, using the user's own rights.
^def-csrf

**Why It Bypasses Authentication (Slide 12):**
1. The user logs into the server (`POST /login`) and receives a session cookie (`Set-Cookie: sessionID=123`).
2. An attacker sends a malicious link (e.g., via email: *"Click here to discover the good news?"*).
3. Clicking it triggers `POST /virement` from the victim's browser.
4. **The browser automatically attaches `Cookie: sessionID=123`**, so the server finds a valid session, passes the authorization check, and executes the transfer (`200 OK`).

---

## 5.2 Prevention Against CSRF

### Primary Defense: CSRF Synchronizer Token (Slide 13)
1. Client requests the form (`GET /formVirement.html` with `Cookie: S_ID=123`).
2. Server **generates a CSRF Token** (`Csrf_token=987`) and stores it in the server-side session.
3. Server returns the HTML form with a **Hidden input** (`CSRF: 987`).
4. Client submits `POST /virement` with both `Cookie: S_ID=123` and the hidden `CSRF` field.
5. **Server verifies:** *"The CSRF of the form must match the CSRF of the session"* before running the Authorization Check.
- *Why it works:* An attacker's forged request cannot know the session-bound token, so it fails (`403 Forbidden`).

### Additional Approaches
- **Avoid HTTP `GET` for critical data modifications** (Add, Update, Delete): stops simple hyperlink attacks, **but** JavaScript can still launch `POST` requests easily.
- **Ask for user confirmation** for critical actions (makes form sequences heavier).
- **Re-authenticate** (ask for old password) or confirm via **email/SMS** for sensitive changes.
- **Referer check** on sensitive pages: block requests whose `Referer` header does not match the expected origin page.

---

## 5.3 Cross-Origin Resource Sharing (CORS)

When a web page loaded from one origin (`frontend.com`) makes an Ajax call (e.g., `POST /tasks`) to a different origin (`backend.com`), the browser sends a **pre-flight verification request** using the HTTP **`OPTIONS`** method to check allowed methods, headers, and origins.

```mermaid
sequenceDiagram
    participant C as HTTP Client (Browser)
    participant FE as frontend.com
    participant BE as backend.com

    C->>FE: Req 1: GET /index.html
    FE-->>C: Index.html (Ajax POST to backend.com)
    C->>BE: Req 2: OPTIONS /tasks (Pre-flight)
    BE-->>C: Access-Control-Allow-Origin: *<br/>Access-Control-Allow-Headers: *<br/>Access-Control-Expose-Headers: *
    C->>BE: Req 3: POST /tasks
    BE-->>C: Rep 3: tasks
```

---

## 6.1 OAuth2 Architecture & Flows

> [!info] Definition: OAuth2
> An **authorization delegation** protocol and framework with a three-party architecture: **Client**, **Resource Server**, and **Authorization Server** (plus the **Resource Owner** / user).
^def-oauth2

### OAuth2 Flows (Slide 15)
1. **Implicit Flow:** The Authorization Server **directly sends the authentication token** during the redirection to the callback.
2. **Authorization-Code Flow:**
   - The Authorization Server sends an **ephemeral authorization code** during the browser redirection to the callback.
   - The Resource Server sends that code in a **back-channel request** to the Authorization Server to exchange it for the token.
   - *Security benefit:* The browser only ever sees a short-lived code; the real token is obtained over the back channel.
3. **Authorization-Code + PKCE Flow:** *(Noted on Slide 15 diagram with a `?` for further extension).*

```mermaid
sequenceDiagram
    participant U as Resource Owner / Client
    participant RS as Resource Server
    participant AS as Authorization Server

    U->>RS: 1. /Resource
    RS-->>U: 2. Redirect to Auth Server
    U->>AS: 3. /authenticate?clientID=xxx&callback&scope
    AS-->>U: 4. Login.html
    U->>AS: 5. /login {username, password}
    AS-->>U: 6. {Authorization Code}
    U->>RS: 7. Authenticate {Authorization Code}
    RS->>AS: 8. Back-channel: Token request (Authorization Code)
    AS-->>RS: Auth Token (RS opens Session)
    RS-->>U: 9. SessionID
    U->>RS: 10. /Resource {SessionID}
    RS-->>U: Resource
```

---

## 6.2 OAuth2 + OpenID Connect (OIDC)

> [!info] Definition: OpenID Connect (OIDC)
> A protocol built **on top of OAuth2** for **identity management** (authentication). It introduces the **ID Token**, which uses **JWT** (see [[08_Web_Security_Auth_Models_and_JWT|08: Auth Models & JWT]]).
^def-oidc

**Three Tokens in OAuth2 + OIDC:**
1. **ID Token** (JWT — user identity)
2. **Access Token** (authorization to access resources)
3. **Refresh Token** (obtaining new access tokens)

**How OIDC + JWT Verification Works (Slide 16):**
1. Same Authorization-Code exchange up to Step 5, where the Authorization Server returns an **`Auth Token JWT`**.
2. The Resource Server sends `Auth Token (SessionID or JWT)` to the Client.
3. On `/Resource {JWT}`, the Resource Server requests the **`Public Key`** from the Authorization Server (`Demande de Public Key`) and performs **`Signature Verif`** locally.
4. On subsequent requests (`/resource (JWT)`), the Resource Server verifies the JWT signature **locally** without contacting the Authorization Server again.

> [!warning] Exam Trap / Edge Case: OAuth2 vs. OIDC
> **Wrong intuition:** "OAuth2 is an authentication protocol."  
> **Correct fact:** **OAuth2** is strictly an **authorization delegation** framework. **OpenID Connect (OIDC)** sits *on top of* OAuth2 to provide **authentication / identity management** via the **ID Token (JWT)**.

---

## Worked Examples

> [!example]- Worked Example: Tracing an Authorization-Code + OIDC Login
> **Problem:** A user clicks "Login with Keycloak" on a web app (`Client`). Why doesn't the Authorization Server return the Access/ID Token directly in the browser redirect URL, and how does the Resource Server validate subsequent API calls?
>
> **Solution:**
> 1. **Why an Authorization Code instead of a direct token:** In the **Authorization-Code Flow**, the browser only receives an **ephemeral authorization code**. The Resource Server exchanges it for the **Auth Token (JWT)** over a secure **back-channel** request, keeping the real token out of browser history/URLs (unlike the Implicit Flow).
> 2. **Validating subsequent calls:** The Resource Server fetches the Authorization Server's **Public Key** once, then performs **`Signature Verif`** locally on the JWT for every future `/resource` request.

---

## Active Recall Self-Quiz

> [!question]- Q1: Why does a CSRF attack succeed even when a user is properly authenticated with a valid session cookie?
> **Answer:** Because browsers **automatically attach cookies** (such as `sessionID`) to every request sent to that domain, even when the request was triggered from a malicious link or form on another site.

> [!question]- Q2: Why is simply avoiding HTTP `GET` for state-changing actions insufficient to prevent CSRF?
> **Answer:** Avoiding `GET` stops simple hyperlink (`<a>`) attacks, **but** malicious JavaScript on another site can still easily forge and submit HTTP `POST` requests with the victim's cookies attached. A **CSRF Synchronizer Token** (or similar defense) is needed.

> [!question]- Q3: What triggers a browser to send a CORS `OPTIONS` preflight request, and what headers does the backend return?
> **Answer:** A cross-origin Ajax call (e.g., `frontend.com` calling `POST /tasks` on `backend.com`) triggers an **`OPTIONS`** preflight request. The backend responds with headers such as `Access-Control-Allow-Origin`, `Access-Control-Allow-Headers`, and `Access-Control-Expose-Headers`.

> [!question]- Q4: What does OpenID Connect (OIDC) add on top of OAuth2?
> **Answer:** OAuth2 handles **authorization delegation**, whereas **OIDC** adds an **identity/authentication layer** on top of OAuth2, introducing the **ID Token (JWT)** alongside the **Access Token** and **Refresh Token**.
