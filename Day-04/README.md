# Day 04 — Frontend, Backend, APIs, and Databases

**Harish B.**  
*Gen AI Engineer | Programmer | Forward Deployed Engineer (FDE) | Data Scientist*  
**100-Day System Design Mastery Program — Phase A: Engineering and System Design Foundations**

| Field | Details |
|---|---|
| **Day** | 04 |
| **Topic** | Frontend, Backend, APIs, and Databases: The Layers of an Application |
| **Difficulty** | Beginner |
| **Estimated study time** | 30–45 minutes core lesson; 1.5–2 hours including practice |
| **Prerequisites** | Days 1–3 (system design basics, server internals, client-server architecture) |
| **Company tags** | Microsoft, Amazon, Google, Meta, Netflix, Walmart, Stripe, Uber, Flipkart |
| **Revision schedule** | Same day, Day 7, Day 11, cumulative revision |

---

## Learning Objectives

By the end of Day 4, you should be able to:

- Explain the role of the **frontend**, **backend**, **API**, and **database** in one application.
- Trace a feature such as "place an order" through every layer.
- Explain **layered architecture**: presentation, business, and data layers.
- Define an **API** as a contract and explain why it decouples teams.
- Explain what a database guarantees and why we do not store everything in server memory.
- Choose where validation, business rules, and data integrity should live.
- Draw a layered application diagram and identify a failure at each layer.

## Prerequisite Refresh

From Days 1–3, remember:

- **Client-server architecture** separates the requester from the provider.
- **Stateless** servers keep state in shared stores so they can scale horizontally.
- **Never trust the client**; enforce rules on the server.
- Latency is the sum of queueing, processing, dependency, and network time.

Today we name and separate the layers inside that architecture.

## Concept from First Principles

### Why Layers Exist

A real application must do many different jobs: show screens, apply business rules, talk to storage, and stay secure. Putting everything in one place creates code that is hard to change, test, and scale.

**Separation of concerns** solves this: each layer has one primary responsibility and talks to its neighbours through a defined interface. A change in one layer should not force a rewrite of the others.

### The Four Building Blocks

| Block | What it is | Main responsibility |
|---|---|---|
| **Frontend** | The part users see and touch: web pages, mobile screens | Display data, collect input, manage UI state |
| **Backend** | Server-side code running on infrastructure you control | Business rules, authentication, authorization, orchestration |
| **API** | The contract through which frontend and backend communicate | Define what can be requested and what is returned |
| **Database** | Durable, organized storage | Store, query, and protect data |

### Frontend

The **frontend** runs on the user's device or browser. It renders the interface, responds to clicks, and calls APIs.

- **Web frontends** use HTML, CSS, and JavaScript (often with frameworks such as React).
- **Mobile frontends** are native or cross-platform apps.
- It manages **UI state**: form values, loading spinners, and which screen is shown.
- It may cache data locally to feel fast and to work offline.

The frontend improves **user experience**, but it cannot be trusted for security. A user can modify anything running on their own device.

### Backend

The **backend** is where authoritative decisions are made.

- **Authentication**: Who are you?
- **Authorization**: What are you allowed to do?
- **Business logic**: Rules such as "an order needs stock and a valid payment."
- **Orchestration**: Calling the database, cache, payment service, and notification service in the right order.
- **Validation**: Rechecking all input regardless of what the client did.

### API: The Contract

An **API (Application Programming Interface)** defines how one piece of software talks to another. A web API specifies endpoints, methods, request and response formats, error codes, and authentication.

Why it matters:

- Frontend and backend teams can work **in parallel** once the contract is agreed.
- Multiple clients (web, Android, iOS, partners) can reuse the same backend.
- The backend can change internally without breaking clients, as long as the contract holds.

### Database

A **database** stores data durably and lets you retrieve it efficiently. Server memory is fast but disappears when the process restarts, so anything important must live in durable storage.

A database typically provides:

- **Durability**: Committed data survives crashes.
- **Querying**: Find data by conditions without scanning everything.
- **Concurrency control**: Many users read and write safely.
- **Integrity**: Rules such as unique emails and valid references.
- **Transactions**: Several changes succeed or fail together.

Deep dives follow on Days 30–34.

### Layered Architecture

| Layer | Contains | Should not contain |
|---|---|---|
| **Presentation** | Controllers, UI, request parsing | Business rules, SQL |
| **Business (service)** | Rules, workflows, calculations | UI formatting, raw database details |
| **Data access** | Queries, repositories, ORM mappings | Business decisions |

A strict rule of thumb: **dependencies point downward**. The presentation layer calls the business layer, which calls the data layer, never the reverse.

## Flowchart or Architecture Diagram

```mermaid
flowchart LR
    U[User] --> FE[Frontend: Web or Mobile UI]
    FE -->|API call: POST /orders| API[API Layer: Controller]
    API --> SVC[Business Layer: Order Service]
    SVC --> REPO[Data Access Layer: Repository]
    REPO --> DB[(Database)]
    SVC --> PAY[Payment Service]
    DB --> REPO
    REPO --> SVC
    SVC --> API
    API -->|JSON response| FE
    FE --> U
```

### How to Read the Diagram

- The **user** interacts with the **frontend**, which sends an API request such as `POST /orders`.
- The **API layer** parses the request, authenticates the caller, and passes clean data to the service.
- The **business layer** applies rules, such as checking stock and calling the payment service.
- The **repository** is the only component that talks to the **database**.
- The result travels back up the same path and the frontend updates the screen.
- A failure at any hop (bad input, payment timeout, database error) must return a clear error to the user.

## Technical Deep Dive

### Tracing "Place an Order" Through Every Layer

1. The user taps **Place Order**; the frontend validates required fields for fast feedback.
2. The frontend sends `POST /orders` with an auth token and an **idempotency key** (so a retry does not create two orders).
3. The API layer verifies the token and validates the payload.
4. The service checks the cart, stock, and price rules, then requests payment.
5. The repository writes the order inside a **transaction**.
6. The service returns an order ID; the API responds with a status code and JSON.
7. The frontend shows confirmation; a background job sends an email.

### Performance Implications

- Every hop adds latency; avoid unnecessary calls between layers.
- Frontend performance matters too: payload size, number of requests, and rendering time.
- Database queries are often the slowest step; indexing and caching (Days 27 and 31) address this.

### Scalability

- The frontend is usually static and scales through a CDN.
- The backend scales horizontally when stateless.
- The database is typically the hardest layer to scale and is protected with caching, replication, and sharding.

### Reliability and Failure Scenarios

| Layer | Failure | Mitigation |
|---|---|---|
| Frontend | Network drops mid-request | Retry with idempotency, clear error states |
| API | Invalid or malicious input | Validation, rate limits, safe error messages |
| Business | Payment succeeds but order write fails | Transactions, compensating actions, reconciliation |
| Database | Primary unavailable | Replication, failover, backups |

### Security

- Authenticate and authorize in the backend, never in the frontend alone.
- Use **parameterized queries** to prevent SQL injection.
- Never return more data than the client needs; avoid leaking internal errors.
- Keep database credentials in a secrets manager and restrict network access.

### Maintainability

- Keep controllers thin; put rules in services so they are reusable and testable.
- Use consistent API naming, error formats, and versioning.
- Avoid letting the frontend depend on database column names; the API should be a stable abstraction.

### Operational Concerns

Track error rate and latency per endpoint, database query time, connection-pool usage, and frontend errors. Include a **request ID** in every layer's logs.

## Real-World Example

Consider an **illustrative** Amazon-style product page. This is a simplified hypothetical design, not Amazon's real architecture.

- The **frontend** renders product images, price, and reviews, and calls several APIs.
- A **backend** product service returns details; a review service returns ratings; a recommendation service suggests items.
- The **API** defines `GET /products/{id}` returning JSON with a stable shape so web and mobile clients share it.
- Product data lives in a **database**, with a **cache** for hot products and a CDN for images.
- If the review service fails, the page should still show the product, with reviews gracefully hidden. This is **graceful degradation**.

## Trade-Offs and Engineering Decisions

| Decision | Advantages | Disadvantages | When to choose |
|---|---|---|---|
| **Layered monolith** | Simple, fast to build, easy debugging | Layers can leak; scaling is all-or-nothing | Early products, small teams |
| **Rich frontend (SPA)** | Fast interactions, reusable API | Larger initial load; SEO and security care needed | Dashboards, interactive apps |
| **Server-rendered pages** | Fast first load, good SEO | More server load, less interactivity | Content-heavy sites |
| **One API for all clients** | Consistency, less code | Over-fetching or under-fetching for some clients | Similar client needs |
| **Per-client API (BFF)** | Tailored responses | More code to maintain | Very different web and mobile needs |

Decision guidance:

- Start with a **clean layered backend** and a single API; split only when pain appears.
- As traffic grows, scale the stateless backend, cache reads, and protect the database.
- As data grows, revisit schema, indexing, and storage choices.
- As cost matters, reduce payload sizes, cache aggressively, and avoid redundant calls.

## Most Important FAQs

### What is the difference between frontend and backend validation?

Frontend validation gives instant feedback to users. Backend validation is **mandatory** for correctness and security because clients can be bypassed.

### Is the API the same as the backend?

No. The **API** is the contract and entry point. The **backend** is the code and infrastructure behind it that implements the contract.

### Why not let the frontend talk directly to the database?

It exposes credentials, skips business rules and authorization, prevents safe scaling, and tightly couples the UI to the schema.

### What is a repository or data access layer?

It is a component that hides database details behind simple methods such as `findOrderById`. It keeps business code independent of the storage technology.

### What is graceful degradation?

It means the system keeps providing core functionality when a non-critical dependency fails, such as showing a product page without reviews.

### What is an idempotency key?

It is a unique identifier sent with a request so that repeating the same request produces the same result instead of duplicating the action. It is essential for payments and orders.

## System Design Interview Questions

### Beginner

**Q: What is the difference between frontend, backend, and database?**  
**Interview-ready answer:** The frontend presents the interface and collects input; the backend enforces rules, security, and orchestration; the database stores data durably.  
**Example:** In a food app, the screen is the frontend, order logic is the backend, and order records live in the database.  
**Common mistake:** Saying the backend only "talks to the database."  
**Likely follow-up:** Where should validation happen?

### Intermediate

**Q: Why is an API called a contract?**  
**Interview-ready answer:** It defines the agreed requests, responses, errors, and behavior, letting teams build independently and letting the backend evolve without breaking clients.  
**Example:** Adding a new optional field without removing existing fields keeps old clients working.  
**Common mistake:** Changing response formats without versioning.  
**Likely follow-up:** How do you version an API?

### Advanced

**Q: A user clicks "Pay" twice and is charged twice. How do you prevent it?**  
**Interview-ready answer:** Use an idempotency key stored with the result, enforce uniqueness in the database, disable duplicate submission in the UI, and make the payment call safe to retry.  
**Example:** The server returns the stored result when the same key reappears.  
**Common mistake:** Relying only on the frontend to disable the button.  
**Likely follow-up:** How long do you store idempotency keys?

### Commonly Repeated

**Q: Why use a layered architecture?**  
**Interview-ready answer:** It separates concerns so each layer can be changed, tested, and scaled independently, reducing coupling and improving maintainability.  
**Common mistake:** Putting business logic in controllers or SQL.  
**Likely follow-up:** When does layering become over-engineering?

## Whiteboard Practice

Draw the **layered architecture for a food-delivery order flow**.

Include:

- Frontend (mobile app) and API layer.
- Order service, restaurant service, and payment service.
- Repository layer and database.
- Numbered arrows for each step of "place order."

Write these assumptions: 10,000 orders per hour at peak, payment can be slow, and users sometimes retry.

Consider these trade-offs: synchronous versus asynchronous payment confirmation, one database versus separate per service, and strict validation versus speed.

A good solution shows where idempotency, transactions, and timeouts are applied and what the user sees on failure.

## Independent Assignment

### Conceptual Questions

1. Define frontend, backend, API, and database in your own words.
2. What is separation of concerns and why does it matter?
3. Why must validation exist on both client and server?
4. What does it mean that an API is a contract?
5. What are the presentation, business, and data layers?

### Technical Reasoning Questions

1. A new mobile app version breaks because the backend renamed a field. What went wrong and how do you prevent it?
2. Why can business logic inside SQL or UI code become a problem?
3. The payment succeeded but the order was not saved. Describe how this could happen and how to recover.

### Diagram Exercise

Draw a sequence diagram for `GET /products/42` showing frontend, API, service, repository, cache, and database, including a cache hit and cache miss path.

### Mini-Design Task

Design the API list (endpoints, methods, and one response example) for a **to-do application** with users, lists, and tasks. State which layer owns each rule.

## Quick Revision Notes

- **Frontend** presents; **backend** decides; **API** is the contract; **database** persists.
- **Separation of concerns** reduces coupling and improves testability.
- **Never trust the client**; validate on the server.
- Dependencies point **downward** through layers.
- Keep controllers thin, services rich, repositories focused.
- APIs must stay **backward compatible** and versioned.
- Use **idempotency keys** for payments and orders.
- Plan **graceful degradation** for non-critical dependencies.

## Five Recall Questions with Answers

1. **What is the main responsibility of the backend?**  
   Enforce business rules, security, and orchestration using authoritative data.

2. **Why is an API considered a contract?**  
   It defines agreed requests and responses so teams and clients can evolve independently.

3. **Why should the frontend not access the database directly?**  
   It exposes credentials, skips authorization and rules, and couples the UI to the schema.

4. **What is the purpose of a repository layer?**  
   To hide storage details behind simple methods and keep business code independent of the database.

5. **What does an idempotency key prevent?**  
   Duplicate effects, such as double charges, when a request is retried.

## References

- MDN Web Docs — Server-side website programming first steps — https://developer.mozilla.org/en-US/docs/Learn/Server-side/First_steps
- MDN Web Docs — HTTP overview — https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview
- Microsoft Azure Architecture Center — N-tier architecture style — https://learn.microsoft.com/azure/architecture/guide/architecture-styles/n-tier
- Martin Fowler — Presentation Domain Data Layering — https://martinfowler.com/bliki/PresentationDomainDataLayering.html
