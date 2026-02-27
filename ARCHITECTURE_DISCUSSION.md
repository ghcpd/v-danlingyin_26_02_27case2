# Architecture Discussion: Event-Driven Refactor Proposal

## Background

The existing codebase is organised around synchronous service calls. The primary pathways are:

- `UserService` invokes `EmailService` directly to send welcome or notification emails.
- `OrderService` calls `PaymentService` to charge a customer.
- `OrderService` also contacts `NotificationService` for order-related alerts.

These direct function calls form a tightly coupled graph of dependencies. Each invocation happens in-process and in the same request thread, giving predictable ordering but limited flexibility.

## Problem Statement

A proposal has emerged to refactor the system towards an event-driven architecture. The goal is to decouple producers from consumers, improve scalability, and make it easier to extend behavior (e.g. adding new listeners). However, the proposal lacks clarity on several core design decisions:

- Should we build a simple in-process event bus or adopt a standalone message queue (e.g. Kafka/RabbitMQ) or abstract over both?
- Which paths remain synchronous (critical operations like payments) versus asynchronous (notifications)?
- What failure handling and retry semantics are appropriate?
- How will we coordinate transactional consistency across services?

Without resolving these questions, the architecture direction is ambiguous and stakeholders cannot evaluate effort or impact.

## Design Options

### Option 1: In-Process Event Bus

Implement a lightweight pub/sub mechanism within the application runtime (e.g. observer pattern or library like Guava EventBus).

- Producers publish events to the bus, and registered handlers consume them.
- All components remain in the same process and can be wired up at startup.
- Synchronous by default but handlers could spawn background tasks.

### Option 2: External Message Queue

Introduce a dedicated messaging infrastructure (e.g. Kafka, RabbitMQ, AWS SQS).

- Services publish events to queues/topics.
- Consumers run as separate workers or the same service reading from the broker.
- Enables true asynchronous processing, horizontal scaling, and persistent buffering.

### Option 3: Hybrid / Abstraction Layer

Define an abstract event interface in the codebase and implement multiple backends (in-process for local dev, external broker for production).

- Critical flows can still invoke synchronous helpers.
- Allows incremental rollout and testing.

```text
EventPublisher.publish(new OrderCreated(...));
// under the hood: either bus.post or broker.send
```

## Trade-offs

| Concern | In-Process Bus | External Message Queue | Hybrid/Abstraction |
|--------|----------------|-------------------------|--------------------|
| **Coupling** | Low within process, higher across deployments | Low globally, services decoupled | Flexible; depends on implementation |
| **Scalability** | Limited by single instance | High; brokers handle load, consumers scale separately | Scales if backed by external broker |
| **Reliability** | No persistence; events lost on crash | Persistence ensures delivery; retries possible | Depends on chosen backend |
| **Latency** | Minimal; direct call | Added network hop; potential batching | Configurable per backend |
| **Operational overhead** | None extra | Manage broker, monitor queues | Extra complexity for abstraction and runtime detection |
| **Failure handling** | Exceptions bubble to original request | Broker supports dead-letter queues, retry policies | Can choose per-environment |
| **Transactional consistency** | Harder to guarantee outside call stack | Requires distributed transactions or event sourcing | Same challenges as external queue |
| **Development complexity** | Simple to implement and debug | More infrastructure, more tests | Highest initial complexity but flexible |

## Open Questions

1. **Synchronous vs Asynchronous**: Which interactions are safe to make fully asynchronous? Are there business rules requiring immediate acknowledgement (e.g. payments)?
2. **Event Schema & Versioning**: How should we model events and evolve them over time? Do we need a contract registry?
3. **Failure Semantics**: What retry and dead-letter strategies do we need for each event type? Who owns monitoring and alerting?
4. **Deployment Scope**: Are services going to be deployed together or as independent units? How will we handle service discovery for an external message broker?
5. **Local Development**: Should developers be able to run the entire system without spinning up a broker? How close should the in-process bus mimic production behavior?
6. **Transactional Guarantees**: Do we require exactly-once delivery or is at-least-once acceptable? How will we handle compensating actions?
7. **Performance Metrics**: What latency and throughput targets are we aiming for, and how do they vary by event type?

## Suggested Next Steps

1. **Stakeholder Workshop**: Gather product, QA, and ops to discuss synchronous requirements and failure tolerance.
2. **Prototype Options**: Build small proofs-of-concept for both in-process bus and broker-based approach to evaluate developer experience.
3. **Define Event Model**: Draft an initial set of event types, schemas, and versioning guidelines.
4. **Operational Plan**: Research managed message services or choose infrastructure; draft monitoring and alert requirements.
5. **Iterate Design Document**: Update this discussion with feedback and converge on a direction, leaving room for incremental migration.

> _This document is intended to guide team discussion and should not be construed as a final architectural decision._