# Case Study 01: Idempotent Payment Endpoint & Retry Storm Simulation

**Book Reference:** *Understanding Distributed Systems* (2nd Ed.) — Chapters 1–5  
**Stack:** Java (Spring Boot, `java.net.http.HttpClient`, JUnit 5)

---

## 1. Problem Statement

A client sends a payment request (`POST /api/v1/payments`) over an unreliable network that can delay, drop, or duplicate packets, and retries when a read timeout occurs. A timeout leaves the client unable to tell whether the request never arrived, the server failed before debiting, or the server debited the account and lost the response.

Without idempotency and atomic state transitions, retries or concurrent duplicate requests can debit the customer's account multiple times.

### Requirements & Invariants
* **Header `Idempotency-Key`:** Required non-blank key per payment attempt; return `400 Bad Request` if missing or blank.
* **Header `X-Chaos-Mode`:** Optional (`NONE`, `SLOW_PROCESSING`, `DROP_RESPONSE`; default `NONE`).
* **Body:** JSON with `accountId`, `amount`, and `currency`.
* **Invariant:** A valid payment key debits the account **at most once** and returns a consistent outcome across sequential and concurrent retries.

---

## 2. Solution & Pseudocode

1. **Canonical Hashing:** Normalize `amount` (for example, `100.0` and `100.00` normalize identically) and compute a `SHA-256` hash of `(accountId, normalizedAmount, currency)`.
2. **Atomic Claim (`IN_PROGRESS`):** Use `ConcurrentHashMap.putIfAbsent(key, inProgressRecord)` so only one thread claims a new key.
3. **Existing Key Rules:**
   * Hash mismatch: return `422 Unprocessable Entity`.
   * Status `IN_PROGRESS`: do not debit; return `409 Conflict` with `Retry-After: 1`.
   * Status `COMPLETED`: do not debit; return the saved HTTP status and response.
4. **Execution & Faults:**
   * Success: debit once, save `COMPLETED` with `201 Created` and receipt.
   * Deterministic business error (such as insufficient funds): save `COMPLETED` with `400 Bad Request`.
   * Unexpected crash: remove the `IN_PROGRESS` record so the client can retry.
   * Chaos hooks: `SLOW_PROCESSING` sleeps `400 ms` before debiting; `DROP_RESPONSE` commits first, then sleeps `3000 ms` before replying.
5. **Key Expiry (TTL):** Store `createdAt`/`expiresAt` on records and configure a TTL (e.g., 24h in prod, short in tests). On lookup, lazily evict expired `COMPLETED` records before applying existing-key rules; optionally run a scheduled cleanup for memory hygiene. Never evict `IN_PROGRESS` records unless they exceed a separate stale timeout.

```text
FUNCTION handlePayment(key, request, chaosMode, now):
  IF key IS BLANK:
    RETURN 400 BAD_REQUEST

  IF chaosMode == SLOW_PROCESSING:
    sleep(400 ms)

  payloadHash = sha256(normalize(request))
  newRecord = Record(key, payloadHash, IN_PROGRESS, createdAt = now, expiresAt = now + ttl)
  existing = store.putIfAbsent(key, newRecord)

  IF existing IS NOT NULL:
    IF existing.status == COMPLETED AND existing.expiresAt <= now:
      store.remove(key, existing)
      existing = store.putIfAbsent(key, newRecord)
    ELSE IF existing.payloadHash != payloadHash:
      RETURN 422 UNPROCESSABLE_ENTITY
    ELSE IF existing.status == IN_PROGRESS:
      RETURN 409 CONFLICT WITH header "Retry-After: 1"
    ELSE IF existing.status == COMPLETED:
      RETURN existing.httpStatus, existing.cachedResponse

  TRY:
    debitOnce(request.accountId, request.amount)
    response = PaymentResponse(id = newUuid(), status = "SETTLED")
    store.put(key, Record(key, payloadHash, COMPLETED, 201, response, now, now + ttl))
    result = (201 CREATED, response)
  CATCH InsufficientFundsException AS err:
    store.put(key, Record(key, payloadHash, COMPLETED, 400, err.message, now, now + ttl))
    result = (400 BAD_REQUEST, err.message)
  CATCH UnexpectedCrashException AS err:
    store.remove(key)
    result = (500 INTERNAL_SERVER_ERROR, err.message)

  IF chaosMode == DROP_RESPONSE:
    sleep(3000 ms)

  RETURN result
END FUNCTION
```

### Verification Tests (`HttpClient` with `500 ms` timeout)
* **Lost response retry:** Trigger `DROP_RESPONSE`, catch timeout, retry with `NONE`, verify `201 Created` and single debit.
* **Concurrent storm:** Send 10 parallel requests with `SLOW_PROCESSING`, verify one `201` and nine `409` responses, retry `409` calls after backoff, and verify identical transaction IDs and balance.
* **Payload mismatch:** Reuse a `COMPLETED` key with a changed `amount` and verify `422 Unprocessable Entity`.
* **Key expiry:** Use an injectable `Clock`/TTL (short test TTL, e.g. `5s`); advance or wait past expiry and verify a reused key is treated as a new payment while in-flight `IN_PROGRESS` keys are not evicted.