# Case Study 02: Raft Leader Election & Quorum Simulator

**Book Reference:** *Understanding Distributed Systems* (2nd Ed.) — Chapters 6–9  
**Stack:** Plain Java (`ExecutorService`, scheduled timers, message queues, JUnit 5; no external consensus libraries)

---

## 1. Problem Statement

In an asynchronous cluster where nodes can crash or experience network delays, nodes need a deterministic way to elect a single leader without centralized coordination or split-brain leadership.

Your task is to simulate a 5-node Raft leader election cluster in Java over asynchronous message channels with configurable delays/drops and verify election safety and liveness under node failures.

### Requirements & Invariants
* **Cluster Size:** 5 nodes (`N = 5`), majority quorum = `3` (`floor(N / 2) + 1`).
* **Node State:** `currentTerm`, `votedFor`, `role` (`FOLLOWER`, `CANDIDATE`, `LEADER`), and randomized election timeout (such as `150 ms` to `300 ms`).
* **RPCs:** `RequestVote(term, candidateId)` and `AppendEntries(term, leaderId)` (heartbeats).
* **Determinism:** Inject `Clock`, `Random`, and scheduler/timer abstractions so tests can control timeouts and split-vote scenarios without flaky sleeps.
* **Safety Invariant:** At most **one** leader is elected per term.
* **Liveness Invariant:** A new leader is elected when at least `3` of `5` nodes are healthy and able to communicate; election stalls when fewer than `3` nodes are available.

---

## 2. Solution & Pseudocode

1. **Higher Term Rule:** Any node receiving a message with `msg.term > currentTerm` updates `currentTerm = msg.term`, resets `votedFor = null`, and becomes `FOLLOWER`.
2. **Election Trigger:** When a `FOLLOWER` or `CANDIDATE` election timer expires without a valid leader heartbeat, it increments `currentTerm`, becomes `CANDIDATE`, votes for itself, resets its timer, and sends `RequestVote` to all peers.
3. **Vote Granting:** A node grants a vote for `candidateId` in `term` only if `term >= currentTerm` and `(votedFor == null OR votedFor == candidateId)`.
4. **Quorum & Heartbeats:** Once a candidate collects at least `3` votes in its current term, it becomes `LEADER` and sends periodic `AppendEntries` heartbeats to suppress new elections.

```text
ON electionTimeout(node):
  IF node.role == LEADER:
    RETURN
  node.currentTerm += 1
  node.role = CANDIDATE
  node.votedFor = node.id
  votesReceived = 1
  resetRandomizedElectionTimer(node)
  broadcast RequestVote(term = node.currentTerm, candidateId = node.id)

ON receiveRequestVote(node, req):
  IF req.term > node.currentTerm:
    stepDownToFollower(node, req.term)

  IF req.term == node.currentTerm
     AND (node.votedFor == null OR node.votedFor == req.candidateId):
    node.votedFor = req.candidateId
    resetRandomizedElectionTimer(node)
    reply(granted = true, term = node.currentTerm)
  ELSE:
    reply(granted = false, term = node.currentTerm)

ON receiveVoteResponse(node, resp):
  IF resp.term > node.currentTerm:
    stepDownToFollower(node, resp.term)
    RETURN
  IF node.role == CANDIDATE AND resp.term == node.currentTerm AND resp.granted:
    votesReceived += 1
    IF votesReceived >= 3:
      node.role = LEADER
      startHeartbeatLoop(node)
```

### Verification Tests
* **Single leader per term:** Run elections with concurrent timers and split votes; assert at most one leader exists in any term.
* **Leader failover:** Stop the current leader and assert a new leader is elected within a bounded window.
* **Quorum loss and recovery:** Stop 3 nodes and verify no new leader wins; restart 1 stopped node and verify quorum recovery.