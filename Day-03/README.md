# Day 03 — Client-Server Architecture

**Harish B.**  
*Gen AI Engineer | Programmer | Forward Deployed Engineer (FDE) | Data Scientist*  
**100-Day System Design Mastery Program — Phase A: Engineering and System Design Foundations**

| Field | Details |
|---|---|
| **Day** | 03 |
| **Topic** | Client-Server Architecture: Request-Response, Statelessness, Tiers, and Server Responsibilities |
| **Difficulty** | Beginner |
| **Estimated study time** | 30–45 minutes core lesson; 1.5–2 hours including practice |
| **Prerequisites** | Day 1 — What Is System Design?; Day 2 — How Software Systems Work |
| **Company tags** | Microsoft, Amazon, Google, Meta, Netflix, Walmart, Stripe, Uber, Flipkart |
| **Revision schedule** | Same day, Day 6, Day 10, cumulative revision |

---

## Learning Objectives

By the end of Day 3, you should be able to:

- Define **client-server architecture** and explain why it exists.
- Distinguish **thin clients** from **thick clients**.
- Explain **1-tier, 2-tier, 3-tier, and N-tier** architectures.
- Explain **stateless** versus **stateful** servers and where state should live.
- Describe the **request-response** model and its alternatives (polling, long polling, WebSockets, server-sent events).
- Compare **client-server** with **peer-to-peer** architecture.
- Draw a clean 3-tier web architecture and justify each component.

## Prerequisite Refresh

- From Day 1: system design chooses components and trade-offs to meet requirements.
- From Day 2: a server is a long-running program that accepts requests, uses worker threads or an event loop, and returns responses. A **stateless** server keeps no user-specific data between requests, which enables horizontal scaling.

Today we zoom out from one server to the **overall relationship** between clients and servers.

## Concept from First Principles

### Definition

**Client-server architecture** is a distributed computing model in which **clients** request services or resources and **servers** provide them over a network. The two sides are separate programs, usually on different machines, that communicate using an agreed protocol such as HTTP.

### Problem It Solves

Before this model, each user often held their own copy of data and logic. That caused:

- **Inconsistent data**: every user saw different versions.
- **Hard updates**: fixing a bug meant updating every machine.
- **Weak security**: sensitive data and rules lived on untrusted devices.
- **Poor sharing**: collaboration was difficult.

Centralizing data and business rules on servers solves these problems: one source of truth, one place to update, and one place to enforce security.

### How It Works

1. The client creates a **request** (what it wants, with identity and parameters).
2. The network carries the request to the server.
3. The server authenticates, validates, executes logic, and uses data stores.
4. The server returns a **response** (status plus data).
5. The client renders the result.

The contract between them is the **API**. As long as the contract holds, either side can change internally. This independence is the foundation of modern scalable systems.

### Thin versus Thick Clients

| Type | Where logic lives | Example | Trade-off |
|---|---|---|---|
| **Thin client** | Mostly on the server; client only displays | Traditional server-rendered website | Easy updates and security; heavy server load and latency |
| **Thick (rich) client** | Significant logic on the client | Mobile app, single-page app, desktop app | Fast, responsive UI and offline support; harder updates and more security care |

Rule: **never trust the client**. Even if the client validates input for convenience, the server must validate again.

### Tiered Architectures

| Architecture | Layout | When it fits |
|---|---|---|
| **1-tier** | UI, logic, and data in one program on one machine | Local desktop utilities |
| **2-tier** | Client talks directly to a database | Small internal tools; risky for the public internet |
| **3-tier** | Presentation, application (business logic), and data tiers | Most web and mobile products |
| **N-tier** | Adds gateways, caches, queues, search, and services | Large-scale systems |

In a **3-tier** design:

- **Presentation tier**: browser or mobile app.
- **Application tier**: servers that hold business logic and expose APIs.
- **Data tier**: databases and storage.

The client never talks to the database directly. The application tier is the **gatekeeper** that enforces authentication, authorization, validation, and business rules.

### Stateless versus Stateful

- A **stateless** server treats every request independently; all needed context arrives with the request (for example, a token) or is loaded from shared storage.
- A **stateful** server remembers earlier interactions in its own memory.

Stateless servers are easy to scale and replace. If state is required (sessions, carts), keep it in a **shared store** such as a database or distributed cache, or in a signed token held by the client.

### Communication Patterns

| Pattern | How it works | Best for | Drawback |
|---|---|---|---|
| **Request-response** | Client asks, server answers once | Most APIs | Client must initiate |
| **Polling** | Client asks repeatedly | Simple updates | Wasteful and delayed |
| **Long polling** | Server holds the request until data exists | Moderate real-time needs | Holds connections open |
| **Server-sent events** | Server pushes a one-way stream | Live feeds, progress updates | One direction only |
| **WebSocket** | Persistent two-way connection | Chat, games, collaboration | Stateful connections are harder to scale |

### Client-Server versus Peer-to-Peer

In **peer-to-peer (P2P)**, every node acts as both client and server (for example, BitTorrent). It avoids a central bottleneck but makes consistency, security, and control harder. Most business products use client-server because they need central control, trust, and a single source of truth.

## Flowchart or Architecture Diagram

```mermaid
flowchart LR
    U[User] --> CL[Client: Web or Mobile App]
    CL -->|HTTPS request| LB[Load Balancer]
    LB --> A1[App Server 1]
    LB --> A2[App Server 2]
    A1 --> CA[(Shared Cache)]
    A2 --> CA
    A1 --> DB[(Primary Database)]
    A2 --> DB
    DB --> RP[(Read Replica)]
    A1 -->|Response| CL
```

### How to Read the Diagram

- The **client** is the presentation tier and sends HTTPS requests.
- The **load balancer** spreads requests across identical, stateless **application servers**.
- Both servers share a **cache** and **database**, so either can serve any user.
- The database has a **read replica** for scaling reads and improving availability.
- Responses flow back to the client through the same path.
- Notice that no client connects directly to the database.

## Technical Deep Dive

### Server Responsibilities

A server typically handles:

- **Authentication and authorization**: who are you, and what may you do?
- **Validation**: reject malformed or malicious input.
- **Business logic**: pricing, inventory, order rules.
- **Data access**: reads and writes to storage.
- **Orchestration**: calling other services.
- **Observability**: logs, metrics, and traces.
- **Protection**: rate limiting and error handling.

### Client Responsibilities

- Render the UI and capture input.
- Perform convenience validation for fast feedback.
- Cache data locally and handle retries gracefully.
- Handle network failure, slow responses, and offline mode.

### Performance Implications

- Every network call adds latency; reduce **round trips** by batching and by returning only needed data.
- Chatty clients that make many small calls slow the experience; design APIs around screens and use cases.
- Caching at the client, edge, and server reduces repeated work.

### Scalability

- Scale the application tier horizontally behind a load balancer when it is stateless.
- The data tier is usually the harder bottleneck, solved later with replication, caching, and sharding.

### Reliability and Failure Scenarios

- **Server failure**: the load balancer routes around it using health checks.
- **Network failure**: the client needs timeouts and retries with backoff.
- **Database failure**: replicas and failover protect availability.
- **Duplicate requests from retries**: need idempotency (covered later).

### Security

- Always use **HTTPS**, validate input on the server, and authorize every request.
- Keep secrets out of client code, because clients can be inspected and modified.

### Maintainability and Limitations

- Clear API contracts allow client and server teams to work independently.
- A central server can become a **single point of failure** and a bottleneck if not replicated.

## Real-World Example

Consider an **illustrative** ride-booking app in the style of Uber. This is a simplified hypothetical design, not a statement about any company's real architecture.

- The **mobile client** shows a map and sends a ride request.
- The **application tier** authenticates the rider, validates the pickup location, and calls a matching service.
- The **data tier** stores trips, users, and payments.
- Live driver location uses a **persistent connection** (WebSocket-style) because polling every second would waste bandwidth and add delay.
- The booking endpoint stays **stateless**; trip state is stored in a shared database so any server can continue the flow.

## Trade-Offs and Engineering Decisions

| Decision | Option A | Option B | Choose A when | Choose B when |
|---|---|---|---|---|
| Client type | Thin client | Thick client | SEO, simplicity, and central control matter | Rich interactivity and offline use matter |
| State | Stateless server | Stateful server | You need easy scaling and failover | Low-latency persistent sessions are essential |
| Updates | Polling | WebSocket or SSE | Updates are rare and simple | Real-time delivery is required |
| Architecture | 2-tier | 3-tier | Small private internal tool | Public, secure, scalable product |

What changes as scale grows:

- **Traffic increases**: add load balancers and more stateless servers.
- **Data grows**: add caching, replication, and later sharding.
- **Reliability needs rise**: remove single points of failure and add health checks.
- **Cost pressure**: avoid persistent connections and over-provisioning unless needed.

## Most Important FAQs

### Why should clients never connect directly to the database?

Direct access exposes credentials, bypasses business rules, makes security enforcement difficult, and tightly couples every client to the schema. The application tier provides a controlled, auditable gateway.

### What is the difference between a 3-tier and a microservices architecture?

**3-tier** describes logical layers (presentation, application, data). **Microservices** describes how the application tier is split into independently deployable services. A microservices system can still be viewed as 3-tier.

### Where should session state live?

Prefer a shared store such as a distributed cache or database, or a signed token such as JWT held by the client. Avoid keeping it only in one server's memory.

### When should I use WebSockets instead of HTTP polling?

Use WebSockets when you need low-latency, frequent, two-way updates such as chat or collaborative editing. Use plain request-response when updates are infrequent.

### Is client-server always better than peer-to-peer?

No. P2P can reduce server cost and bottlenecks for large file distribution, but client-server gives stronger control, security, and consistency for most business applications.

### What is the biggest risk of a central server?

It can become a **single point of failure** and bottleneck. Replication, load balancing, and health checks reduce the risk.

## System Design Interview Questions

### Beginner

**Q: What is client-server architecture?**  
**Interview-ready answer:** It is a model where clients send requests and servers process them and return responses over a network, centralizing data and business logic.  
**Example:** A mobile banking app calling bank servers.  
**Common mistake:** Saying the client and server must be different physical machines; they are different roles.  
**Likely follow-up:** What are the advantages of centralizing logic?

### Intermediate

**Q: Why are stateless servers preferred in scalable systems?**  
**Interview-ready answer:** Any instance can handle any request, so you can add, remove, or replace servers freely behind a load balancer, and failures do not lose user context.  
**Example:** Store carts in Redis or a database rather than server memory.  
**Common mistake:** Claiming the whole system is stateless; state still exists in data stores.  
**Likely follow-up:** How would you handle login sessions statelessly?

### Advanced

**Q: Design the communication between client and server for a live sports score app.**  
**Interview-ready answer:** Use request-response for initial page data, then server-sent events or WebSockets for live updates, with a pub/sub backend and fallback to polling if connections fail.  
**Example:** One-way score updates fit SSE well.  
**Common mistake:** Using WebSockets for everything without considering connection scaling cost.  
**Likely follow-up:** How do you scale millions of open connections?

### Commonly Repeated

**Q: Explain 3-tier architecture and why the client does not talk to the database.**  
**Interview-ready answer:** The presentation tier handles UI, the application tier enforces logic and security, and the data tier stores data. The gateway layer protects the database and centralizes rules.  
**Common mistake:** Forgetting authorization and validation in the application tier.  
**Likely follow-up:** Where would caching fit?

## Whiteboard Practice

Draw a **3-tier architecture for a food-delivery app**.

Include:

- Mobile client and web client.
- Load balancer and at least two stateless app servers.
- Shared cache and primary database with a read replica.
- A separate real-time channel for live order tracking.

Show arrows for request and response flow, and mark which parts are stateless.

Write assumptions: 100,000 daily users, evening peak traffic, and orders that must never be lost.

Consider trade-offs: polling versus WebSocket for tracking, cache freshness for menus, and replica lag.

A good solution shows tier separation, no direct client-to-database access, and a clear place for session state.

## Independent Assignment

### Conceptual Questions

1. Define client-server architecture in your own words.
2. Compare thin and thick clients with one example each.
3. Explain 1-tier, 2-tier, and 3-tier architecture.
4. What is the difference between stateless and stateful servers?
5. Compare polling, long polling, SSE, and WebSocket in one sentence each.

### Technical Reasoning Questions

1. Why is a 2-tier architecture risky for a public mobile app?
2. Your app servers store sessions in memory and you add a load balancer. What breaks and how do you fix it?
3. Why must the server re-validate input that the client already validated?

### Diagram Exercise

Draw a sequence diagram of a login request through client, load balancer, app server, cache, and database, including the failure path for wrong credentials.

### Mini-Design Task

Design the client-server communication for a **collaborative notes app** where two users edit the same note. Choose the communication pattern, state handling, and failure behavior, and justify each choice.

## Quick Revision Notes

- **Client** requests; **server** serves; the **API** is the contract.
- Centralization gives a single source of truth, easier updates, and stronger security.
- **3-tier** means presentation, application, and data; clients never touch the database directly.
- **Stateless** servers scale easily; keep state in shared stores or tokens.
- Choose **polling, SSE, or WebSocket** by update frequency and direction.
- **Never trust the client**; validate on the server.
- Central servers risk being single points of failure; replicate them.
- Reduce round trips to reduce latency.

## Five Recall Questions with Answers

1. **What problem does client-server architecture solve?**  
   It centralizes data and logic, giving one source of truth, simpler updates, and stronger security.

2. **What are the three tiers in 3-tier architecture?**  
   Presentation, application (business logic), and data tiers.

3. **Why are stateless servers easier to scale?**  
   Any server can handle any request, so instances can be added or replaced freely.

4. **When would you choose WebSockets over polling?**  
   When you need frequent, low-latency, two-way updates such as chat.

5. **Why should the server validate input again?**  
   Because clients can be modified or bypassed and cannot be trusted.

## References

- MDN Web Docs — Client-Server Overview — https://developer.mozilla.org/en-US/docs/Learn/Server-side/First_steps/Client-Server_overview
- MDN Web Docs — HTTP overview — https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview
- Microsoft Azure Architecture Center — N-tier architecture style — https://learn.microsoft.com/azure/architecture/guide/architecture-styles/n-tier
- Google SRE Book — https://sre.google/sre-book/
