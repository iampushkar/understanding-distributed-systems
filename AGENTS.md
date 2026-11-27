# AGENT.md — Distributed Systems Case Studies Repository

## Purpose & Scope
This repository holds hands-on case studies and Java implementations based on *Understanding Distributed Systems* (2nd Edition) by Roberto Vitillo.
Coding agents use this file to build, test, and document each case study consistently without over-engineering or altering established invariants.

## Repository Layout
```text
understanding-distributed-systems-labs/
├── AGENT.md
├── README.md
├── shared-chaos-harness/
├── 01-idempotent-payments/
├── 02-raft-leader-election/
├── 03-transactional-outbox/
├── 04-cascading-failure-resiliency/
└── 05-tracing-and-slos/
```
Each numbered case study directory (`01-*` through `05-*`) contains:
* `README.md`: Problem statement, contract/invariants, design notes, and pseudocode.
* `notes.md`: Chapter takeaways and reflection answers.
* `src/`: Java implementation and automated tests.

## Tech Stack & Conventions
* **Language:** Java (17, 21, or 25 compatible; prefer clean records, `java.net.http.HttpClient`, and standard concurrency utilities).
* **Web / Service Framework:** Spring Boot (minimal dependencies—add only what the case study requires).
* **Testing:** JUnit 5 for unit, concurrency, and fault-injection tests.
* **Build Tool:** Maven (`pom.xml`) with standard lifecycle commands (`mvn test`).

## Working Rules for Coding Agents
1. **Stay Scoped to the Active Case Study:** When working inside `0X-<topic>/`, modify files only in that folder and `shared-chaos-harness/` (if explicitly needed). Do not refactor unrelated case studies.
2. **Preserve Core Invariants First:** Before optimizing or adding features, verify that domain invariants hold under concurrency and injected faults (for example, at-most-once balance debit in `01-idempotent-payments`).
3. **Keep Dependencies Minimal:** Favor standard JDK classes (`ConcurrentHashMap`, `CompletableFuture`, `HttpClient`, `ExecutorService`) and Spring Boot starters over heavy third-party frameworks unless the assignment specifically tests that mechanism.
4. **Separate Fault Injection from Business Logic:** Keep chaos modes (`SLOW_PROCESSING`, `DROP_RESPONSE`, simulated crashes, delays) in interceptors, test harnesses, or explicit fault-injection hooks—never mixed into core state transitions.
5. **Write Determinable Tests:** Avoid flaky `Thread.sleep`-only assertions where latches, timeouts, or state checks can verify outcomes reliably. Always run `mvn test` after code changes and report exact test results.
6. **Documentation Style:** Keep `README.md` and `notes.md` concise, clear, and technical. Match existing HTTP status codes, headers, and field names when extending an existing case study.

## How to Start a Case Study Session
When asked to implement or extend a case study:
1. Read `0X-<topic>/README.md` and `notes.md` first.
2. Check existing classes and tests in `0X-<topic>/src/`.
3. Implement incremental changes with clear package boundaries (`api`, `service`, `model`, `test`).
4. Run the test suite and summarize what changed, what tests pass, and any remaining edge cases.