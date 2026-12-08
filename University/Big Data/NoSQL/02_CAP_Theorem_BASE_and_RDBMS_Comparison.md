---
title: "02 - CAP Theorem, BASE, and RDBMS Comparison"
type: exam-note
course: NoSQL
module: "Module 1 - NoSQL Foundations"
status: to-study
confidence: low
source: "course: NoSQL mongodb.md"
source_section: "Section 2 (Slides 10-18) & TD NoSQL mongo.md (Part A.1.3, A.1.4)"
tags:
  - exam-prep
  - nosql
  - cap-theorem
  - acid
  - base
---

# 02 - CAP Theorem, BASE, and RDBMS Comparison

This chapter explains why traditional relational databases (RDBMSs) struggle in distributed environments, formalizes the **CAP Theorem** (Consistency, Availability, Partition Tolerance) with concrete replication scenarios, introduces the **BASE** model, and contrasts RDBMS vs. NOSQL.

- [[#1. Limits of RDBMSs: Joins, Referential Integrity, and ACID]]
- [[#2. The CAP Theorem (Brewer 2000)]]
- [[#3. CAP Diagram & Replication Scenarios]]
- [[#4. Worked Consistency, Availability & Partition Examples]]
- [[#5. BASE Properties]]
- [[#6. RDBMS vs. NOSQL Comparison]]
- [[#7. Active Recall Self-Quiz]]

---

## 1. Limits of RDBMSs: Joins, Referential Integrity, and ACID

Traditional RDBMSs rely on two features that become expensive in a distributed system:
- **Join operations:** Complex queries spanning several tables.
- **Referential integrity constraints:** Links (foreign keys) between tables carry a significant cost in a distributed context because linked data is difficult to distribute across nodes.

RDBMSs are transactional and enforce **ACID** properties:

> [!info] Definition: ACID Properties
> - **Atomicity:** A transaction is executed entirely or not at all.
> - **Consistency:** Every transaction respects all integrity constraints after its execution.
> - **Isolation:** The modifications of a transaction are only visible/modifiable once it has been validated.
> - **Durability:** Once a transaction is validated (`commit`), its changes are permanent.
^def-acid

**Why ACID breaks down at scale:** Maintaining strict ACID across an entire distributed system is difficult and comes **at the expense of performance**. Therefore, NOSQL systems **relax ACID properties** or omit multi-record transactions altogether.

---

## 2. The CAP Theorem (Brewer 2000)

> [!abstract] Theorem: CAP Theorem (Brewer, 2000)
> In a distributed system, there are three desired properties:
> 1. **Consistency (C):** All nodes of the system see **exactly the same data at the same time** (each client has the same view of each piece of data at all times).
> 2. **Availability (A):** The loss of nodes does not prevent the survivors from continuing to operate correctly; every request receives a response and data remains accessible.
> 3. **Partition Tolerance (P):** When the system is partitioned (network cut between nodes), no failure less serious than a total network outage prevents it from responding correctly.
>
> **Impossibility Result:** In a distributed system, it is **impossible** to satisfy all 3 properties at the same time $\implies$ you must **choose 2**.
^thm-cap

> [!warning] Exam Trap / Edge Case (TD3 Remark)
> **Wrong intuition:** "A distributed database can freely pick CA (Consistency + Availability) and ignore Partition Tolerance."
> **Correct fact:** In a real distributed environment, network partitions (**P**) are **unavoidable**. Therefore, distributed systems must choose between **CP** (e.g., MongoDB, HBase) and **AP** (e.g., Cassandra, DynamoDB). **CA** only applies to a **single-node** (non-distributed) RDBMS.

---

## 3. CAP Diagram & Replication Scenarios

> **[Diagram / Visual — Slide 13]:** A large triangle with vertices **A** (top), **C** (bottom left) and **P** (bottom right).
> - Vertex A: "Availability: each client can always read and write."
> - Vertex C: "Consistency: each client has the same view of each piece of data at all times."
> - Vertex P: "Partition-Tolerance: the system works despite the physical partitioning of data."
> - *Source slide note:* On Slide 13, the left edge (A–C) is labeled "Systèmes AC" (SGBDR/RDBMS); the right edge (A–P) is printed as "Systèmes CP" (though logically AP by the vertices), and the bottom edge (C–P) is printed as "Systèmes AP" (though logically CP by the vertices). Keep this slide typo in mind if comparing against Slide 21 (see [[03_Types_of_NoSQL_Databases#2. DBMSs Positioned on the CAP Triangle]]).

The three CAP trade-offs work as follows with a write ($v_1 \to v_2$) and two readers ($L_1, L_2$):
- **CA (Consistency + Availability):** A **single database node** receives the write and both reads ($L_1, L_2$). No distribution.
- **CP (Consistency + Partition Tolerance):** Two replicated nodes joined by a **synchronous** replication link. The write and $L_1$ go to node 1, while $L_2$ (reading node 2) **must wait** until the replica is updated to $v_2$.
- **AP (Availability + Partition Tolerance):** Two nodes joined by an **asynchronous** replication link. The write and $L_1$ go to node 1 ($v_2$), while $L_2$ immediately reads node 2, which still holds **$v_1$** (stale, but available).

```mermaid
flowchart TD
    A["A: Availability"] ---|"CA: Single-node RDBMS"| C["C: Consistency"]
    A ---|"AP: Async replication (e.g., Cassandra)"| P["P: Partition Tolerance"]
    C ---|"CP: Sync replication (e.g., MongoDB)"| P
```

---

## 4. Worked Consistency, Availability & Partition Examples

*(Slides 14–16 compare three architectures for a `Users` dataset)*

| Architecture | Setup | Consistency | Availability |
| :--- | :--- | :--- | :--- |
| **Example 1** | 1 single node (`Users A–Z`) | Automatically fully consistent (no distribution) | **0% fault tolerance:** loss of 100% of data if node fails |
| **Example 2** | 2 sharded nodes without replicas (`Users A–M` on server 1, `Users N–Z` on server 2)* | Easily guaranteed (disjoint keys) | **Not highly available:** loss of 50% of data if one node fails |
| **Example 3** | 2 replicated nodes (both `Users A–Z`, writes reproduced across replicas) | Requires inter-node communication; performance degrades as nodes increase | **100% availability** + Load Balancing for concurrent reads |

*\*Note: Slide 14 text accidentally prints `Keys [A-M]` for both servers, whereas the diagram clearly shows `Users A-M` and `Users N-Z`.*

**What happens during a network partition in Example 3? (Slide 16):**
Suppose the 2 replicated DB servers sit in 2 different Data Centers and the network link between them is cut:
- The 2 DBs cannot synchronize their states.
- **Option 1 (Choose A over C):** Allow reads/writes on both DBs $\implies$ the two servers will **no longer be consistent**.
- **Option 2 (Choose C over A):** Disable write operations during the failure $\implies$ **consistency is preserved**, but **availability** of the cluster is lost (example: **bank transactions**).

---

## 5. BASE Properties

> [!info] Definition: BASE Model
> **BASE** stands for **Basically Available, Soft-state, Eventual consistency**:
> - **Basically Available:** The system guarantees availability, as defined in the CAP theorem.
> - **Soft-State:** The state of the system may change over time, even without new inputs, because of the eventual consistency principle.
> - **Eventual Consistency:** Modifications will eventually reach all servers, given enough time.
>
> BASE is more flexible than ACID: it accepts some temporary inconsistencies/errors, whose occurrence is fairly rare.
^def-base

---

## 6. RDBMS vs. NOSQL Comparison

Combining Slide 18 and TD3 Part A.1.4:

| Criteria | Relational Databases (RDBMS / BDR) | NOSQL Databases |
| :--- | :--- | :--- |
| **Data model** | Tables with rows and columns | Documents, Key-Value, Columns, Graphs |
| **Schema** | Rigid and predefined | Dynamic and flexible (Schema-less) |
| **Consistency** | Strong consistency | Eventual consistency |
| **Data volume** | Large amount of data | Enormous amount of data |
| **Scalability** | Vertical (scale up one server; possible scalability) | Horizontal (add servers in a cluster; easy scalability) |
| **Query / Processing** | SQL | Map-Reduce (and NoSQL APIs) |
| **Availability** | Good availability | Very high availability |
| **Transactions** | Strict **ACID** | **BASE** properties |
| **Joins** | Native and optimized (`JOIN`) | Avoided (embedding or application-level queries) |

---

## 7. Active Recall Self-Quiz

> [!question]- Q1: Why does a bank transaction system typically prefer CP over AP during a network partition?
> **Answer:** In banking, two clients seeing different balances or overdrawing the same account due to stale replicas violates financial integrity. Disabling writes during a partition preserves **Consistency** at the temporary expense of **Availability**.

> [!question]- Q2: Explain "Soft-State" in the BASE model. Why can a system's state change even when no new client writes arrive?
> **Answer:** Because updates propagate **asynchronously** across replicas (eventual consistency), a node's stored value can change in the background as delayed replication messages arrive from other nodes.

> [!question]- Q3: In Example 2 (sharding `Users A–M` and `Users N–Z` across two servers without replication), why is consistency easy to guarantee while high availability is not?
> **Answer:** Each key lives on only one server, so there are no conflicting replicas to synchronize (consistency is trivial). However, if one server crashes, 50% of the users become completely inaccessible.

> [!question]- Q4: What is the fundamental difference between ACID Consistency and CAP Consistency?
> **Answer:** **ACID Consistency** means a transaction preserves all database integrity constraints (types, foreign keys, check rules). **CAP Consistency** (linearizability) means all distributed nodes return the exact same, most recent data to every client at the same time.
