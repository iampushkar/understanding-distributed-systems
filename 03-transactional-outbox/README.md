# Case Study 03: Transactional Outbox & Idempotent Consumer

**Book Reference:** *Understanding Distributed Systems* (2nd Ed.) — Chapters 9–12  
**Stack:** Java (Spring Boot, embedded relational DB such as H2, simulated unreliable broker, JUnit 5)

---

## 1. Problem Statement

Saving an order to a database and publishing an event to a message broker in separate operations creates a **dual-write** hazard. If the database commits and the broker fails—or the service crashes between the two calls—downstream services miss events or drift out of state. Conversely, at-least-once delivery and poller crashes can produce duplicate events at consumers.

Your task is to demonstrate the broken dual-write behavior, implement the Transactional Outbox pattern with a background relay, and make the consumer idempotent.

### Requirements & Invariants
* **Atomic Write:** Order persistence and `OutboxEvent` insertion (`id`, `aggregateId`, `eventType`, `payload`, `published = false`, `createdAt`) happen in a single database transaction.
* **Relay Delivery:** A background poller reads unpublished rows in order, publishes to the broker, and marks `published = true` upon broker acknowledgment.
* **Consumer Deduplication:** A `processed_events` table ensures duplicate event deliveries do not apply downstream state changes more than once.
* **Invariant:** Every committed order is eventually delivered to the consumer, and each event is applied **once**.

---

## 2. Solution & Pseudocode

1. **Broken Baseline:** Save the order first, then call `broker.publish(event)` outside an outbox table; when `broker.publish()` throws, the order exists in the DB without an emitted event.
2. **Transactional Outbox:** Wrap `orderRepository.save(order)` and `outboxRepository.save(unpublishedEvent)` in a single `@Transactional` block.
3. **Relay & Crash Handling:** Poll unpublished events ordered by sequence/creation time. If the poller crashes after `broker.publish()` succeeds and before marking `published = true`, the next poll republishes the event.
4. **Idempotent Consumer:** Insert `event.id` into `processed_events` (or check before applying); ignore already-processed IDs.

```text
FUNCTION placeOrderTransactional(orderRequest):
  BEGIN TRANSACTION
    order = orderRepository.save(newOrder(orderRequest))
    event = OutboxEvent(
      id = newUuid(),
      aggregateId = order.id,
      payload = serialize(order),
      published = false
    )
    outboxRepository.save(event)
  COMMIT TRANSACTION
  RETURN order
END FUNCTION

FUNCTION runOutboxRelay():
  FOR EACH event IN outboxRepository.findUnpublishedOrdered():
    broker.publish(event) // may throw or crash before markPublished
    outboxRepository.markPublished(event.id)

FUNCTION onEventReceived(event):
  IF processedEventsRepository.existsOrInsert(event.id) == ALREADY_EXISTS:
    RETURN // duplicate delivery safely ignored
  applyDownstreamOrderEffect(event)
END FUNCTION
```

### Verification Tests
* **Broken dual-write:** Trigger intermittent broker failures on the unguarded path and verify orphaned orders occur.
* **Outbox resilience:** Inject 50% broker failures and simulated relay crashes after publish; verify all committed orders reach the consumer.
* **Idempotent consumer:** Deliver the same event multiple times and verify downstream state updates only once.