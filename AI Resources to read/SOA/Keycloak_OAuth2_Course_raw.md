# Web Application Security with OAuth2 and Keycloak

**Source:** Course PDF "Sécurité des Applications Web avec OAuth2 et Keycloak" (filename not provided; document dated 17/11/2025). Covers Slides 1–16 (PDF pages 1–8), ending with the OAuth2 + OIDC section, as requested.

---

## 1.1 Title Slide (Slide 1)

**Web Application Security with OAuth2 and Keycloak**

> **[Diagram / Visual — (Slide 1)]:** Decorative title slide with teal, green and yellow geometric shapes and a green underline. No technical content.

---

## 1.2 Securing Monolithic Applications (Slide 2)

> **[Diagram / Visual — (Slide 2)]:** Architecture diagram of a monolithic application.
> - Three clients on the left: **Client Web HTML**, **Client Web React JS, Angular**, and **Client Mobile**.
> - Client Web HTML communicates with the Application Server using **HTTP, HTML** (arrows in both directions).
> - Client Web React JS/Angular and Client Mobile communicate using **REST: HTTP, JSON** (arrows in both directions).
> - All clients connect to a single **Application Server** box containing three stacked layers: **Web LAYER** (Web services or HTML TEMPLATE ENGINE), **Business Layer**, and **Data Access Layer**. Arrows run downward from the Web layer to the Business layer and then to the Data Access layer.
> - The Data Access Layer connects to an external **SGBD** (DBMS, database management system) box on the right.
> - Takeaway: in a monolith, one application server contains all layers and talks directly to one database, serving HTML clients as well as REST clients.

The security of a monolithic application based on sessions and cookie management can be handled effectively with tools such as Spring Security and Thymeleaf:

- Secure cookie management (against **Cross-Site Scripting, XSS**)
- Protection against **CSRF** (**Cross-Site Request Forgery**) attacks
- Session security (expiration and secure storage)
- Authorization management (roles)
- Protection against brute-force attacks (limiting attempts)
- HTTPS everywhere

---

## 1.3 Securing Distributed Service-Oriented Architectures (Slide 3)

> **[Diagram / Visual — (Slide 3)]:** Architecture diagram of a distributed, service-oriented (microservices) system.
> - Three clients on the left: **Client Web HTML**, **Client Web React JS, Angular**, **Client Mobile**. They call a **GATE WAY API** (inside a green **Web Container**) over **REST**.
> - Below the gateway is an **Authentication Server** box containing "**OAuth2, OpenID Connect, JWT**", connected downward to its own **SGBD** (database). An arrow links the gateway to the Authentication Server.
> - From the gateway, **REST** arrows go to three separate service containers on the right. Each is a **Web Container** with **WEB LAYER (Web Services)**, **Business Layer**, and **Data Access Layer**, and each has its own **SGBD**.
> - Each service also connects with an arrow to a **Broker** column on the far right showing three messaging products: Kafka, **ActiveMQ** and **RabbitMQ**.
> - Takeaway: clients go through a single gateway; authentication is centralized in a dedicated authentication server; each microservice has its own database; services communicate asynchronously through a message broker.

> **Definition — SSO (Single Sign-On):** An authentication method that allows users to access several applications or systems with a single identifier and password. It simplifies identity management while improving user experience and security.

---

## 1.4 Authentication Server (Slide 4)

> **[Diagram / Visual — (Slide 4)]:** A comparison table of authentication/identity solutions (reconstructed below).

| Solution | Ideal for |
|---|---|
| Keycloak | Organizations looking for an open-source, flexible, self-hosted and customizable solution. |
| Okta | Large enterprises looking for a robust cloud service that is easy to integrate. |
| AWS Cognito | Organizations already in the AWS ecosystem looking for an integrated, low-cost IAM. |
| ForgeRock | Large organizations with advanced IAM needs and substantial budgets. |
| Azure AD | Enterprises actively using the Microsoft ecosystem for seamless integration. |

### 1.4.1 Why Keycloak? (Slide 4)

- Full control over the infrastructure and user data.
- Flexibility to customize and integrate extensions.
- An ideal solution if you are looking for a free open-source alternative that does not depend on a proprietary cloud.

---

## 2.1 Authentication Models: Stateful vs. Stateless (Slide 5)

There are two types of authentication models:

- **Stateful:** the session data is stored on the authentication server side.
- **Stateless:** the session data is stored in an authentication token delivered to the client.

> **[Diagram / Visual — (Slide 5)]:** Two side-by-side sequence diagrams, each with three lifelines: **Web Client**, **Server**, **BD** (database).
>
> **Left — "Stateful Authentication":**
> 1. Web Client → Server: `POST /login`, with `UN = u1 & PW= xxxx`.
> 2. Server → BD: `SQL`; BD returns `un,pw,roles`.
> 3. Server performs **Check password**.
> 4. Server creates a **Sessions** table entry (columns `S_ID`, `S_Val`; row `123`) pointing to a **: Session** object holding `username : u1`, `roles = user, admin`.
> 5. Server → Web Client: `http/1.1 200, OK` with `setCookie : sessionID = 123`.
> 6. The client stores the SessionID in **Cookies** (`S_ID = 123`).
> 7. Web Client → Server: `POST /virement` with `Cookie : sessionID = 123`.
> 8. Server calls `getSession (123)` and performs an **Authorization Check**.
> 9. Server → Web Client: `http/1.1 200 or 403`.
>
> **Right — "Stateless Authentication":**
> 1. Web Client → Server: `POST /login`, with `UN = u1 & PW= xxxx`.
> 2. Server → BD: `SQL`; BD returns `un,pw,roles`.
> 3. Server performs **Check password**.
> 4. Server **generates a TOKEN (JWT)** containing (un, roles, …, Signature).
> 5. Server → Web Client: `http/1.1 200, OK` with the **Auth Token JWT**.
> 6. The client stores the JWT in **Local Storage** ("Storing JWT").
> 7. Web Client → Server: `POST /virement` with `Authorization : JWT`.
> 8. Server **verifies the JWT signature and restores the user's session**, then performs the **Authorization Check**.
> 9. Server → Web Client: `http/1.1 200 or 403`.
>
> Takeaway: in the stateful model the server keeps the session and the client holds only a session ID cookie; in the stateless model the server keeps nothing and the client carries a signed token that contains the identity and roles.

---

## 2.2 JWT Generation and Verification (Slide 6)

> **[Diagram / Visual — (Slide 6)]:** Illustration titled "**JWT (JSON Web Token) in action**" showing a user and two services (an **Auth Service** and **Another Service**). Numbered steps:
> 1. The user sends `login(username, password)` to the **Auth Service**.
> 2. The Auth Service validates username + password.
> 3. `jwt.sign()`: the payload (`userId: "12345"`) **+ Private Key = JSON Web Token**.
> 4. The JSON Web Token is returned to the user.
> 5. The user **stores** the JSON Web Token (in a storage icon).
> 6. The user sends **any request + JSON Web Token** to **Another Service**.
> 7. In Another Service, `jwt.verify()`: **JSON Web Token + Public Key = (userId: "12345")**.
> 8. Any operation is then performed.
>
> Takeaway: the token is signed with a private key by the Auth Service, and any other service can verify it using only the public key, without contacting the Auth Service.

---

## 3.1 Asymmetric Cryptography (Slide 7)

> **[Diagram / Visual — (Slide 7)]:** Two-part diagram with **Anne** on the left (holding a private key, "CléA privée" = Anne's private key) and **Bob** and **Dylan** on the right (each holding "CléA publique" = Anne's public key).
> - **Top part (signature):** Anne sends a locked, orange envelope labeled "*Seule Anne peut avoir écrit ceci*" ("Only Anne can have written this"). The arrow branches to Bob and Dylan, who both use Anne's public key to verify it.
> - **Bottom part (encryption):** A yellow locked envelope labeled "*Seule Anne peut lire ceci*" ("Only Anne can read this") travels toward Anne. The branch to Bob is allowed through (they hold only the public key and can encrypt), while the branch to Dylan is crossed out with a red X, showing that nobody except Anne can decrypt it.

The image illustrates how asymmetric cryptography works using a private key and a public key.

In the first part, Anne signs a message with her **private key**, which allows Bob and Dylan to verify with the **public key** that only Anne could have written it.

In the second part, a message encrypted with Anne's **public key** can only be decrypted by Anne thanks to her **private key**.

Thus, the signature guarantees authenticity, while encryption guarantees confidentiality.

---

## 3.2 Hashing: Asymmetric (RSA) and Symmetric (HMAC) (Slide 8)

> **[Diagram / Visual — (Slide 8)]:** Two side-by-side diagrams.
>
> **Left — "Asymmetric hashing (RSA)":**
> - *Signature* panel: **Data** goes through a **hash function** to produce a **fingerprint** (a binary string such as `101100110101`). The fingerprint is encrypted with the **private key** to produce the **Signature**. The data and the signature (with a certificate) are combined into **digitally signed data**.
> - *Verification* panel: from the **digitally signed data**, the data is hashed with the hash function to produce a fingerprint; the signature is decrypted with the **public key** to recover a fingerprint. The two fingerprints are compared (`=` ?). Caption: "If the fingerprints are identical, the signature is valid."
>
> **Right — "Symmetric hashing (Hmac)":**
> - **Bob** and **Alice** each hold the same **secret key**. Bob sends **Data** ("Hello") together with an **HMAC-SHA256** value computed with the secret key. Alice computes **HMAC-SHA256** over the received "Hello" with her copy of the secret key, then a **Compare HMAC** step checks that the two values match.

> **Definition — Hashing:** A cryptographic process that transforms a piece of data (such as a text, a password or a file) into a fixed-length string of characters, called a **fingerprint** or **hash**. This process is one-way, meaning it is impossible to recover the original text or data from the generated fingerprint, which distinguishes it from encryption mechanisms.

---

## 3.3 Encoding and Base64 (Slide 9)

> **Definition — Encoding:** A mechanism for converting binary data (such as files or images) into an ASCII character string (text). It is often used in systems where text is required, such as in URLs, emails or network protocols.

### 3.3.1 Base64 Encoding Example (Slide 9)

> **[Diagram / Visual — (Slide 9)]:** Step-by-step "Text to Base64 Encode" example, titled "Encodage base 64". Rows, from top to bottom, with right-hand labels:
>
> | Step (label) | Value 1 | Value 2 | Value 3 | Value 4 |
> |---|---|---|---|---|
> | Text to Base64 Encode | A | S | D | |
> | Hex Representation | 0x65 | 0x83 | 0x68 | |
> | Binary Representation | 01000001 | 01010011 | 01000100 | |
> | Grouped by 6-bits | 010000 | 010101 | 001101 | 000100 |
> | Base64 Representation | Q | V | N | E |
>
> Arrows lead from each 6-bit group to its Base64 character. Takeaway: three 8-bit bytes (24 bits) are regrouped into four 6-bit groups, each mapped to one Base64 character.
>
> *Transcriber's note: the hex row is reproduced exactly as printed on the slide. The binary row (01000001, 01010011, 01000100) corresponds to hex 0x41, 0x53, 0x44, so the printed hex values appear to be a slide inconsistency.*

---

## 4.1 Components of a JWT (Slide 10)

- **JSON Web Token (JWT)** is a standard (**RFC 7519**) that defines a **compact** and **self-contained** solution for securely transmitting information between applications as an object structured in **JSON** (JavaScript Object Notation) format.
- The JWT is **reliable** because it is **digitally signed**.
- A JWT consists of three parts separated by a dot « . »:
  - **Header**
  - **Payload**
  - **Signature**
- In the form: `xxx.yyy.zzz`

Example of a complete token (shown on the slide, three parts separated by dots):

```text
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ
zdWIiOiIxMjM0NTY3ODkwIiwiaXNzIjoiaHR0cDo
vL2xvY2FsaG9zdDo4MDgwL2F1dGgiLCJhdWQiOls
iV2ViIEZyb250IEVuZCIsIk1vYmlsZSBBcHAiXSw
iZXhwIjo1NDc4OTAwNSwibmJmIjpudWxsLCJpYXQ
iOjQ5ODY1NDMyLCJqdGkiOiJpZHI1NjU0M2Z0dTg
5MDk4NzYiLCJuYW1lIjoibWVkIiwicm9sZXMiOls
iYWRtaW4iLCJhdXRob3IiXX0.-
V4FXAPpIBx1HqONU6qp7ptqzq32RrolDlhj4cVUQ
V0
```

> **[Diagram / Visual — (Slide 10)]:** The slide shows the three parts of a JWT, each with its decoded content and its Base64 URL encoding (reconstructed below).

### 4.1.1 Header

Decoded header:

```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

Encoded (Base64 URL):

```text
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9
```

### 4.1.2 Payload

Decoded payload:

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

Encoded (Base64 URL), as printed on the slide (the middle part is abbreviated on the slide itself with "…."):

```text
eyJzdWIiOiIxMjM0NTY3ODkwIiwiaXNzIjoiQmFja2VuZCIsImF1ZCI6WyJXZWIg .... vciJdfQ
```

### 4.1.3 Signature

**Signature:** RSA (2 keys, public and private) or HMAC (1 private key).

```text
HMACSHA256( base64UrlEncode(header) + "." + base64UrlEncode(payload), secret)
```

Resulting signature value shown on the slide:

```text
V4FXAPpIBx1HqONU6qp7ptqzq32RrolDlhj4cVUQV0
```

---

## 4.2 Payload Claims: Registered, Public and Private (Slides 11)

> **[Diagram / Visual — (Slide 11):]** The word **Payload** has arrows pointing to three boxes: **Registered Claims**, **Public Claims** and **Private Claims**.

### 4.2.1 Registered Claims (Slide 11)

- `iss` (Issuer): Identifies the issuer of the token. It can be an authentication server or another service.
- `sub` (Subject): Identifies the main subject of the token, generally a user or a client. It is used to identify the person or entity that is authorized to access the resources.
- `aud` (Audience): Identifies the audience for which the token is intended. This ensures that the token is not used by an unauthorized recipient.
- `exp` (Expiration Time): Specifies the moment when the token will expire. Once this date is reached, the token becomes invalid.
- `nbf` (Not Before): Indicates the moment when the token becomes valid. The token will not be accepted before this date.
- `iat` (Issued At): Indicates the time at which the token was issued.
- `jti` (JWT ID): Provides a unique identifier for the token. It can be used to prevent the same token from being reused.

### 4.2.2 Public Claims (Slide 11)

- Example: `"role": "admin"`
- Name …

### 4.2.3 Private Claims (Slide 11)

- Example: `"user_id": "12345", "permissions": ["read", "write"]`

---

## 5.1 Some Security Flaws: CSRF (Slide 12)

- In computer security, **Cross-Site Request Forgery**, abbreviated **CSRF**, is a type of vulnerability of web authentication services.
- The purpose of this attack is to transmit to an authenticated user
- a forged HTTP request that points to an internal action of the site,
- so that it is executed without the user being aware of it and using their own rights.
- The user thus becomes an accomplice of an attack without even realizing it.
- Because the attack is triggered by the user, a large number of authentication systems are bypassed.

> **[Diagram / Visual — (Slide 12)]:** Sequence diagram titled "**Authentication Stateful**" (the same stateful flow as Slide 5) with lifelines **Web Client**, **Server**, **BD**, extended with an attacker.
> - Normal flow: `POST /login` (`UN = u1 & PW= xxxx`); SQL query returns `un,pw,roles`; **Check password**; the server stores a session (`S_ID` 123 → session with `username : u1`, `roles = user, admin`); `http/1.1 200, OK` with `setCookie : sessionID = 123`; the client stores the SessionID in **Cookies** (`S_ID = 123`).
> - Attack flow (drawn in red): a **Personne mal intentionnée** ("malicious person", sad face icon) sends an **Email** containing a link "*Cliquez ici pour découvrir La bonne nouvelle?*" ("Click here to discover the good news?"). Clicking it makes the victim's browser send a `POST / virement` request to the server with `Cookie : sessionID = 123`; the server calls `getSession (123)`, finds a valid session, passes the **Authorization Check**, and answers `http/1.1 200`.
> - Takeaway: the browser automatically attaches the session cookie, so the forged request is accepted as if the legitimate user had made it.

---

## 5.2 Prevention Against CSRF (Slide 13)

- Use validity tokens (**CSRF Synchronizer Token**) in forms:
- Ensure that a submitted form is only accepted if it was produced a few minutes earlier. The validity token will be the proof of this.
- The validity token must often be transmitted as a parameter (in fields of type **Hidden** of the form) and verified on the server side.
- Other approaches:
  - Avoid using HTTP **GET** requests to perform critical data modification actions (Add, Update, Delete): this technique will naturally eliminate simple attacks based on hypertext links, but will let through attacks based on JavaScript, which are able to launch HTTP **POST** requests very easily.
  - Ask the user for confirmations for critical actions, at the risk of making the sequence of forms heavier.
  - Ask for confirmation of the old password from the user to change it, or use confirmation by email or SMS.
  - Perform a **referer** check in sensitive pages: knowing the origin of the client allows this type of attack to be secured. This consists of blocking the client's request if the value of its referer is different from the page from which it should theoretically come.

> **[Diagram / Visual — (Slide 13)]:** Sequence diagram titled "**CSRF Synchronizer TOKEN**" with lifelines **Web Client** and **Server**, plus the cookie store and the server session.
> 1. Web Client → Server: `GET /formVirement.html` (client already has **Cookies** `S_ID = 123`).
> 2. Server **generates a CSRF Token** and stores it in the session (**Sessions** table: `S_ID` 123 → **: Session** with `usename : u1`, `roles = user, admin`, and `Csrf_token =987`, highlighted in green).
> 3. Server → Web Client: `http/1.1 200, OK`, returning a form with a **Hidden input** `CSRF : 987` and a **Submit** button.
> 4. Web Client → Server: `POST /virement` with `Cookie : S_ID = 123` (and the hidden CSRF value from the form).
> 5. Server checks: "**The CSRF of the form must match the CSRF of the session**", then performs the **Authorization Check**.
> 6. Server → Web Client: `http/1.1 200, or 403`.
> - Takeaway: an attacker's forged request cannot know the session-bound token, so it fails the comparison.

---

## 5.3 Cross-Origin Resource Sharing (CORS) (Slide 14)

- To request authorization, the browser first sends an HTTP request with the **OPTIONS** method.
- It allows querying the server to obtain the communication options to use for a targeted resource or a set of resources (allowed methods, allowed headers, allowed origins, etc.).
- It is often used as a Cross-Origin pre-verification request: **CORS (Cross Origin Resource Sharing)**.

> **[Diagram / Visual — (Slide 14)]:** Sequence diagram with three lifelines: **Client HTTP**, **server frontend.com**, and **server backend.com**. A side box reads: "**Index.html** — Use an Ajax POST request to **backend.com**" (source: "Utiliser requête POST Ajax vers backend.com").
> 1. `Req.1 : GET /index.html` — Client → frontend.com; the response is `Index.html`.
> 2. `Req.2 : OPTIONS /tasks` — Client → backend.com (pre-flight request). Response headers (in red): `Access-Control-Allow-Origin : *`, `Access-Control-Allow-Headers : *`, `Access-Control-Expose-Headers : *`.
> 3. `Req.3 : POST /tasks` — Client → backend.com; response `Rep 3 : tasks`.
> - Takeaway: the page loaded from frontend.com calls another origin (backend.com); the browser first asks backend.com via OPTIONS whether the cross-origin call is allowed.

---

## 6.1 OAuth2 (slide titled "Auth2") (Slide 15)

- Authorization delegation protocol and framework
- Three-party architecture:
  - Client
  - Resource server
  - Authorization Server

### 6.1.1 OAuth2 Flows (Slide 15)

- **Implicit Flow:**
  - The authorization server directly sends the authentication token during the redirection to the callback.
- **Authorization-code Flow:**
  - The authorization server directly sends an ephemeral authorization code during the redirection to the callback.
  - The resource server sends the code in a back-channel request to the authorization server to request the token.
- **Authorization-code + PKCE Flow:** (no further explanation on the slide; a red "?" marks this point in the diagram)

> **[Diagram / Visual — (Slide 15)]:** Sequence diagram with the **Resource Owner** (user icon) at the top and four lifelines: **Third Party Client** (labeled "Thirth Party Client"), **Resource Server**, **Resource Server** (a second one), and **Authorization Server**. A login form box (`UN :`, `PW :`, **Login**) sits beside the client.
> 1. Client → Resource Server: `/Resource`.
> 2. Redirection to the Auth Server (back to client).
> 3. Client → Authorization Server: `/authenticate?clientID=xxx & callback URL & Scope`.
> 4. Authorization Server returns `Login.html`.
> 5. Client → Authorization Server: `/login?clientID=xxx & callback URL & scope , { username, password }`.
> 6. Authorization Server performs **Authentification** and returns `{Authorization Code}`.
> 7. Client → Resource Server: `Authenticate{ authorization code }` (in red).
> 8. Resource Server → Authorization Server: `Demande de Token (authorization code)` ("Token request (authorization code)"), via the **Backend Channel** (grey label). The Authorization Server generates the token (**Auth Token Gen**), returns the **Auth Token**, and the Resource Server **opens a Session**.
> 9. Resource Server → Client: `SessionID`.
> 10. Client → Resource Server: `/Ressource { SessionID }`; the Resource Server performs an **Authorization ?** check and returns the `Resource`.
> 11. A final arrow at the bottom ends in a red **?** (associated with the PKCE flow).
> - Takeaway: in the authorization-code flow, the browser only ever receives a short-lived code; the real token is obtained by the server over the back channel.

---

## 6.2 OAuth2 + OIDC (slide titled "Auth2+OIDC") (Slide 16)

- **Open ID Connect (OIDC):** a protocol on top of OAuth2 for identity management.
- It introduces the concept of the **ID Token**, which uses **JWT** (JSON Web Token):
  - **Access Token**
  - **Refresh Token**

> **[Diagram / Visual — (Slide 16)]:** Sequence diagram, similar to Slide 15, with the **Resource Owner** and lifelines **Third Party Client**, **Resource Server**, **Resource Server**, **Authorization Server**, and a login form (`UN :`, `PW :`, **Login**).
> 1. Client → Resource Server: `/Resource`; redirection to the Auth Server.
> 2. Client → Authorization Server: `/authenticate?clientID=xxx & callback URL & Scope`; response `Login.html`.
> 3. Client → Authorization Server: `/login?clientID=xxx & callback URL & scope , { username, password }`; **Authentification**; response `{Authorization Code}`.
> 4. Client → Resource Server: `Authenticate{ authorization code }`.
> 5. Resource Server → Authorization Server: `Demande de Token (authorization code)` ("Token request"); the Authorization Server generates the token (**Auth Token Gen**) and returns `Auth Token JWT`; the Resource Server **opens a Session**.
> 6. Resource Server → Client: `Auth Token (SessionID or JWT)`.
> 7. Client → Resource Server: `/Ressource { SessionID or JWT }`.
> 8. Resource Server → Authorization Server: `Demande de Public Key` ("Public Key request"); the Authorization Server returns the `Public Key`; the Resource Server performs **Signature Verif** (signature verification) and returns the `Resource`.
> 9. Client → Resource Server: `/resource (JWT)`; **Signature Verif** is performed again locally.
> - Takeaway: with OIDC the token is a signed JWT, so the Resource Server fetches the Authorization Server's public key once and can then verify tokens' signatures itself.

---

## Table of Contents

*This module introduces how to secure web applications, from monolithic session-based security to distributed architectures using OAuth2, OpenID Connect, JWT and Keycloak, along with the underlying cryptography, CSRF and CORS concepts.*

- [Web Application Security with OAuth2 and Keycloak](#web-application-security-with-oauth2-and-keycloak)
  - [1.1 Title Slide (Slide 1)](#11-title-slide-slide-1)
  - [1.2 Securing Monolithic Applications (Slide 2)](#12-securing-monolithic-applications-slide-2)
  - [1.3 Securing Distributed Service-Oriented Architectures (Slide 3)](#13-securing-distributed-service-oriented-architectures-slide-3)
  - [1.4 Authentication Server (Slide 4)](#14-authentication-server-slide-4)
    - [1.4.1 Why Keycloak? (Slide 4)](#141-why-keycloak-slide-4)
  - [2.1 Authentication Models: Stateful vs. Stateless (Slide 5)](#21-authentication-models-stateful-vs-stateless-slide-5)
  - [2.2 JWT Generation and Verification (Slide 6)](#22-jwt-generation-and-verification-slide-6)
  - [3.1 Asymmetric Cryptography (Slide 7)](#31-asymmetric-cryptography-slide-7)
  - [3.2 Hashing: Asymmetric (RSA) and Symmetric (HMAC) (Slide 8)](#32-hashing-asymmetric-rsa-and-symmetric-hmac-slide-8)
  - [3.3 Encoding and Base64 (Slide 9)](#33-encoding-and-base64-slide-9)
    - [3.3.1 Base64 Encoding Example (Slide 9)](#331-base64-encoding-example-slide-9)
  - [4.1 Components of a JWT (Slide 10)](#41-components-of-a-jwt-slide-10)
    - [4.1.1 Header](#411-header)
    - [4.1.2 Payload](#412-payload)
    - [4.1.3 Signature](#413-signature)
  - [4.2 Payload Claims: Registered, Public and Private (Slides 11)](#42-payload-claims-registered-public-and-private-slides-11)
    - [4.2.1 Registered Claims (Slide 11)](#421-registered-claims-slide-11)
    - [4.2.2 Public Claims (Slide 11)](#422-public-claims-slide-11)
    - [4.2.3 Private Claims (Slide 11)](#423-private-claims-slide-11)
  - [5.1 Some Security Flaws: CSRF (Slide 12)](#51-some-security-flaws-csrf-slide-12)
  - [5.2 Prevention Against CSRF (Slide 13)](#52-prevention-against-csrf-slide-13)
  - [5.3 Cross-Origin Resource Sharing (CORS) (Slide 14)](#53-cross-origin-resource-sharing-cors-slide-14)
  - [6.1 OAuth2 (slide titled "Auth2") (Slide 15)](#61-oauth2-slide-titled-auth2-slide-15)
    - [6.1.1 OAuth2 Flows (Slide 15)](#611-oauth2-flows-slide-15)
  - [6.2 OAuth2 + OIDC (slide titled "Auth2+OIDC") (Slide 16)](#62-oauth2--oidc-slide-titled-auth2oidc-slide-16)
