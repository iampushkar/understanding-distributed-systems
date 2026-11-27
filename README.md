# Understanding Distributed Systems Labs

Hands-on Java case studies based on *Understanding Distributed Systems* (2nd Edition) by Roberto Vitillo.

## Prerequisites
- Java 17, 21, or 25
- Maven 3.9+

## Repository Layout
```text
understanding-distributed-systems-labs/
├── AGENTS.md
├── README.md
├── 01-idempotent-payments/            # Week 1: Reliable Links, APIs & Idempotency (Ch 1–5)
├── 02-raft-leader-election/           # Week 2: System Models, Failure Detection & Time (Ch 6–9)
├── 03-transactional-outbox/           # Week 3: Replication, Consistency & Transactions (Ch 9–12)
├── 04-cascading-failure-resiliency/   # Week 4: Scalability & Resiliency (Ch 13–18)
└── 05-tracing-and-slos/               # Week 5: Testing, Delivery & Observability (Ch 19–22)
```

Each case study contains a `README.md` with the problem, invariants, solution, and verification tests, plus a `src/` directory for implementation.

## Running a Case Study
```bash
cd 01-idempotent-payments
mvn test
```

## Trade-off Log
Capture key design trade-offs and lessons learned per case study in the corresponding `README.md` or implementation notes as work progresses.
