# Case Study 04: Cascading Failure, Load Shedding & Circuit Breaker

**Book Reference:** *Understanding Distributed Systems* (2nd Ed.) — Chapters 13–18  
**Stack:** Java (concurrency primitives, `CompletableFuture` / `ExecutorService`, JUnit 5)

---

## 1. Problem Statement

When a downstream service degrades from fast responses to slow responses under high concurrency, upstream callers holding open threads or firing unbounded retries can exhaust thread pools and cause a retry storm across the system.

Your task is to model a latency-degrading downstream service and protect the call path using downstream load shedding, an upstream circuit breaker, and exponential backoff with full jitter inside a timeout budget.

### Requirements & Invariants
* **Downstream Capacity:** Fast path (around `20 ms`) up to `50` concurrent requests; degrades sharply (around `3000 ms`) when overloaded without protection.
* **Load Shedding:** Reject excess concurrency immediately (such as `503 Service Unavailable`) via a bounded permit (`Semaphore`) rather than queuing unbounded work.
* **Circuit Breaker:** Transition across `CLOSED`, `OPEN`, and `HALF_OPEN` states based on failure/timeout rate in a sliding window, cooldown timer, and probe requests.
* **Retries & Budget:** Use exponential backoff with full jitter and enforce a strict timeout budget.
* **Determinism:** Inject `Clock`/sleeper and `Random`/jitter source so circuit transitions, backoff, and timeout-budget tests are deterministic.
* **Invariant:** Overload fails fast without exhausting upstream threads, and the system recovers automatically once downstream health returns.

---

## 2. Solution & Pseudocode

1. **Semaphore Load Shedding:** Acquire a permit with zero wait (`tryAcquire()`); if unavailable, return `503` immediately so the downstream service stays within its concurrency limit.
2. **Circuit Breaker:** Track recent outcomes (`success` vs. `failure/timeout`). Open the circuit when failures exceed the threshold; after cooldown, allow limited `HALF_OPEN` probes to close or reopen.
3. **Jittered Retry Within Budget:** Retry transient failures up to a cap while checking remaining request deadline budget (`now < deadline`), sleeping `random(0, min(maxBackoff, baseBackoff * 2^attempt))`.

```text
FUNCTION handleDownstreamRequest(req):
  IF NOT concurrencySemaphore.tryAcquire():
    RETURN 503 SERVICE_UNAVAILABLE
  TRY:
    RETURN executeWork(req) // ~20 ms under bounded load
  FINALLY:
    concurrencySemaphore.release()

FUNCTION callWithResiliency(req, budgetMs):
  deadline = nowMs() + budgetMs
  attempt = 0

  LOOP:
    IF NOT circuitBreaker.allowRequest():
      RETURN 503 CIRCUIT_OPEN

    outcome = invokeDownstream(req, remainingMs = max(1, deadline - nowMs()))
    circuitBreaker.record(outcome)

    IF outcome.isSuccess() OR NOT outcome.isRetryable():
      RETURN outcome

    attempt += 1
    IF attempt > maxRetries OR nowMs() >= deadline:
      RETURN 504 TIMEOUT_OR_EXHAUSTED

    backoff = randomBetween(0, min(maxBackoffMs, baseBackoffMs * (1 << attempt)))
    sleep(min(backoff, max(0, deadline - nowMs())))
```

### Verification Tests
* **Burst load shedding:** Send a high-concurrency burst and verify excess requests reject fast without hanging upstream workers.
* **Circuit breaker lifecycle:** Induce failures to open the circuit, verify fast-fail while `OPEN`, then recover through `HALF_OPEN` to `CLOSED`.
* **Jitter & timeout budget:** Verify retries spread over time and stop when the timeout budget expires.