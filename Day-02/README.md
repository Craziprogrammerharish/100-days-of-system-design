# Day 02 — How Software Systems Work

**Harish B.**  
*Gen AI Engineer | Programmer | Forward Deployed Engineer (FDE) | Data Scientist*  
**100-Day System Design Mastery Program — Phase A: Engineering and System Design Foundations**

| Field | Details |
|---|---|
| **Day** | 02 |
| **Topic** | How Software Systems Work: Clients, Servers, Processes, Threads, and Request Handling |
| **Difficulty** | Beginner |
| **Estimated study time** | 30–45 minutes core lesson; 1.5–2 hours including practice |
| **Prerequisites** | Day 1 — What Is System Design? |
| **Company tags** | Microsoft, Amazon, Google, Meta, Netflix, Walmart, Stripe, Uber, Flipkart |
| **Revision schedule** | Same day, Day 5, Day 9, cumulative revision |

---

## Learning Objectives

By the end of Day 2, you should be able to:

- Explain what happens, step by step, when a user clicks a button in an app.
- Define **client**, **server**, **program**, **process**, **thread**, **CPU**, **memory**, and **I/O**.
- Explain how a server handles many users at the same time.
- Distinguish **CPU-bound** work from **I/O-bound** work.
- Explain why a single server eventually becomes a bottleneck.
- Draw the internal path of one request inside a server.

## Prerequisite Refresh

From Day 1, remember three ideas:

- **System design** decides how components work together to meet requirements.
- A system has clients, servers, APIs, databases, caches, and networks.
- Every design choice involves trade-offs.

Today we look inside the "application server" box from Day 1 and understand how it actually runs.

## Concept from First Principles

### The Basic Idea

Every software system answers one question repeatedly: **"Someone asked for something; how do we produce the right answer quickly and safely?"**

- The **client** is the program that asks (browser, mobile app, another service).
- The **server** is the program that listens, does work, and responds.
- The **request** is the message asking for work; the **response** is the answer.

A server is just a program running on a computer that stays alive, waiting for requests on a network address and port.

### Program, Process, and Thread

| Term | Meaning | Analogy |
|---|---|---|
| **Program** | Code stored on disk, not running | A recipe book |
| **Process** | A running instance of a program with its own memory space | A kitchen cooking one recipe |
| **Thread** | A unit of execution inside a process; threads share the process memory | Cooks working in the same kitchen |
| **CPU core** | Hardware that executes instructions | A stove burner |
| **Memory (RAM)** | Fast, temporary working storage | The kitchen counter |
| **Disk / SSD** | Slower, durable storage | The pantry |

The operating system **scheduler** decides which thread runs on which CPU core and for how long. When there are more threads than cores, the OS rapidly switches between them. This is called **context switching**, and it has a cost.

### Why Servers Must Handle Many Requests

One user is easy. Thousands of users arrive at once. A server needs a strategy to handle many requests concurrently:

1. **One process, one request at a time**: simple, but others wait. Not viable for real products.
2. **Thread per request**: each request gets a thread. Easy to reason about, but threads consume memory and context switching grows costly.
3. **Thread pool**: a fixed set of reusable worker threads takes requests from a queue. This limits resource use.
4. **Event loop (asynchronous I/O)**: one or few threads handle many connections by not blocking while waiting for I/O. Node.js and many modern frameworks use this idea.
5. **Multiple processes**: several server processes run in parallel, often behind a load balancer.

### CPU-Bound versus I/O-Bound Work

- **CPU-bound**: the work needs computation, such as image resizing or running a model. More CPU cores help.
- **I/O-bound**: the work mostly waits on a database, disk, or another service. Asynchronous handling or more concurrency helps.

This distinction guides almost every scaling decision. If you scale the wrong resource, you spend money and gain nothing.

### Concurrency versus Parallelism

- **Concurrency**: managing multiple tasks in overlapping time periods; they may take turns on one core.
- **Parallelism**: tasks literally run at the same instant on multiple cores.

A system can be concurrent without being parallel. Interviewers often test this difference.

## Flowchart or Architecture Diagram

```mermaid
flowchart LR
    C[Client] -->|1. Request| NIC[Network Interface]
    NIC --> OS[OS Network Stack and Socket]
    OS --> Q[Request Queue]
    Q --> W1[Worker Thread 1]
    Q --> W2[Worker Thread 2]
    W1 --> LOGIC[Business Logic]
    W2 --> LOGIC
    LOGIC --> CACHE[(Cache)]
    LOGIC --> DB[(Database)]
    LOGIC --> EXT[External Service]
    LOGIC -->|2. Response| C
```

### How to Read the Diagram

- The client sends a request that arrives at the server's **network interface**.
- The operating system places it in a **socket** and hands it to the server process.
- The request waits in a **queue** until a **worker thread** is free.
- The worker executes **business logic**, which may call the cache, database, or an external service.
- The worker builds the response and sends it back to the client.
- If the queue grows faster than workers drain it, latency rises and requests may time out.

## Technical Deep Dive

### Lifecycle of a Request Inside a Server

1. **Accept**: the server accepts a network connection on a port (for example, 443 for HTTPS).
2. **Parse**: the server reads bytes and parses them into a structured request: method, path, headers, body.
3. **Authenticate and validate**: confirm who is calling and whether the input is valid.
4. **Route**: choose the handler for the path, such as `GET /orders/123`.
5. **Execute logic**: run business rules and call dependencies.
6. **Serialize**: convert the result into a format such as JSON.
7. **Respond**: send the status code, headers, and body.
8. **Log and measure**: record latency, status, and trace identifiers.

### Performance Implications

- **Latency** equals queue wait time plus processing time plus dependency time plus network time.
- Slow dependencies dominate: one slow database query can hold a worker thread and starve other requests.
- **Thread pool exhaustion** occurs when all workers are blocked waiting; new requests queue up and eventually time out.

### Scalability

- **Vertical scaling (scale up)**: use a bigger machine with more CPU and RAM. Simple, but limited and a single point of failure.
- **Horizontal scaling (scale out)**: run more machines behind a load balancer. This requires servers to be **stateless**, meaning no user-specific data lives only in one server's memory.

### Reliability and Failure Scenarios

- **Process crash**: an unhandled error kills the server process; a supervisor or orchestrator restarts it.
- **Memory leak**: memory grows until the OS kills the process (out-of-memory kill).
- **Deadlock**: threads wait on each other forever.
- **Overload**: too many requests; without limits the server collapses for everyone. Good systems shed load or apply rate limits.

### Security and Maintainability

- Validate all input; never trust the client.
- Run servers with least privilege and keep secrets out of code.
- Keep handlers thin, and separate business logic from transport details so code stays testable.

### Operational Concerns

Monitor CPU, memory, thread-pool usage, queue depth, error rate, and latency percentiles (p50, p95, p99). Averages hide tail latency problems.

## Real-World Example

Consider an **illustrative** checkout request in an e-commerce app such as Walmart or Amazon. This is a simplified hypothetical design, not a claim about their real architecture.

- The mobile app sends `POST /checkout`.
- A worker thread validates the token, loads the cart from a cache, and checks inventory in a database.
- The worker calls a payment service, which is I/O-bound and slow.
- If the server blocks one thread per payment call, a payment slowdown can exhaust the thread pool and make unrelated endpoints, such as product search, slow too.
- A better design uses timeouts, separate thread pools or services for risky dependencies, and asynchronous handling for non-critical work such as email.

## Trade-Offs and Engineering Decisions

| Model | Advantages | Disadvantages | When to choose |
|---|---|---|---|
| **Thread per request** | Simple mental model | Memory heavy; context switching at high concurrency | Low to moderate traffic, simple services |
| **Thread pool** | Bounded resources; reusable threads | Pool exhaustion if work blocks | Typical web backends |
| **Event loop (async)** | Handles many idle connections cheaply | Blocking code freezes the loop; harder debugging | I/O-heavy, high-connection workloads |
| **Multi-process** | Isolation; uses all cores | More memory; needs coordination | CPU-bound work and fault isolation |

Decision guidance:

- Identify whether the bottleneck is **CPU, memory, I/O, or a dependency** before scaling.
- As traffic grows, move from a single server to a stateless fleet behind a load balancer.
- As reliability needs grow, add redundancy, health checks, and timeouts.
- As cost matters, right-size instances and avoid over-provisioning.

## Most Important FAQs

### What is the difference between a process and a thread?

A **process** has its own isolated memory. **Threads** live inside a process and share its memory, which makes communication cheap but creates risks such as race conditions.

### Why does adding threads not always make a server faster?

Threads consume memory and add context-switching overhead. If the work is CPU-bound and cores are saturated, more threads only add overhead. If the bottleneck is the database, more threads can make it worse.

### What is a race condition?

A **race condition** occurs when the outcome depends on the unpredictable timing of threads accessing shared data, such as two requests both reading stock count 1 and both selling the last item.

### What does stateless mean, and why does it matter?

A **stateless** server keeps no user-specific data between requests; state lives in a database or cache. Any server can then handle any request, enabling horizontal scaling and easy replacement.

### What is tail latency?

**Tail latency** is the slow end of the latency distribution, such as p99. A system with a fast average can still give many users a poor experience.

### Why are timeouts essential?

Without a timeout, a slow dependency holds a worker indefinitely. Timeouts free resources and allow fallback behavior.

## System Design Interview Questions

### Beginner

**Q: What happens when you click a button in a web app?**  
**Interview-ready answer:** The client sends a request over the network; the server accepts it, parses it, runs business logic, may call a cache or database, and returns a response that the client renders.  
**Example:** Clicking "Add to cart" sends `POST /cart/items`.  
**Common mistake:** Skipping the server-internal steps and describing only the browser.  
**Likely follow-up:** Where could latency appear in this path?

### Intermediate

**Q: How does a server handle thousands of concurrent users?**  
**Interview-ready answer:** It uses worker thread pools or an event loop to multiplex connections, bounds resources with queues and limits, and scales horizontally with stateless instances behind a load balancer.  
**Example:** Ten stateless instances each running a pool of 200 workers.  
**Common mistake:** Saying "just add more servers" without noting statelessness.  
**Likely follow-up:** What breaks if session data is stored in server memory?

### Advanced

**Q: A slow payment service is making unrelated endpoints slow. Why, and how do you fix it?**  
**Interview-ready answer:** Blocked workers waiting on payments exhaust the shared thread pool. Fix with timeouts, bulkheads (isolated pools), circuit breakers, and asynchronous processing where possible.  
**Example:** Give checkout its own bounded pool so search is unaffected.  
**Common mistake:** Increasing the pool size, which only delays exhaustion.  
**Likely follow-up:** How do you choose the timeout value?

### Commonly Repeated

**Q: Concurrency versus parallelism?**  
**Interview-ready answer:** Concurrency is handling multiple tasks in overlapping time; parallelism is executing them simultaneously on multiple cores.  
**Common mistake:** Treating them as synonyms.  
**Likely follow-up:** Can a single-threaded event loop be concurrent?

## Whiteboard Practice

Draw the **internal request path** of an API server for `GET /products/42`.

Include:

- Client, load balancer, and two server instances.
- Inside one server: socket, request queue, worker pool, handler, cache, and database.
- Arrows for request and response, labeled with steps.

Write these assumptions: 2,000 requests per second at peak, 20 ms average database time, and a pool of 100 workers.

Consider these trade-offs: pool size versus memory, cache hit rate versus staleness, and timeout length versus user experience.

A good solution shows where requests wait, where they can fail, and how you detect overload.

## Independent Assignment

### Conceptual Questions

1. Define program, process, and thread.
2. What is a context switch and why is it costly?
3. Explain CPU-bound versus I/O-bound work with one example each.
4. What does it mean for a server to be stateless?
5. Explain concurrency versus parallelism.

### Technical Reasoning Questions

1. A server has 100 workers and each request takes 50 ms of blocked database time. Estimate the maximum requests per second per server.
2. Why can increasing thread count reduce performance?
3. Why is p99 latency more informative than average latency for user experience?

### Diagram Exercise

Draw a failure flow showing what happens when a downstream service becomes slow: queue growth, thread exhaustion, timeouts, and recovery.

### Mini-Design Task

Design the request-handling model for a **photo-upload endpoint** and a **product-search endpoint** on the same server. Decide whether they should share worker pools and justify your choice.

## Quick Revision Notes

- **Client** asks; **server** listens and responds.
- **Process** has isolated memory; **threads** share it.
- The OS **scheduler** assigns threads to cores; switching costs time.
- **CPU-bound** needs more cores; **I/O-bound** needs better concurrency or async.
- **Concurrency** is overlapping; **parallelism** is simultaneous.
- Stateless servers enable horizontal scaling.
- Latency equals queueing plus processing plus dependencies plus network.
- Always set **timeouts**; isolate risky dependencies.
- Watch tail latency, not only averages.

## Five Recall Questions with Answers

1. **What is the difference between a process and a thread?**  
   A process has isolated memory; threads run within a process and share its memory.

2. **What is thread pool exhaustion?**  
   All workers are blocked, so new requests queue and time out.

3. **Why must servers be stateless for horizontal scaling?**  
   So any instance can serve any request and instances can be added or replaced freely.

4. **What is the difference between CPU-bound and I/O-bound work?**  
   CPU-bound work is limited by computation; I/O-bound work is limited by waiting on disk, network, or dependencies.

5. **Why does p99 latency matter?**  
   It reveals slow experiences hidden by averages and often drives user satisfaction.

## References

- Operating Systems: Three Easy Pieces (free online) — https://pages.cs.wisc.edu/~remzi/OSTEP/
- MDN Web Docs — HTTP overview — https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview
- Google SRE Book — https://sre.google/sre-book/
- Microsoft Azure Architecture Center — https://learn.microsoft.com/azure/architecture/
