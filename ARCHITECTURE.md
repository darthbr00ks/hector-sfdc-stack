# Integration Architecture

Guidance for connecting Salesforce to the rest of your technology landscape.

> **Every architectural choice has trade-offs. There is no universally correct answer — only answers that are right or wrong for your specific context, team, and constraints. Choose wisely, document your reasoning, and revisit decisions as the system evolves.**

---

## Table of Contents

1. [When to Use Middleware](#when-to-use-middleware)
2. [Data Virtualization](#data-virtualization)
3. [Event-Driven Architecture](#event-driven-architecture)
4. [Choosing the Right Pattern](#choosing-the-right-pattern)
5. [Trade-Off Summary](#trade-off-summary)

---

## When to Use Middleware

Middleware sits between Salesforce and external systems. It translates, routes, transforms, and orchestrates messages so that neither side has to know the other's details.

### When middleware makes sense

**Use middleware when:**

- You have **multiple systems** that all need to talk to each other. Without middleware, every system needs a direct connection to every other system — this is called a point-to-point mesh, and it becomes unmanageable fast.
- You need **data transformation**. The payload Salesforce sends is not the payload the target system wants. Middleware handles the mapping so neither system has to change.
- You need **protocol bridging**. Salesforce speaks REST and SOAP. Some legacy systems speak flat files, JMS, or proprietary formats. Middleware translates.
- You need **retry logic, dead-letter queues, and circuit breakers** at the network layer without building them into every Apex callout.
- You want **centralized logging and monitoring** of all integration traffic in one place.
- You are connecting **more than two systems** to the same data flow. Orchestration belongs in middleware, not in a trigger.
- You need **fan-out**: one event in Salesforce needs to notify five downstream systems.

**Do not use middleware when:**

- You only have **two systems** with a single, stable integration. Point-to-point may be simpler and perfectly adequate.
- The integration is **read-only and low-frequency**. A direct API callout from Apex is fine.
- The middleware platform introduces **organizational overhead** (licensing, specialist skills, deployment pipelines) that outweighs its benefit for the scope of work.
- You would be adding middleware to solve a problem you haven't had yet. Premature abstraction is its own kind of technical debt.

### Common middleware options

| Platform | Typical Use Case |
|---|---|
| MuleSoft (Anypoint) | Enterprise integration, complex transformations, Salesforce-native licensing |
| Dell Boomi | Low-code ETL and integration orchestration |
| Azure Integration Services | Microsoft-stack environments |
| AWS EventBridge / Step Functions | Event routing and workflow orchestration in AWS |
| Kafka / Confluent | High-throughput, real-time event streaming |
| Custom Node/Python service | Simple, well-understood, low-traffic integrations |

### The middleware trap

Middleware solves coordination problems, but it also becomes a new system to maintain, monitor, and scale. If your middleware platform goes down, every integration it owns goes down with it. Design for resilience: idempotent consumers, dead-letter queues, alerting, and runbooks.

---

## Data Virtualization

Data virtualization lets you query and interact with data that lives in an external system as if it were native to Salesforce — without physically copying the data into Salesforce.

### Salesforce Connect and External Objects

Salesforce Connect uses **OData** or custom adapters to create **External Objects** that behave like standard sObjects. Users can see the data in Salesforce UI, relate it to standard records, and developers can query it in SOQL — but the data lives in the external system and is fetched in real time.

```apex
// External objects are queryable just like standard objects
List<Order__x> orders = [
    SELECT ExternalId, Amount__c, Status__c
    FROM Order__x
    WHERE AccountId__c = :accountId
];
```

### When data virtualization makes sense

**Use it when:**

- The external system is the **system of record** and data should never be duplicated.
- Data is **large or changes frequently** — replicating it into Salesforce would require constant ETL jobs to stay current.
- **Regulatory constraints** prevent you from storing certain data inside Salesforce (e.g., PII governed by specific data residency laws).
- You need **real-time accuracy** and stale data is a business problem.
- The use case is **read-heavy** with low write volumes back through Salesforce.

**Do not use it when:**

- You need to run **complex SOQL joins or aggregate queries** — external objects have limited query support and no Apex rollup logic.
- The external system has **poor availability or high latency** — every page load that queries an external object makes an outbound call, and users will feel that latency.
- You need **offline access or caching** — external objects require a live connection.
- The volume of records would cause you to hit **Salesforce Connect row limits** (callouts count against API limits and Connect has its own licensing).
- You need to run **triggers, workflow rules, or Flow** on the data — most automation does not fire on external objects.

### Replication vs. Virtualization

| Concern | Replication (ETL into Salesforce) | Virtualization (Salesforce Connect) |
|---|---|---|
| Data freshness | As fresh as your sync interval | Always real-time |
| Salesforce features | Full (triggers, Flow, reports) | Limited |
| External system load | Batch load during sync | Every query hits the source |
| Storage cost | Salesforce storage consumed | No storage used |
| Complexity | ETL pipeline to build and maintain | Adapter configuration |

Neither approach is inherently better. Pick based on your freshness, feature, and volume requirements.

---

## Event-Driven Architecture

In an event-driven architecture (EDA), systems communicate by publishing and consuming events rather than by calling each other directly. This decouples the producer from the consumer: the publisher does not know or care who is listening.

### Core concepts

- **Event**: a record of something that happened ("Order Created", "Account Updated", "Payment Failed").
- **Producer**: the system or process that publishes the event.
- **Consumer**: any system or process that subscribes to and reacts to the event.
- **Broker**: the infrastructure that receives, stores, and routes events (Kafka, AWS SNS/SQS, Azure Service Bus, Salesforce Platform Events).

### Salesforce and EDA

Salesforce supports event-driven patterns natively through:

| Tool | Description |
|---|---|
| **Platform Events** | Publish/subscribe messaging built into Salesforce. Decouples event producers from consumers. |
| **Change Data Capture (CDC)** | Automatically publishes events when Salesforce records change. External systems subscribe without polling. |
| **Pub/Sub API** | High-throughput, gRPC-based API for streaming Platform Events and CDC events to external systems. |

**Publishing a Platform Event from Apex:**

```apex
Order_Update__e event = new Order_Update__e(
    Order_Id__c   = order.Id,
    New_Status__c = order.Status__c,
    Timestamp__c  = System.now()
);

EventBus.publish(event);
```

**Consuming a Platform Event in a trigger:**

```apex
trigger OrderUpdateTrigger on Order_Update__e (after insert) {
    for (Order_Update__e e : Trigger.new) {
        // React to the event
        OrderService.processStatusChange(e.Order_Id__c, e.New_Status__c);
    }
}
```

### When EDA makes sense

**Use it when:**

- You need **loose coupling**. The producer does not need to know about the consumer. New consumers can be added without touching the producer.
- You need **asynchronous processing**. The producer publishes and moves on; the consumer processes in its own time.
- You need **fan-out**. One event needs to trigger multiple independent reactions (notify a team, update a system, kick off a workflow).
- You have **high-volume write throughput** that would otherwise hit synchronous Apex governor limits.
- You are integrating **multiple external systems** and want a shared message bus rather than point-to-point connections.
- You want **replay and audit**. Event streams can be replayed to reconstruct state, debug issues, or onboard a new consumer.

**Do not use EDA when:**

- You need a **synchronous response**. If the caller needs to know the result immediately (e.g., a real-time validation in a UI), events are not the right tool.
- **Ordering matters and is hard to guarantee**. Out-of-order event delivery is a real problem. If "Order Created" must always be processed before "Order Shipped", you need to design for that explicitly.
- The system is **simple and the overhead isn't justified**. An event bus adds operational complexity. If you have one producer and one consumer, a direct call may be cleaner.
- Your team **lacks the operational maturity** to monitor, alert on, and debug an event stream. An event-driven system that nobody is watching is a liability.

### EDA failure modes to plan for

- **At-least-once delivery**: Events may be delivered more than once. Consumers should be **idempotent** — processing the same event twice should not cause duplicate side effects.
- **Poison messages**: A malformed event can get stuck in a consumer and block processing. Design dead-letter queues and alerting.
- **Eventual consistency**: Consumers process events asynchronously. For a period of time, systems may disagree on the current state of the world. Design your UI and business logic to tolerate this.

---

## Choosing the Right Pattern

These patterns are not mutually exclusive. Real architectures often combine them.

```
External System ──(CDC / Platform Event)──> Salesforce (EDA entry point)
                                                 │
                                           Handler / Service
                                                 │
                              ┌──────────────────┼────────────────────┐
                              ▼                  ▼                    ▼
                       Direct Callout      Middleware           External Object
                      (simple, sync)    (complex, async)       (virtualized)
```

**Decision guide:**

| Situation | Consider |
|---|---|
| Simple, low-frequency, two-system sync | Direct Apex callout |
| Real-time data from external system, no storage needed | Salesforce Connect (data virtualization) |
| External system needs to react to Salesforce changes | Change Data Capture + external consumer |
| Salesforce needs to react to external system changes | Platform Events + trigger/Flow |
| Complex orchestration across many systems | Middleware (MuleSoft, Boomi, etc.) |
| High-throughput async processing | Platform Events or Kafka |

---

## Trade-Off Summary

| Pattern | Pros | Cons |
|---|---|---|
| **Direct integration** | Simple, easy to debug, no extra infrastructure | Tight coupling, hard to scale, no retry built in |
| **Middleware** | Decoupled, centralized logging, handles transformation | New system to maintain, single point of failure risk, cost |
| **Data virtualization** | No duplication, always real-time, respects data residency | Latency on reads, limited Salesforce features, external system availability dependency |
| **Event-driven (async)** | Loose coupling, scales well, fan-out friendly | Eventual consistency, harder to debug, idempotency required |

> **There is no silver bullet.** The right architecture is the one your team can build, operate, and evolve confidently. A simple solution that you understand deeply will almost always outperform a sophisticated one that you don't. Start simple. Add complexity only when the problem demands it.

---

*See also: [APEX_BEST_PRACTICES.md](./APEX_BEST_PRACTICES.md)*
