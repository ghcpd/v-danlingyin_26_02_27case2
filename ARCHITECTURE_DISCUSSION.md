# Architecture Discussion: Event-Driven Refactor Proposal

## Background

The current system is structured as a set of synchronous service calls between modules. Core call flows include:

- **UserService → EmailService** (sending emails during user lifecycle events)
- **OrderService → PaymentService** (processing payments during order checkout)
- **OrderService → NotificationService** (sending notifications after order events)

In this architecture, each consumer is invoked directly and immediately by the caller. The caller is responsible for handling errors and retries in the same execution context.

## Problem Statement

A proposal has been raised to refactor the system to an event-driven architecture (EDA). The high-level goal is to decouple producers and consumers and make the system more resilient and extensible.

However, the proposal is currently ambiguous around key design decisions:

- Should the system use an **in-process event bus** (simple pub/sub within the same runtime) or introduce a **message queue/broker abstraction** (external system, durable queues)?
- Should critical flows remain **synchronous** (request/response) while other work is asynchronous? Or should everything become asynchronous?
- How should **failure handling** and **retries** be orchestrated in an event-driven model (e.g., dead-lettering, retry policies, transactional guarantees)?

Without a clear direction, it is difficult to scope the refactor, estimate impact, and ensure consistent developer expectations.

## Design Options

### Option A: In-Process Event Bus (Lightweight Pub/Sub)

- Introduce a simple event bus abstraction inside the same process/runtime.
- Producers publish events (e.g., `UserCreated`, `OrderPlaced`) to the bus.
- Consumers register handlers for events in the same process.
- Keeps deployment simple: no external infrastructure required.

### Option B: Message Queue / Broker Abstraction (External Queue)

- Introduce an external message queue/broker (e.g., RabbitMQ, Kafka, Azure Service Bus, SQS).
- Producers publish events to a durable queue/topic.
- Consumers subscribe to the queue/topic and consume events independently.
- Enables cross-process, cross-service communication and better fault isolation.

### Option C: Hybrid (Synchronous Critical Path + Asynchronous Side Effects)

- Keep critical business paths (e.g., payment authorization) as synchronous, direct calls or transactional APIs.
- Offload non-critical side effects (e.g., email, notifications, analytics) to an event-driven path.
- Use a combination of direct calls and events depending on the business guarantee required.

## Trade-offs

### Latency vs. Decoupling

- **In-Process Bus**: Lowest latency and simplest. But the call stack is still coupled; a failing consumer can break the producer if not isolated.
- **External Queue**: Introduces network latency and potential eventual consistency but enables true decoupling and resilience to consumer outages.

### Operational Complexity

- **In-Process Bus**: Minimal operational overhead. No infrastructure to manage. Easier for small teams.
- **External Queue**: Requires provisioning, monitoring, and operational maturity (e.g., scaling, availability, security, cost).

### Reliability and Failure Handling

- **In-Process Bus**: Failure handling is typically synchronous; you must add retry logic explicitly and ensure you don’t crash the process.
- **External Queue**: Can provide durable storage, dead-letter queues, and built-in retry policies. But it can also introduce “poison message” management and complexity in ensuring idempotency.

### Deployment and Scaling

- **In-Process Bus**: Scaling is tied to the application instance; scaling consumers requires scaling the whole service.
- **External Queue**: Consumers can scale independently and be deployed separately; message backlog can smooth peaks.

### Consistency and Ordering

- **In-Process Bus**: Easier to reason about ordering and transactional consistency within a single process.
- **External Queue**: Ordering semantics depend on the broker; can be harder to guarantee across partitions/consumers.

## Open Questions

1. **What are the primary pain points we are solving?**
   - Are we focused on decoupling for independent deployments, improving resilience, or enabling scaling and extensibility?

2. **What are the critical flows that must remain synchronous?**
   - Is payment processing a hard requirement to complete before returning success? Are there any other end-to-end latency SLAs?

3. **What reliability guarantees do we need?**
   - Do we need **at-least-once**, **exactly-once**, or **at-most-once** delivery for each event?
   - What is our tolerance for eventual consistency in downstream systems (emails, notifications, analytics)?

4. **What failure handling patterns do we prefer?**
   - Should we rely on external broker dead-letter queues, or manage retries and dead-lettering in-process?
   - How important is it to have 