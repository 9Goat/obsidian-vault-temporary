---
title: Hive Architecture and Data Model
type: exam-note
course: Pig and Hive
module: 2 - Hive
status: to-study
confidence: low
source: "course: pig and hive.md"
source_section: "Sections 3.1-3.5; TP Hive section 1.3"
aliases:
  - Hive Architecture
  - Hive Metastore
tags:
  - exam-prep
  - pig-and-hive
  - hive
  - hadoop
---

# Hive Architecture and Data Model

What Apache Hive actually is — a metadata layer and a query compiler on top of HDFS, **not** a database — and how a query travels from the UI to MapReduce and back. Architecture only: the DDL you write is in [[05_Hive_DDL_Data_Types_and_Loading|07: Hive DDL, Data Types and Loading]], the query language in [[06_HiveQL_DML_Queries_and_ACID_Transactions|08: HiveQL DML, Queries and ACID Transactions]].

## Contents

- [[#1. Why Hive Exists]]
- [[#2. What Hive Is (and Is Not)]]
- [[#3. Hive Characteristics]]
- [[#4. How Hive Works - Table First, Then Load, Then Query]]
- [[#5. Hive Architecture]]
- [[#6. Hive Data Model - Databases, Tables, Partitions, Buckets]]
- [[#7. Required Services for Hive]]
- [[#8. Active Recall Self-Quiz]]

## 1. Why Hive Exists

- **Hadoop**
  - Ideal for **storing and processing massive amounts of data**.
  - **Data extraction is complex and costly**.
- **Solution: Apache Hive.**

> [!info] Definition: Apache Hive
> Apache Hive is a **Data Warehouse software originally created by Facebook**. It performs **"SQL-like" queries** to efficiently extract data from Apache Hadoop.
^def-hive

---

## 2. What Hive Is (and Is Not)

> [!warning] Exam Trap: Hive is neither a database nor a classic data warehouse
> Hive is **neither a database nor a classic data warehouse**:
> - It is a system that **maintains metadata describing the data stored in HDFS**.
> - It uses a **relational database called the metastore** (**Derby by default**) to ensure **persistence of the metadata**.
> - It **translates queries into MapReduce jobs** (or also **Tez**, **Spark**).
^def-hive-metastore

The crucial mental model: **the data stays in HDFS**; Hive only stores the *description* (schema, location, partitions) in the metastore and compiles SQL into a job.

```mermaid
flowchart LR
    Q["HiveQL query"] --> C["Hive compiler"]
    M[("Metastore<br/>(Derby by default)<br/>schema + metadata")] --> C
    C --> J["MapReduce / Tez / Spark jobs"]
    J --> H[("HDFS data")]
```

> [!tip] Memorize the three "neither/nor" facts
> 1. **Not a database** — it does not own the data, HDFS does.
> 2. **Not a classic warehouse** — no data loading into a proprietary store; it points at HDFS files.
> 3. **Metastore = Derby by default**, and it is what makes Hive *look* like a database to SQL users.

---

## 3. Hive Characteristics

- Hive is a **data warehouse engine**:
  - First, the user must **create the tables**, then **load the data** in order to submit queries on top of the tables.
- Hive performs **query optimization** — an efficient way of executing queries in terms of performance, such as **file formatting**, **partitioning**, **bucketing**.
- **HiveQL** is an advantage for the user because of the **complexity of MapReduce**.
- Hive is **close to the world of relational databases**.
- Hive queries can be executed using:
  - the **hive command-line interface**,
  - **hive query language scripts** (`.hql`),
  - a **Java API**.
- Hive supports different **file formats**: **TEXTFILE, SEQUENCE FILE, ORC and RCFILE** (Record Columnar File).

> [!warning] Exam Trap: schema-on-write, not schema-on-read
> Unlike Pig, Hive is **table-first**: you must **`CREATE TABLE` before you can `LOAD`**. The table's `ROW FORMAT` tells Hive how to parse the underlying HDFS file. Pig declares the schema inside the `LOAD`; Hive declares it in the table definition.

---

## 4. How Hive Works - Table First, Then Load, Then Query

> **Diagram Explanation (Slide 29):** Hive follows a strict 3-step **schema-on-write** workflow: (1) define the Hive table `Personne` (`nom`, `age`, `addr`), (2) `LOAD` raw records from Hadoop into that table, and (3) run **HiveQL** queries against the structured table.

```mermaid
flowchart LR
    A["1. Define table Hive Personne<br/>(nom, age, addr)"] --> B["2. Load data from Hadoop"]
    B --> C["3. Run HiveQL requests"]
```

---

## 5. Hive Architecture

Hive has **interfaces for programming languages**:

- **ThriftServer**: Remote Procedure Call.
- **JDBC**.

> **Diagram Explanation (Slide 30):** Hive separates query compilation from Hadoop execution across two zones:
> - **Hive Zone:** The **UI** submits the query to the **Driver**, which asks the **Compiler** for an execution plan. The Compiler queries the **Metastore** for table metadata, then the Driver sends the plan to the **Execution Engine** (which also handles DDL `metadataOps` with the Metastore).
> - **Hadoop Zone (MapReduce + HDFS):** The Execution Engine submits MapReduce jobs to the **JobTracker** (which dispatches Map/Reduce **TaskTrackers** using **SerDe** to deserialize/serialize HDFS data via the **NameNode** and **DataNodes**) and performs direct DFS operations, returning results back through the Driver to the UI.

The flow as a sequence diagram:

```mermaid
sequenceDiagram
    participant UI
    participant Driver
    participant Compiler
    participant Metastore
    participant Exec as Execution Engine
    participant JT as JobTracker
    participant HDFS as NameNode / DataNodes
    UI->>Driver: 1) execute query
    Driver->>Compiler: 2) getPlan
    Compiler->>Metastore: 3) getMetadata
    Metastore-->>Compiler: 4) sendMetadata
    Compiler-->>Driver: 5) sendPlan
    Driver->>Exec: 6) executePlan
    Exec->>JT: 6.1) executeJob
    JT-->>Exec: 6.2) JobDone
    Exec->>HDFS: 6.3) DFS operations
    JT->>JT: dispatch MapReduce tasks
    Exec-->>Driver: 8) sendResults
    Driver-->>UI: 7) fetchResults
    HDFS-->>Exec: 9) fetchResults
```

> [!warning] Exam Trap: who talks to the Metastore
> The **Compiler** reads the Metastore (`getMetadata` / `sendMetadata`) to *build* the plan; the **Execution Engine** touches it again only for **DDL metadata operations** (`6.1 metadataOps for DDls`). The **Driver** never reads the Metastore directly.

> [!tip] Naming collisions to watch
> In Hadoop 2/YARN the "JOB Tracker" is the **ResourceManager** and "Task Trackers" are **NodeManagers**, but the slide uses the Hadoop 1 names. Answer with the slide's names and note the modern equivalents if asked.

---

## 6. Hive Data Model - Databases, Tables, Partitions, Buckets

Data in Hive is organized into:

> [!info] Definition: Hive data model
> - **Databases**: top-level namespace for tables, views, …
> - **Tables**: **homogeneous** data with a **schema**.
> - **Partitions**: organization of table storage according to a **partitioning key**.
> - **Buckets or clusters**: **2nd level of partitioning** according to a **hash different from the partitioning key**.
^def-hive-datamodel

```mermaid
flowchart TD
    D["Database"] --> T["Table (homogeneous + schema)"]
    T --> P["Partition (by partitioning key)"]
    P --> B["Bucket / Cluster<br/>(hash of a different column)"]
```

> [!warning] Exam Trap: partition vs. bucket
> **Partitioning** splits data into **directories** by a **column value** (e.g. `country=US/`). **Bucketing** splits each partition into a **fixed number of files** by a **hash of a column** — a *different* column from the partition key. They are **two levels**, not synonyms.

---

## 7. Required Services for Hive

> [!warning] Required services for Hive
> The Hive shell needs the following services:
> 1. **MySQL**
> 2. **hive-metastore**
> 3. **hive-server2**
>
> Use the command `service nom_service start` (i.e., `service <service_name> start`) to start them if needed.

## 8. Active Recall Self-Quiz

> [!question]- Q1: "Hive is a database." True or false, and what is the precise formulation?
> **Answer:** **False.** Hive is a **data warehouse software** that **maintains metadata describing data stored in HDFS** and translates SQL-like queries into MapReduce/Tez/Spark jobs. The data itself lives in **HDFS**; Hive keeps the *description* in a **metastore** (Derby by default).

> [!question]- Q2: Walk the numbered architecture flow from a user's query to results.
> **Answer:** UI → Driver (`execute query`) → Compiler (`getPlan`) → Metastore (`getMetadata`/`sendMetadata`) → Compiler → Driver (`sendPlan`) → Execution Engine (`executePlan`) → JobTracker (`executeJob`) → MapReduce tasks on TaskTrackers → HDFS via NameNode/DataNodes → results back: Execution Engine → Driver (`sendResults`) → UI (`fetchResults`).

> [!question]- Q3: What is the difference between partitioning and bucketing?
> **Answer:** **Partitioning** organizes table storage by a **partitioning key** (directory per value). **Bucketing/clustering** is a **second level** of partitioning by a **hash of a different column** (fixed number of files). Two levels, different columns, different mechanisms.

> [!question]- Q4: Who reads the Metastore, and at which two moments?
> **Answer:** The **Compiler** reads it to build the plan (`getMetadata`/`sendMetadata`). The **Execution Engine** touches it again only for **DDL metadata operations** (`metadataOps for DDls`). The **Driver** never reads it directly.

> [!question]- Q5: Why is Hive "table first" while Pig is not?
> **Answer:** Hive stores a **schema in the metastore** that must exist before data can be attached — you `CREATE TABLE` then `LOAD`. Pig declares the schema inline in the `LOAD` and has no persistent catalog.

> [!question]- Q6: Which three services must be running before the Hive shell works in the lab?
> **Answer:** **MySQL**, **hive-metastore**, **hive-server2** — started with `service <name> start`.

> [!question]- Q7: Which file formats does Hive support, and which does it translate queries into?
> **Answer:** Formats: **TEXTFILE, SEQUENCE FILE, ORC, RCFILE**. Queries are translated into **MapReduce** jobs (or **Tez** / **Spark**).
