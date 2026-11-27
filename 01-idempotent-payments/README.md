# Case Study 01: Idempotent Payment Endpoint & Retry Storm Simulation

**Book Reference:** *Understanding Distributed Systems* (2nd Ed.) — Chapters 1–5  
**Language / Stack:** Java (Spring Boot, `java.net.http.HttpClient`, JUnit 5)

---

## 1. Problem Statement

A client sends a payment request (`POST /api/v1/payments`) over an unreliable network. The network can delay, drop, or duplicate packets, and clients automatically retry when a request times out.

When a read timeout occurs, the client cannot know the server's true state:
1. The request never reached the server.
2. The server failed before debiting the account.
3. The server debited the account, but the response was lost or delayed past the client timeout.

If the server processes retries without idempotency or atomic state transitions, a single timeout can cause duplicate debits or race conditions under concurrent retries.

### Requirements
* **Header `Idempotency-Key`:** Required non-blank key per logical payment attempt; return `400 Bad Request` if missing.
* **Header `X-Chaos-Mode`:** Optional (`NONE`, `SLOW_PROCESSING`, `DROP_RESPONSE`; default `NONE`).
* **Request Body:** JSON with `accountId`, `amount`, and `currency`.
* **Invariant:** A valid payment key debits the account **at most once** and returns a consistent outcome across sequential and concurrent retries.

---

## 2. Solution

### Core Design
1. **Canonical Payload Hashing:** Normalize `amount` (for example, `100.0` and `100.00` normalize to `100`) and compute a `SHA-256` hash of `(accountId, normalizedAmount, currency)`.
2. **Atomic Key Claim (`IN_PROGRESS`):** Use `ConcurrentHashMap.putIfAbsent(key, inProgressRecord)` so only one thread can claim a new key and start the debit.
3. **State Handling for Existing Keys:**
    * **Payload hash mismatch:** Return `422 Unprocessable Entity`.
    * **Status `IN_PROGRESS`:** Do not debit again; return `409 Conflict` with header `Retry-After: 1`.
    * **Status `COMPLETED`:** Do not debit again; return the saved HTTP status and response payload.
4. **Execution & Error Handling:**
    * **Success:** Debit the account balance once, persist status `COMPLETED` with HTTP `201` and the transaction receipt, and return `201 Created`.
    * **Business failure (e.g., insufficient balance):** Persist status `COMPLETED` with HTTP `400` so retries return the same rejection.
    * **Unexpected system crash:** Remove the `IN_PROGRESS` record so the client can safely retry.
5. **Chaos Boundary:**
    * `SLOW_PROCESSING`: Pause (`400 ms`) before debiting to expose concurrent race conditions.
    * `DROP_RESPONSE`: Commit the debit and save `COMPLETED` first, then pause (`3000 ms`) before replying to trigger a client timeout (`500 ms`).

### Pseudocode

```text
FUNCTION handlePayment(key, request, chaosMode):
  IF key IS BLANK:
    RETURN 400 BAD_REQUEST

  IF chaosMode == SLOW_PROCESSING:
    sleep(400 ms)

  payloadHash = sha256(normalize(request))
  newRecord = Record(key, payloadHash, status = IN_PROGRESS)
  existing = store.putIfAbsent(key, newRecord)

  IF existing IS NOT NULL:
    IF existing.payloadHash != payloadHash:
      RETURN 422 UNPROCESSABLE_ENTITY
    IF existing.status == IN_PROGRESS:
      RETURN 409 CONFLICT WITH header "Retry-After: 1"
    IF existing.status == COMPLETED:
      RETURN existing.httpStatus, existing.cachedResponse

  TRY:
    debitOnce(request.accountId, request.amount)
    response = PaymentResponse(id = newUuid(), status = "SETTLED")
    store.put(key, Record(key, payloadHash, COMPLETED, 201, response))
    result = (201 CREATED, response)
  CATCH InsufficientFundsException AS err:
    store.put(key, Record(key, payloadHash, COMPLETED, 400, err.message))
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
* **Lost response retry:** Trigger `DROP_RESPONSE`, catch timeout, retry with `NONE`, verify HTTP `201` and single debit (`1000.00 -> 900.00`).
* **Concurrent storm:** Send 10 parallel requests with `SLOW_PROCESSING`, verify one `201` and nine `409` responses, retry `409` calls after backoff, and verify identical transaction IDs and balance `900.00`.
* **Payload mismatch:** Reuse a `COMPLETED` key with a different `amount` and verify HTTP `422`.
* **Key expiry:** Expire records after a test TTL (e.g., `5s`) and verify a reused key runs as a new payment.