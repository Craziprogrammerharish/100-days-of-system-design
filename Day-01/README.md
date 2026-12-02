# Day 01 — What Is System Design?

**Harish B.**  
*Gen AI Engineer | Programmer | Forward Deployed Engineer (FDE) | Data Scientist*  
**100-Day System Design Mastery Program — Phase A: Engineering and System Design Foundations**

| Field | Details |
|---|---|
| **Day** | 01 |
| **Topic** | What Is System Design? |
| **Difficulty** | Beginner |
| **Estimated study time** | 30–45 minutes for the core lesson; 1.5–2 hours including practice |
| **Prerequisites** | None |
| **Company interview relevance** | Microsoft, Amazon, Google, Meta, Netflix, Walmart, Stripe, Uber, Flipkart, and most product-based companies |
| **Revision schedule** | Same day, Day 4, Day 8, and during cumulative revision |

---

## Learning Objectives

By the end of Day 1, you should be able to:

- Explain what **system design** means and why it is different from writing code.
- Distinguish between **High-Level Design (HLD)** and **Low-Level Design (LLD)**.
- Identify the major components of a web-based software system.
- Explain core quality attributes: **scalability, reliability, availability, consistency, latency, maintainability, security, and cost efficiency**.
- Draw and explain a basic client-server architecture.
- Ask clarifying questions before proposing a design.
- Understand that every architectural decision involves a **trade-off**.

## Prerequisite Refresh

No prior system-design knowledge is required.

You should only understand one basic idea: software receives input, processes it, stores or retrieves data, and returns an output. For example, when you search for a product on an e-commerce website, the website sends your search text to a server, the server finds matching products, and the browser displays the results.

## Concept from First Principles

### What Is System Design?

**System design** is the process of deciding how different parts of a software system should work together to satisfy user needs, business goals, and technical constraints.

A software system is much more than application code. It includes clients, servers, APIs, databases, caches, queues, networks, storage systems, monitoring tools, and deployment infrastructure.

For example, when you open a food-delivery application:

- The mobile app is the **client**.
- The application backend processes your request.
- The restaurant service finds nearby restaurants.
- The database stores menus, orders, and user profiles.
- The payment service processes payments.
- The notification service sends order updates.

System design is the discipline of deciding how these components communicate, where data is stored, how failures are handled, and how the system grows safely.

### Why System Design Exists

A small application may work well with one server and one database. However, successful products must handle millions of users, large amounts of data, unexpected traffic, hardware failures, security threats, and cost pressure.

System design exists to build systems that are:

- **Scalable**: Able to handle more users, requests, and data.
- **Reliable**: Able to work correctly even when some components fail.
- **Available**: Able to serve users when they need the system.
- **Secure**: Able to protect users, data, and resources.
- **Maintainable**: Easy to understand, change, test, and operate.
- **Cost-efficient**: Able to meet requirements without unnecessary expense.

A good engineer does not simply add more servers. A good engineer understands the actual bottleneck, defines the requirement, evaluates alternatives, and chooses a solution with justified trade-offs.

### HLD versus LLD

| Area | High-Level Design (HLD) | Low-Level Design (LLD) |
|---|---|---|
| Main question | “What are the major components and how do they interact?” | “How should each component be implemented?” |
| Focus | Architecture, services, databases, caches, queues, APIs | Classes, interfaces, methods, data structures, relationships |
| Example | “Use an API gateway, user service, order service, cache, and database.” | “Create an `OrderService` class with `createOrder()`, `OrderRepository`, and `PaymentStrategy`.” |
| Interview usage | System-design interview rounds | Machine-coding and object-oriented design rounds |
| Output | Architecture diagram, component responsibilities, data flow | Class diagram, interfaces, method signatures, implementation plan |

**HLD** answers the system-level question: *What are we building and how do the major pieces fit together?*

**LLD** answers the implementation-level question: *How should each piece be designed in code?*

## Flowchart or Architecture Diagram

```mermaid
flowchart LR
    U[User] --> C[Client: Browser or Mobile App]
    C -->|HTTPS request| GW[API Gateway]
    GW --> APP[Application Server]
    APP --> CACHE[(Cache)]
    APP --> DB[(Database)]
    CACHE --> APP
    DB --> APP
    APP -->|HTTPS response| C
    C --> U
```

### How to Read the Diagram

- The **user** interacts with a **client**, such as a browser or mobile application.
- The client sends an **HTTPS request** to the **API gateway**.
- The API gateway routes the request to the appropriate **application server**.
- The application server first checks the **cache** for frequently accessed data.
- If the required data is not available in the cache, the server reads it from the **database**.
- The application server returns a response to the client.
- The client displays the result to the user.

This is a simplified architecture. Production systems often add load balancers, message queues, object storage, search systems, monitoring, authentication services, and multiple data centers.

## Technical Deep Dive

### Core Quality Attributes

| Attribute | Meaning | Example |
|---|---|---|
| **Scalability** | Ability to handle increased load by adding resources or improving architecture | A service supports 1,000 requests per second today and 100,000 requests per second later |
| **Reliability** | Ability to perform the intended function correctly, even during partial failures | A failed server does not corrupt an order or lose a payment |
| **Availability** | Percentage of time a system is usable | 99.9% availability allows approximately 8.76 hours of downtime per year |
| **Latency** | Time taken to complete one operation | A product-search request returns in 200 milliseconds |
| **Throughput** | Amount of work completed per unit of time | A service processes 5,000 requests per second |
| **Consistency** | Agreement and correctness of data across replicas or services | A payment status must not become inconsistent after a retry |
| **Maintainability** | Ease of understanding, modifying, testing, and operating the system | A new engineer can safely add a feature without breaking unrelated functionality |
| **Security** | Protection of data, users, and system resources | Passwords are hashed and APIs enforce authorization |
| **Cost efficiency** | Meeting requirements without unnecessary infrastructure expense | Avoid running expensive GPU servers for workloads that do not need them |

### The Engineering Mindset

Strong system designers do not begin by choosing a database, framework, or cloud provider. They begin by understanding the problem.

The correct sequence is:

1. Understand the problem and users.
2. Clarify functional and non-functional requirements.
3. Estimate traffic, storage, bandwidth, and memory.
4. Define APIs and data models.
5. Propose a high-level architecture.
6. Identify bottlenecks, failure points, and security risks.
7. Improve the design using justified trade-offs.
8. Explain observability, deployment, and future evolution.

This order prevents a common interview mistake: jumping directly to “use Redis” or “use Kafka” without first understanding the requirement.

## Real-World Example

Consider a simplified **URL shortener** such as Bitly.

A user submits a long URL. The system creates a unique short code, stores the mapping between the short code and the original URL, and later redirects visitors from the short URL to the destination.

An illustrative HLD could include:

- A client that submits long URLs.
- An API service that creates and resolves short links.
- A database that stores the mapping from short code to long URL.
- A cache for frequently accessed short links.
- Analytics storage for click events.

This system will be designed completely on Day 92. Even this apparently simple product requires decisions about uniqueness, storage, caching, traffic, analytics, failure handling, and abuse prevention.

## Trade-Offs and Engineering Decisions

### Monolith versus Microservices

| Decision | Advantages | Disadvantages | When to choose |
|---|---|---|---|
| **Monolith** | Simple deployment, easy local development, fewer network calls, easier initial debugging | Can become difficult to scale and maintain as the codebase grows | Early-stage products, small teams, unclear service boundaries |
| **Microservices** | Independent deployment and scaling, clear team ownership, technology flexibility | More operational complexity, network failures, distributed debugging, higher infrastructure cost | Large systems with clear service boundaries and independent scaling needs |

Do not choose microservices because they sound modern. Choose them when independent scaling, ownership, or deployment requirements justify the additional complexity.

### Cache versus Database

A **cache** is fast temporary storage. A **database** is durable long-term storage.

Use a cache when:

- The same data is read frequently.
- Slightly stale data is acceptable.
- Database load must be reduced.
- Response time is critical.

Do not use a cache as the only source of truth for critical data such as payment records, inventory reservations, or user credentials.

## Most Important FAQs

### What is the difference between system design and software architecture?

**System design** is the broader process of designing an entire software system, including its components, data flow, infrastructure, security, scalability, and operational concerns.

**Software architecture** is a major part of system design. It defines the structural organization of the system, such as monolithic architecture, microservices, event-driven architecture, or layered architecture.

### Why can a system be scalable but not reliable?

A system can scale by adding more servers, but it may still fail if it has a single point of failure, incorrect failover, data loss, unsafe retries, or poor monitoring.

For example, adding 100 web servers does not improve reliability if all of them depend on one database that fails.

### Is more servers always better?

No. Adding servers can improve capacity, but it may also introduce complexity, cost, data-sync issues, and new failure points. First identify the bottleneck: CPU, memory, database, network, cache, or external service.

### What is a single point of failure?

A **single point of failure (SPOF)** is a component whose failure causes the entire system or an important part of it to fail.

Examples include one database instance without a replica, one message broker without redundancy, or one authentication service with no fallback.

### What is a trade-off?

A **trade-off** is a decision where improving one property may reduce another.

For example, adding a cache can reduce latency and database load, but it introduces stale-data risk and cache-invalidation complexity.

### What should I do first in a system-design interview?

Clarify the problem. Ask about users, core features, traffic, data size, latency targets, consistency needs, availability requirements, and constraints. Only then propose an architecture.

## System Design Interview Questions

### Beginner

**Q: What is system design?**  
**Interview-ready answer:**  
System design is the process of defining the architecture, components, data flow, and trade-offs of a software system so that it meets functional and non-functional requirements.

**Common mistake:** Saying system design is only about choosing databases or drawing boxes.

**Likely follow-up:** What is the difference between functional and non-functional requirements?

### Intermediate

**Q: What is the difference between HLD and LLD?**  
**Interview-ready answer:**  
HLD defines major components, their responsibilities, interactions, and technology-level architecture. LLD defines implementation details such as classes, interfaces, methods, data structures, and relationships.

**Example:**  
For an e-commerce system, HLD may define an order service, payment service, inventory service, and database. LLD may define an `Order` class, `PaymentStrategy` interface, and `InventoryRepository`.

**Common mistake:** Treating LLD as only drawing class diagrams.

**Likely follow-up:** How would you decide whether to use inheritance or composition?

### Advanced

**Q: Why can a system be scalable but not reliable?**  
**Interview-ready answer:**  
A system can scale by adding servers, but still fail if it has a single point of failure, incorrect failover, data loss, or unsafe retries. Scalability addresses capacity; reliability addresses correct behavior under failures.

**Example:**  
Adding 100 web servers does not help if all of them depend on one database that fails.

**Common mistake:** Assuming more servers automatically means higher reliability.

**Likely follow-up:** How would you identify a single point of failure?

## Whiteboard Practice

Draw a basic architecture for a **blog website** where users can read articles and authors can publish articles.

Your diagram should include:

- User and client.
- API gateway or application server.
- Article service.
- Database.
- Cache.
- Read path and write path.

Write these assumptions:

- Readers are much more frequent than authors.
- Articles should remain available if traffic increases.
- Published articles should not disappear after a server restart.

Do not worry about choosing a specific cloud provider or database product yet.

## Independent Assignment

### Conceptual Questions

1. What is the difference between system design and software architecture?
2. Define HLD and LLD in your own words.
3. What is the difference between scalability and availability?
4. Why is a cache not always a replacement for a database?
5. What is a trade-off in system design?

### Technical Reasoning Questions

1. A website becomes slow during a sale. List at least five possible reasons.
2. Why might adding more application servers fail to improve performance?
3. How can improving consistency reduce availability or increase latency?

### Diagram Exercise

Draw a simple architecture for a food-delivery app. Show the user, client, API gateway, order service, restaurant service, database, and payment service.

### Mini-Design Task

Write a one-page design brief for a **notes-taking app**. Include:

- Functional requirements.
- Non-functional requirements.
- Main components.
- One important trade-off.

## Quick Revision Notes

- **System design** decides how components work together.
- **HLD** focuses on architecture; **LLD** focuses on implementation.
- **Scalability** means handling growth; **reliability** means correct behavior despite failures.
- **Availability** means the system is usable when needed.
- **Latency** is response time; **throughput** is work completed per unit time.
- **Consistency** concerns agreement and correctness of data.
- Always clarify requirements before proposing an architecture.
- Every design decision has trade-offs.
- Identify the bottleneck before choosing a technology.

## Five Recall Questions with Answers

1. **What is system design?**  
   It is the process of designing the components, interactions, data flow, and trade-offs of a software system.

2. **What does HLD focus on?**  
   Major components, their responsibilities, interactions, and overall architecture.

3. **What does LLD focus on?**  
   Classes, interfaces, methods, data structures, and implementation details.

4. **What is the difference between latency and throughput?**  
   Latency is the time for one operation; throughput is the amount of work completed per unit time.

5. **Why are trade-offs important?**  
   Because improving one property, such as consistency or security, can affect latency, cost, complexity, or availability.

## References

- Microsoft Azure Architecture Center — Cloud design patterns and reliability guidance: https://learn.microsoft.com/azure/architecture/
- Google SRE Book — Service reliability and production engineering: https://sre.google/sre-book/
- MDN Web Docs — HTTP overview: https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview
- AWS Well-Architected Framework — Operational excellence, reliability, and cost optimization: https://aws.amazon.com/architecture/well-architected/
