# Architecture Discussion: Event-Driven Refactoring Strategy

## Title
**Refactoring Direct Function Calls to Event-Driven Architecture: Design Direction & Trade-offs**

---

## Background

The current system relies on **synchronous, direct function calls** between tightly coupled service modules:

- **UserService** → calls **EmailService** directly
- **OrderService** → calls **PaymentService** directly  
- **OrderService** → calls **NotificationService** directly

This approach works for small systems but has created concerns about:
- Tight coupling between services
- Difficult independent scaling
- Cascading failure propagation
- Limited ability to add consumers without modifying existing code

A proposal has emerged to refactor toward an **event-driven architecture**, but the intended design pattern and implementation strategy remain undefined.

---

## Problem Statement

**The core ambiguity:** We have agreed that event-driven patterns *might* improve our system, but we have **NOT consensus on**:

1. **Architecture Pattern**: Which event-driven pattern should we adopt?
   - In-process pub/sub event bus?
   - Message queue (RabbitMQ, Kafka, Azure Service Bus)?
   - Hybrid approach?

2. **Scope of Refactoring**: Which service interactions should become asynchronous?
   - All of them?
   - Only non-critical paths?
   - Should certain flows remain synchronous?

3. **Failure Handling**: How do we handle failures in async scenarios?
   - Retry policies?
   - Dead-letter queues?
   - Compensation patterns?
   - Distributed transactions?

4. **Performance vs. Consistency**: What are our true requirements?
   - Do we need immediate consistency or eventual consistency?
   - What latency is acceptable for each interaction?

**This ambiguity blocks implementation** and risks divergent solutions across the codebase.

---

## Design Options

### **Option 1: In-Process Event Bus (Event Emitter Pattern)**

**Overview:**  
Implement a lightweight, in-memory event bus running within the same process. Services emit events when state changes; other services subscribe and react.

**Architecture:**
```
UserService
    ↓ (emits)
  Event Bus (in-memory)
    ↓ (subscribes)
EmailService, LoggingService, AnalyticsService
```

**Implementation Example:**
```csharp
// Simple in-process event bus
public interface IEventBus
{
    void Publish<T>(T @event);
    void Subscribe<T>(Action<T> handler);
}

// UserService emits an event
public class UserService
{
    public void CreateUser(User user)
    {
        // ... business logic ...
        _eventBus.Publish(new UserCreatedEvent { UserId = user.Id });
    }
}

// EmailService reacts
public class EmailService
{
    public EmailService(IEventBus eventBus)
    {
        eventBus.Subscribe<UserCreatedEvent>(
            @event => SendWelcomeEmail(@event.UserId)
        );
    }
}
```

**Pros:**
- ✅ Simple to implement; minimal infrastructure
- ✅ Low latency; events processed immediately in the same process
- ✅ Good for tightly integrated features on shared infrastructure
- ✅ Easy debugging and testing within a single deployment unit
- ✅ No additional operational complexity (no message broker to manage)

**Cons:**
- ❌ Events are lost if the process crashes before handlers complete
- ❌ All subscribers must be in the same process; cannot scale independently
- ❌ No built-in persistence or retry mechanisms
- ❌ Difficult to add external consumers (mobile apps, third-party integrations)
- ❌ Single-process bottleneck; cannot distribute load across machines

**When It's Suitable:**
- Monolithic architecture with shared deployment
- Internal feature integrations that don't require cross-service resilience
- Fast feedback loops where immediate consistency is critical

---

### **Option 2: Message Queue with External Broker (Distributed Event Pattern)**

**Overview:**  
Decouple services via a durable message broker (RabbitMQ, Apache Kafka, Azure Service Bus). Services publish events to a broker; subscribers consume asynchronously from separate processes.

**Architecture:**
```
UserService
    ↓ (publishes)
Message Broker (RabbitMQ/Kafka/Service Bus)
    ↓ (subscribes)
EmailService, NotificationService, AnalyticsService
(separate processes/containers)
```

**Implementation Example:**
```csharp
// UserService publishes to broker
public class UserService
{
    public async Task CreateUserAsync(User user)
    {
        // ... business logic ...
        await _messagePublisher.PublishAsync(
            new UserCreatedEvent { UserId = user.Id, Email = user.Email }
        );
    }
}

// EmailService independently consumes
public class EmailService : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        await _messageConsumer.SubscribeAsync<UserCreatedEvent>(
            async @event => await SendWelcomeEmailAsync(@event.Email),
            ct
        );
    }
}
```

**Pros:**
- ✅ Events persist in the broker; resilient to process failures
- ✅ Services scale independently; each can have multiple instances
- ✅ Easy to add new consumers without modifying producers
- ✅ Built-in retry policies, dead-letter handling, and monitoring
- ✅ Enables cross-organizational integrations (external APIs, webhooks)
- ✅ Clear async/fire-and-forget semantics reduce coupling

**Cons:**
- ❌ Increased operational complexity (broker setup, monitoring, backup)
- ❌ Higher latency; messages travel through network
- ❌ Eventual consistency; subscribers may lag behind producers
- ❌ Additional infrastructure cost
- ❌ Requires careful handling of message ordering (for some use cases)
- ❌ Potential for duplicate message processing (at-least-once delivery)

**When It's Suitable:**
- Microservices architecture with independent deployments
- Systems where resilience and loose coupling are critical
- Applications requiring cross-service data consistency without tight contracts
- Scenarios where subscribers can tolerate event latency

---

### **Option 3: Hybrid Approach (Synchronous + Asynchronous)**

**Overview:**  
Use direct calls for **critical paths requiring immediate responses** (e.g., payment processing, order validation); use async events for **non-critical notifications** (e.g., emails, analytics, logging).

**Architecture:**
```
OrderService
    ├─ (sync call) → PaymentService (critical)
    ├─ (sync call) → InventoryService (critical)
    └─ (async event) → Message Broker
        ├─ EmailService (notification, non-critical)
        ├─ AnalyticsService (tracking, non-critical)
        └─ LoggingService (audit, non-critical)
```

**Implementation Example:**
```csharp
public class OrderService
{
    public async Task<OrderResult> ProcessOrderAsync(Order order)
    {
        // Critical path: must succeed for order to complete
        var paymentResult = await _paymentService.ChargeAsync(order.Amount);
        if (!paymentResult.Success)
            throw new PaymentFailedException();

        var reservationResult = await _inventoryService.ReserveAsync(order.Items);
        if (!reservationResult.Success)
            throw new InventoryUnavailableException();

        // Save order
        await _orderRepository.SaveAsync(order);

        // Non-critical path: best-effort async notifications
        await _eventBus.PublishAsync(
            new OrderCreatedEvent { OrderId = order.Id }
        );

        return new OrderResult { Success = true, OrderId = order.Id };
    }
}
```

**Pros:**
- ✅ Balances consistency (critical paths) with coupling reduction (non-critical paths)
- ✅ Critical operations retain immediate reliability
- ✅ Non-critical services can scale independently
- ✅ Pragmatic; doesn't force async on inherently synchronous workflows
- ✅ Allows gradual migration: can refactor critical paths later if needed

**Cons:**
- ❌ Mixed patterns increase cognitive load; harder to reason about flow
- ❌ Risk of inconsistency: async handlers may fail while sync operation succeeded
- ❌ Requires careful classification of "critical" vs. "non-critical"
- ❌ More complex testing; both sync and async paths must be validated
- ❌ Can become a dumping ground for "we'll make it async later" (technical debt)

**When It's Suitable:**
- Mature systems with mixed requirements (some strict consistency, some loose)
- Transitional architecture during migration from monolith to microservices
- Systems with clear separation between user-facing operations and background tasks

---

## Trade-offs Comparison

| Aspect | **Option 1: In-Process** | **Option 2: Message Broker** | **Option 3: Hybrid** |
|--------|--------------------------|------------------------------|----------------------|
| **Resilience** | Low (in-memory) | High (durable) | Medium (split approach) |
| **Latency** | Ultra-low (<1ms) | Medium (network) | Mixed |
| **Scalability** | Single process | Independent services | Per-path |
| **Complexity** | Low | High (broker ops) | Medium (mixed logic) |
| **Infrastructure** | None | Broker, networking | Both |
| **Loose Coupling** | Moderate | High | High (for async) |
| **Data Consistency** | Immediate | Eventual | Immediate (sync) + Eventual (async) |
| **Suitable for Monolith** | ✅ Yes | ⚠️ Possible | ✅ Yes |
| **Suitable for Microservices** | ❌ No | ✅ Yes | ✅ Yes |

---

## Open Questions

Before deciding, the team must answer:

### **Business & Requirements**
1. **What is our target architecture?** Are we building a monolith, microservices, or hybrid? This shapes all downstream decisions.
2. **Scalability needs:** Do individual services need to scale independently now, or is this a future concern?
3. **Resilience requirements:** If Email fails, should the order still complete? How often can we tolerate email delays?
4. **Consistency model:** Do all systems need real-time consistency, or can some be eventually consistent?

### **Technical Constraints**
5. **Infrastructure:** Do we have an available message broker (RabbitMQ, Kafka, Service Bus)? Budget for one?
6. **Deployment model:** Are we deploying as single instances or containerized microservices?
7. **Team expertise:** Does the team have experience with distributed systems, eventual consistency, saga patterns?
8. **Monitoring & observability:** Can we effectively trace async execution across services?

### **Migration & Risk**
9. **Migration strategy:** Do we refactor all interactions at once, or incrementally?
10. **Backwards compatibility:** How do we handle the transition period when some services use direct calls and others use events?
11. **Failure scenario:** If we choose async events, how do we handle missing/duplicate/out-of-order events?

### **Timeline & Trade-offs**
12. **Time to implement:** Which option aligns with our release timeline?
13. **Technical debt:** Is one approach more likely to become problematic long-term?
14. **Team velocity:** Will the complexity of our chosen approach slow down feature development?

---

## Suggested Next Steps

1. **Schedule an architecture review meeting** with:
   - Backend leads
   - DevOps/infrastructure team
   - Product manager (to clarify business requirements)

2. **Create a decision matrix** scoring each option against:
   - Current and future scalability needs
   - Resilience requirements
   - Infrastructure constraints
   - Timeline

3. **Prototype a pilot implementation** for the highest-risk interaction (e.g., OrderService → NotificationService):
   - Implement using the leading option
   - Measure latency, complexity, operational overhead
   - Gather team feedback

4. **Document the final decision** with:
   - Chosen approach
   - Rationale (why other options were rejected)
   - Implementation timeline
   - Success metrics

5. **Establish clear ownership** of the refactoring effort to prevent ad-hoc divergence

---

## Conclusion

**This document presents three viable paths forward**, each with distinct trade-offs. The right choice depends on:
- Our architectural vision (monolith vs. microservices)
- Business resilience and consistency requirements
- Infrastructure and operational maturity
- Team expertise and capacity

**We cannot proceed with implementation** until the team aligns on these foundational questions. This discussion aims to surface those ambiguities and enable an informed, consensus-driven decision.
