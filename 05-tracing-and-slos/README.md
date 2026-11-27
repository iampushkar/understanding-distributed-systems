# Case Study 05: Distributed Tracing, Tail Latency & SLI Error Budgets

**Book Reference:** *Understanding Distributed Systems* (2nd Ed.) — Chapters 19–22  
**Stack:** Java (context propagation, `ExecutorService`, structured logs/metrics, JUnit 5)

---

## 1. Problem Statement

Aggregate average latency hides tail-latency spikes (`p99`), and unlinked logs make it hard to trace a slow request across synchronous service hops and background thread pools. Teams also need objective Service Level Indicators (SLIs) and error budgets to judge reliability against Service Level Objectives (SLOs).

Your task is to propagate trace context across synchronous and async boundaries, inject a periodic tail-latency delay in a downstream hop, reconstruct span trees, and compute SLI and error budget metrics.

### Requirements & Invariants
* **Context Propagation:** Carry `traceId`, `spanId`, and `parentSpanId` across service calls and wrap async tasks (`Runnable` / `Callable`) so child spans preserve lineage.
* **Multi-Hop Flow & Tail Latency:** Model `Gateway -> Auth -> Pricing` plus an async audit task, injecting a delay on a small fraction of `Pricing` calls to create a wide `p50` vs. `p99` gap.
* **Structured Span Records:** Record `traceId`, `spanId`, `parentSpanId`, `serviceName`, `durationMs`, and `status`.
* **SLI & Error Budget:** Compute availability and latency SLIs against a configurable SLO (such as `99.0%`), remaining error budget, and burn rate.
* **Determinism:** Inject `Clock` and delay/tail-injection decision sources so span durations and p50/p99 assertions are reproducible in tests.
* **Invariant:** Every slow or failed trace can be reconstructed end-to-end, and error budget calculations update accurately from recorded events.

---

## 2. Solution & Pseudocode

1. **Trace Context & Async Handoff:** Store the active `TraceContext` (`traceId`, `spanId`) in a context holder and wrap submitted `ExecutorService` tasks so they restore the parent context on the worker thread and create a child span.
2. **Tail-Latency Injection:** In `Pricing`, inject an extra delay (such as `600 ms`) on a configurable percentage (such as `5%`) of calls while keeping normal calls fast (around `15 ms`).
3. **SLI & Error Budget Math:** For a window of `total` events and `good` events meeting the SLO (successful and under latency target), `sli = good / total`, `sloTarget = 0.99`, `allowedErrorBudget = 1.0 - sloTarget`, and `remainingBudget = allowedErrorBudget - (1.0 - sli)`.

```text
FUNCTION wrapTask(parentCtx, task):
  RETURN () -> {
    previous = currentContext.get()
    currentContext.set(parentCtx.childSpan())
    TRY:
      RETURN task.run()
    FINALLY:
      recordSpan(currentContext.get())
      currentContext.set(previous)
  }

FUNCTION invokePricing(req):
  span = startChildSpan("Pricing", currentContext.get())
  IF shouldInjectTailDelay(rate = 0.05):
    sleep(600 ms)
  ELSE:
    sleep(15 ms)
  finishSpan(span, status = OK)

FUNCTION computeSliSummary(events, targetRatio = 0.99):
  total = events.size()
  good = count(e IN events WHERE e.success AND e.durationMs <= latencyThresholdMs)
  sli = (total == 0) ? 1.0 : (good / total)
  budgetTotal = 1.0 - targetRatio
  budgetUsed = 1.0 - sli
  remainingBudget = budgetTotal - budgetUsed
  RETURN (sli, remainingBudget)
```

### Verification Tests
* **Span tree reconstruction:** Run a multi-hop request with an async task and verify all spans share `traceId` and link via `parentSpanId`.
* **Tail-latency attribution:** Run a batch with injected `Pricing` delays and confirm `Pricing` accounts for the `p99` spike.
* **SLI & error budget:** Feed batches of good and slow/failed events and verify SLI, remaining error budget, and budget exhaustion when SLO misses exceed budget.