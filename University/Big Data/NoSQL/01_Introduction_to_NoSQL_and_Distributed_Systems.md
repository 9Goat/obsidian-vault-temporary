---
title: "01 - Introduction to NoSQL and Distributed Systems"
type: exam-note
course: NoSQL
module: "Module 1 - NoSQL Foundations"
status: to-study
confidence: low
source: "course: NoSQL mongodb.md"
source_section: "Section 1 (Slides 3-9) & TD NoSQL mongo.md (Part A.1.1)"
tags:
  - exam-prep
  - nosql
  - distributed-systems
---

# 01 - Introduction to NoSQL and Distributed Systems

This chapter introduces the motivation behind **NOSQL** ("Not Only SQL") databases, contrasts vertical and horizontal scalability, and explains how distributed systems and multi-tier data centers support massive data volumes and high availability.

- [[#1. Definition & History of NOSQL]]
- [[#2. Objective & Core Characteristics]]
- [[#3. Why NOSQL & Scalability (Scale Up vs. Scale Out)]]
- [[#4. Distributed Systems & Data Centers]]
- [[#5. Distributed Data Processing Strategies]]
- [[#6. Active Recall Self-Quiz]]

---

## 1. Definition & History of NOSQL

> [!info] Definition: NOSQL (Not Only SQL)
> **NOSQL** stands for **Not Only SQL** — it does **not** mean "No SQL" (no SQL at all), which is why the lecture recommends writing **NOSQL** rather than NoSQL.
> - **Coined by:** Carlo Strozzi (1988) for a lightweight database model without an SQL interface.
> - **Modern revival:** 2011 — NOSQL Meetup in San Francisco (MongoDB, Cassandra, HBase, CouchDB, …).
> - **Nature:** Non-relational and widely distributed databases enabling fast, ad-hoc analysis and organization of very large volumes of disparate data types.
^def-nosql

**Other common names:**
- Cloud Databases
- Non-Relational Databases
- Big Data Databases

> [!warning] Exam Trap / Edge Case
> **Wrong intuition:** "NoSQL means SQL cannot be used or is completely forbidden."
> **Correct fact:** NOSQL means **Not Only SQL**. Many systems complement SQL or provide SQL-like query layers; the core distinction is being **non-relational** and **widely distributed**.

---

## 2. Objective & Core Characteristics

From TD3 (Part A.1.1), an exam-ready summary of why NOSQL exists and its four defining traits:

- **Objective:** Efficiently manage very large volumes of data (Big Data), often unstructured or semi-structured, while ensuring high availability and horizontal scaling that relational databases struggle to offer.
- **Main characteristics:**
  1. **No fixed schema (Schema-less):** Flexibility in the structure of documents and records.
  2. **Horizontal scalability (Scale-out):** Easy distribution of data across several servers (clusters) via sharding.
  3. **High availability and fault tolerance:** Native replication of data across several nodes.
  4. **BASE model:** Basically Available, Soft state, Eventual consistency (flexibility on immediate consistency in favor of performance). See [[02_CAP_Theorem_BASE_and_RDBMS_Comparison#5. BASE Properties]].

---

## 3. Why NOSQL & Scalability (Scale Up vs. Scale Out)

Modern web platforms (**Google, Facebook, Amazon, Twitter, …**) created three new demands that traditional RDBMSs struggle to meet simultaneously:
- **Large volumes of data**
- **Heterogeneous data** (unstructured / semi-structured)
- **High availability of data**

> [!info] Definition: Vertical vs. Horizontal Scaling
> - **Vertical Scaling (Scale up):** Add extra resources (CPU, RAM, disk) to a **single node**.
> - **Horizontal Scaling (Scale out):** Add **extra nodes** (machines) to form a distributed database cluster.
> Distributed systems are required to achieve a truly scalable application.
^def-scaling

> **[Diagram / Visual — Slide 5]:** Two side-by-side illustrations. On the left, a small server icon with an arrow labeled "SCALE UP" pointing down to a much larger single server. On the right, a small server icon with an arrow labeled "SCALE OUT" pointing down to a cluster of four smaller servers labeled "NODE" in a 2×2 grid, captioned "DISTRIBUTED DATABASE". Takeaway: scale up makes one machine bigger, while scale out adds more machines.

```mermaid
flowchart LR
    subgraph ScaleUp["Vertical Scaling (Scale Up)"]
        S1["Small Server"] -->|"Add CPU / RAM"| S2["Larger Single Server"]
    end
    subgraph ScaleOut["Horizontal Scaling (Scale Out)"]
        N0["Small Server"] -->|"Add Nodes"| C["Cluster: Node 1 | Node 2 | Node 3 | Node 4"]
    end
```

---

## 4. Distributed Systems & Data Centers

### 4.1 Distributed Systems

- **Distributed system:** A software system that coordinates several computers:
  - Communicates by **exchanging messages over a local network**.
  - Uses hardware that is **not very specialized** (commodity hardware) and is **easily replaceable in case of failure**.
  - **Application:** Distribution of data on servers organized in **"data centers"** to:
    1. Manage very large volumes of data.
    2. Ensure **continuity of service** in case of service unavailability on one server.

### 4.2 Data Center Architecture

A data center organizes servers into **racks** (cabinets / bays) with tiered network communication speeds:

- **Rack level:** $1\text{ GB/s} - 10\text{ GB/s}$ *(source writes "GO/S", i.e., gigabytes per second)*
- **Between racks:** $100\text{ MB/s}$ *(source: "MO/S")*
- **Inter data centers:** Internet

> **[Diagram / Visual — Slide 7]:** A network diagram. At the top, "Data Center Clients" (desktop computers, laptops, tablets, phones) connect to a cloud labeled "Internet". Below it, a dashed box labeled "Data Center" contains three tiers: the **Core Network** (two L3 switches), the **Aggregation Network** (four L3 switches, richly interconnected), and the **Access Network** (four L2/L3 rack switches). Each rack switch connects to a rack of servers (three servers per rack, four racks shown). Red lines are "10 GE Link" (core and aggregation tier), green lines are "1 GE Link" (towards servers). Legend: 10 GE Link (red line), 1 GE Link (green line), L3 Switch, L2/L3 Rack Switch, Server.

```mermaid
flowchart TB
    Clients["Data Center Clients (Desktop, Laptop, Tablet, Phone)"] --> Internet(("Internet"))
    Internet --> Core["Core Network (L3 Switches - 10 GE Link)"]
    Core --> Agg["Aggregation Network (L3 Switches - 10 GE Link)"]
    Agg --> Access["Access Network (L2/L3 Rack Switches - 1 GE Link)"]
    Access --> Racks["Server Racks (Commodity Servers)"]
```

### 4.3 Real-World Data Center Examples

*(Sources cited in Slide 8: "A Systems Overview of Commercial Data Centers: Initial Energy and Cost Analysis" (2019), S. Khaliq Uzaman et al.; baxtel.com)*

| Organization | 2015 Scale | 2020 Scale | Notable Detail |
| :--- | :--- | :--- | :--- |
| **Google** | ~2.5 million servers, 14 data centers | 24 data centers | — |
| **Facebook** | ~180 thousand servers | 17 data centers | — |
| **Microsoft** | ~1 million servers | 27 data centers | **Natick Project:** submerged underwater data center (12 racks, 864 servers, 27.6 PB *(source: "PO")*) |

---

## 5. Distributed Data Processing Strategies

There are **2 possible strategies** for scaling in distributed systems:

1. **By distributing the processing ("scaling" of processing):**
   - Processing is distributed over a large number of machines to absorb very heavy loads.
   - Data is sent to the appropriate places, and remote executions are chained together (typical **Workflow** scenario implementable with web services).
2. **By distributing the data ("scaling" of data):**
   - Data is distributed over a large number of servers to store very large volumes of data.
   - **Programs are "pushed" to these servers**: it is more efficient to transfer a small program over the network than a large volume of data (e.g., the **MapReduce** algorithm).

> [!warning] Exam Trap / Edge Case
> **Wrong intuition:** "When data is huge, move the data to a central compute server."
> **Correct fact:** In data-distributed architectures (like MapReduce), **move the computation (program) to the data**, because transferring a small program over the network is far cheaper than transferring terabytes/petabytes of data.

---

## 6. Active Recall Self-Quiz

> [!question]- Q1: Why is horizontal scaling (scale-out) preferred over vertical scaling (scale-up) for Big Data applications?
> **Answer:** Vertical scaling hits hardware limits and high costs by adding resources to a single machine, and leaves a single point of failure. Horizontal scaling adds commodity, easily replaceable nodes to a cluster, enabling virtually unlimited storage/throughput and fault tolerance.

> [!question]- Q2: Compare the network bandwidth within a rack, between racks, and between data centers, and explain why this matters for distributed databases.
> **Answer:** Within a rack: 1–10 GB/s; between racks: 100 MB/s; between data centers: Internet. Because bandwidth drops sharply across racks and data centers, minimizing cross-rack/cross-DC data movement (e.g., by pushing programs to data) is critical for performance.

> [!question]- Q3: What distinguishes "scaling of processing" from "scaling of data"?
> **Answer:** Scaling of processing sends data to specialized nodes and chains remote executions (e.g., web-service workflows). Scaling of data partitions/distributes the data across many servers and pushes small programs to the servers where the data already resides (e.g., MapReduce).

> [!question]- Q4: What does "schema-less" mean in practice for a NOSQL database?
> **Answer:** Records/documents do not need a rigid, predefined table structure at creation time; fields can vary from one record to another, making it easy to store heterogeneous or evolving data without altering a global schema.
