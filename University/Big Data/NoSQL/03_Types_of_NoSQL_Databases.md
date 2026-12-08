---
title: "03 - Types of NoSQL Databases"
type: exam-note
course: NoSQL
module: "Module 1 - NoSQL Foundations"
status: to-study
confidence: low
source: "course: NoSQL mongodb.md"
source_section: "Section 3 (Slides 19-36) & TD NoSQL mongo.md (Part A.1.2)"
tags:
  - exam-prep
  - nosql
  - key-value
  - document-db
  - column-store
  - graph-db
---

# 03 - Types of NoSQL Databases

This chapter covers the four major families of NOSQL databases (**Key-Value**, **Document-Oriented**, **Column-Oriented**, and **Graph-Oriented**), their positioning on the CAP triangle, and how the same relational schema (`Chien` / `Aboiement` / `Commentaire`) maps into each paradigm.

- [[#1. Overview of the Four NOSQL Families]]
- [[#2. DBMSs Positioned on the CAP Triangle]]
- [[#3. Key-Value Stores]]
- [[#4. Document-Oriented Databases]]
- [[#5. Column-Oriented Databases (Column Stores)]]
- [[#6. Graph-Oriented Databases]]
- [[#7. Active Recall Self-Quiz]]

---

## 1. Overview of the Four NOSQL Families

| Family | Principle | Examples | Recommended Applications |
| :--- | :--- | :--- | :--- |
| **Key-Value Store** | Objects of unknown structure identified by a unique key (very fast `(key, value)` pairs). | Redis, Riak, Voldemort, DynamoDB, ATS, BerkeleyDB | Session management, shopping carts, caching, user profiles/preferences, sensor data, logs. |
| **Document-Oriented** | Collections of semi-structured documents (JSON, BSON, XML) with queryable fields/values. | **MongoDB**, CouchDB, Couchbase, RavenDB | Product catalogs, CMS, user profiles, web/real-time analytics, event logging, operating systems. |
| **Column-Oriented** | Data grouped by column families rather than rows; dynamic columns per row; one-to-many lists; queried by key. | HBase, Cassandra, Hypertable, Google BigTable | Big Data analytics, IoT, time series, event logging, counters, messages/posts/comments (Netflix, eBay, Adobe, TV viewer voting). |
| **Graph-Oriented** | Nodes, relationships (edges), and attached properties for interconnected elements. | Neo4j, OrientDB, InfiniteGraph, FlockDB | Social networks, recommendation engines, fraud detection, BI, geospatial/routing, genealogy, bioinformatics. |
^def-nosql-families

---

## 2. DBMSs Positioned on the CAP Triangle

> **[Diagram / Visual — Slide 21]:** A CAP triangle titled "SGBD et triangle CAP" with **Availability** (top), **Consistency** (bottom left), and **Partition tolerance** (bottom right):
> - **Left edge (A–C — Relational, gold):** Oracle, SQL Server, MySQL, PostgreSQL, IBM DB2.
> - **Near top right (A side):** Graph (purple): Neo4j, OrientDB, FlockDB; Key-Value (blue): Memcached, SimpleDB, Redis.
> - **Right edge (A–P):** Column (green): Apache Spark, Elasticsearch *(note: listed as column/green on the slide)*; Document/KV (red): Amazon DynamoDB, Couchbase, Apache Cassandra.
> - **Bottom edge (C–P):** Column (green): Apache HBase, Google Cloud Bigtable; Document (red): **MongoDB**; Key-Value (blue): Azure Cosmos DB.

> [!warning] Exam Trap / Edge Case
> On the CAP triangle (Slide 21 & TD3 Remark), **MongoDB** is positioned on the **C–P (Consistency + Partition Tolerance)** edge, whereas **Cassandra** and **DynamoDB** are on the **A–P (Availability + Partition Tolerance)** edge.

---

## 3. Key-Value Stores

### 3.1 Concept & Operations

> [!info] Definition: Key-Value Store
> One of the simplest NOSQL types—a sort of **distributed Hashmap** designed to save data without a schema.
> - Every item is a `(key, value)` pair where the value can be a string, serialized object, or blob.
> - **Data is opaque to the system:** it cannot be queried or accessed without going through the key.
> - Communications boil down to an HTTP REST interface (`PUT`, `GET`, `DELETE`).
> - **CRUD operations:** `Create(key, value)`, `Read(key)`, `Update(key, value)`, `Delete(key)`.
^def-kv

- **Goal:** Fast access to information, website session storage, very high read/write performance, and considerable horizontal scalability.

### 3.2 Relational-to-Key-Value Example (Slide 23)

Consider three linked UML classes:
- **Chien** (`id: integer`, `nom: varchar`, `humeur: varchar`, `date_naissance: date`, `couleur: enum`)
- **Aboiement** (`id: integer`, `id_chien: integer`, `aboiement: text`)
- **Commentaire** (`id: integer`, `id_aboie: integer`, `id_chien: integer`, `commentaire: text`)

Sample `Chien` table:

| Id | Nom | Humeur | Date_naissance | Couleur |
| :--- | :--- | :--- | :--- | :--- |
| 12 | Stella | Heureuse | 2007-04-01 | NULL |
| 13 | Wimma | Faim | NULL | Noire |
| 9 | Ninja | NULL | NULL | NULL |

*(Heureuse = Happy, Faim = Hungry, Noire = Black.)*

**Converted Key-Value pair:**

```text
Key:   Chien_12
Value: Nom_$#_Stella~~Humeur_$#_Heureuse~~Date_naissance_$#_2007-04-01…
```

### 3.3 Strengths, Weaknesses & Uses

- **Main uses:** Data repository with very simple query needs, user profiles/preferences, shopping cart data, sensor data, data logs.
- **Strengths:** Simple data model; good horizontal scaling for reads and writes (scalability + availability); no maintenance when adding/removing columns.
- **Weaknesses:** Data model **too simple** (poor for complex data); querying **only on key** pushes query complexity onto the application layer.

---

## 4. Document-Oriented Databases

### 4.1 Concept

> [!info] Definition: Document-Oriented Database
> Extends the key-value paradigm by replacing opaque values with structured **documents** (JSON or XML) identified by a unique key.
> - Each document is an object containing one or more fields with typed values (string, date, binary, array, nested document).
> - **Key advantage:** Retrieve a set of hierarchically structured information via a single key—avoiding multiple relational joins.
> - **Examples:** MongoDB (SourceForge), CouchDB (Apache), RavenDB (.NET/Windows, LINQ querying).
^def-docdb

### 4.2 Relational-to-Document Example (Slide 26)

Using the same `Chien` / `Aboiement` / `Commentaire` model, key `Chien_12` points to:

**Document (V1 — flat):**

```json
{
  "type": "Chien",
  "nom": "Stella",
  "humeur": "Heureuse",
  "date_naissance": "2007-04-01"
}
```

**Document (V2 — nested barks and comments):**

```json
{
  "type": "Chien",
  "nom": "Stella",
  "humeur": "Heureuse",
  "date_naissance": "2007-04-01",
  "aboiement": [
    {
      "texte": "j'ai mangé de la pâtée",
      "commentaires": [
        {
          "id_chien": "chien_4",
          "texte": "on s'en fout!"
        }
      ]
    }
  ]
}
```

### 4.3 Strengths, Weaknesses & Uses

- **Strengths:** Simple yet powerful data model (nested structures); good scaling; add/remove "columns" without updating the DB; supports complex queries.
- **Weaknesses:** Unsuitable for highly interconnected data; query model limited to keys and indexes; can be slow for large analytical queries (with MapReduce).
- **Main uses:** Event logging, Content Management Systems (CMS), web/real-time analytics, product catalogs, operating systems.

---

## 5. Column-Oriented Databases (Column Stores)

### 5.1 Concept & Sparse Storage

> [!info] Definition: Column-Oriented Database
> An evolution of the key-value DB that resembles RDBMSs, **but with a dynamic number of columns** that differs from one record to another (**no columns carrying NULL values are stored**).
> - Very high performance and highly scalable architecture.
> - **Examples:** HBase (Hadoop), Cassandra (Facebook, Twitter), BigTable (Google).
^def-colstore

**Relational grid (with empty NULL cells) vs. Column-oriented storage (Slide 29):**

| Row | A | B | C | D | E |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Foo | Bar | Hello | | |
| 2 | | Tom | | | |
| 3 | | | Java | Scala | Cobol |

Stored as `(column -> value)` pairs per row (no empty cells):
- **Row 1:** `A -> Foo, B -> Bar, C -> Hello`
- **Row 2:** `B -> Tom`
- **Row 3:** `C -> Java, D -> Scala, E -> Cobol`

### 5.2 Core Concepts & Cassandra Example (Slides 30–31)

- **Column:** Basic entity representing a data field, defined by a `key / value` pair.
- **Super Column:** A column containing other columns; located in column families and often used like rows in a relational table.
- **Column Family:** Groups several columns or super columns by row, where each row has a unique identifier (comparable to a relational table).

**Cassandra Example (`ColumnFamily` -> `SuperColumns` -> `Column`):**
- `ColumnFamily` key: `AddressBook`
  - `SuperColumn` key `person1` $\to$ `firstName = "John"`, `lastName = "Calagan"`
  - `SuperColumn` key `person2` $\to$ `firstName = "George"`, `lastName = "Truffe"`

### 5.3 Strengths, Weaknesses & Uses

- **Strengths:** Supports semi-structured data; naturally indexed (columns); good horizontal scaling (MapReduce often used).
- **Weaknesses:** **Avoid for interconnected data** (where relationships are as important as data, e.g., distance/trajectory calculations) and **complex data reads**; requires maintenance when adding/removing columns and groupings; **queries must be pre-written (no ad-hoc queries)**.
- **Uses:** Netflix (customer logging/analysis), eBay (search optimization), Adobe (structured data & BI), TV companies (audience analytics & viewer voting—high fast writes + basic real-time analysis with Cassandra), event logging, counters.

---

## 6. Graph-Oriented Databases

### 6.1 Concept & Example (Slides 34–35)

> [!info] Definition: Graph-Oriented Database
> Based on **graph theory**, relying on **nodes**, **relationships (directed edges)**, and **properties** attached to them. Designed for interconnected elements with an undetermined number of relationships.
> - **Examples:** Neo4j, InfiniteGraph, OrientDB.
^def-graphdb

**Relational-to-Graph Example (`Chien` / `Aboiement` / `Commentaire`):**

```mermaid
flowchart LR
    C12["Chien_12\n(type: Chien, nom: Stella,\nhumeur: Heureuse, date: 2007-04-01)"]
    A59["Aboiement_59\n(texte: J'ai mangé de la pâtée!)"]
    CM83["Commentaire_83\n(texte: On s'en fout!)"]
    C4["Chien_4"]

    C12 -->|"aboiements"| A59
    CM83 -->|"Commentaire_à"| A59
    C4 -->|"commente"| CM83
```

### 6.2 Strengths, Weaknesses & Uses

- **Strengths:** Powerful data model; **much faster than RDBMSs for linked data**; well-established query languages: **Tinkerpop, SPARQL, Cypher**.
- **Weaknesses:** **Fragmentation (sharding)** is difficult (though they can scale fairly well).
- **Uses:** Recommendation engines, Business Intelligence (BI), social computing, geospatial data / routing / shipping / geolocation, genealogy, product catalogs, life sciences & scientific computing (bioinformatics).

---

## 7. Active Recall Self-Quiz

> [!question]- Q1: Why is a Key-Value store unsuitable when you need to filter users by age or city without knowing their keys?
> **Answer:** Because values in a Key-Value store are **opaque** to the database engine. You can only retrieve or update data by its exact key; any secondary filtering must be built in the application layer.

> [!question]- Q2: How do Column-Oriented databases save space on sparse datasets compared to relational tables?
> **Answer:** Each row stores only the `(column, value)` pairs that actually exist for that row—**no NULL values or empty cells are stored**, and the set of columns can vary dynamically from row to row.

> [!question]- Q3: Which NOSQL family should you avoid for ad-hoc queries, and why?
> **Answer:** **Column-Oriented databases** (like Cassandra), because schemas and column families are designed around specific pre-written access patterns and do not support arbitrary ad-hoc queries.

> [!question]- Q4: Why do Graph databases struggle with sharding compared to Key-Value or Document stores?
> **Answer:** Graph traversals follow arbitrary, deeply interconnected edges across nodes. Splitting a graph across multiple servers (sharding) creates frequent cross-server network hops during traversal, degrading performance.
