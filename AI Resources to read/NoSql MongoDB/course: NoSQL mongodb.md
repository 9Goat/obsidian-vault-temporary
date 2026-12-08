# NOSQL Databases and MongoDB Lecture

**Source file:** `NOSQL-MongDB-1.pdf` (58 slides)

---

## 0. Cover and Lecture Outline

*(Slide 1)*

**上海复旦大学** (Fudan University, Shanghai)
**NOSQL Databases** (original title: *Bases de données NOSQL*)
Hmida HMIDA — 07/12/2022

*(Slide 2)*

**Table of contents of the lecture**

1. Introduction to NOSQL Databases
2. CAP Theorem
3. Types of NOSQL Databases
4. MongoDB

> **[Diagram / Visual — (Slide 2)]:** Four numbered blocks (1 to 4) laid out as an agenda, in this reading order: "Introduction to NOSQL DB" (1), "CAP Theorem" (2), "Types of NOSQL DB" (3), "MongoDB" (4). They match the section-divider slides 3, 10, 19 and 37.

---

## 1. Introduction to NOSQL Databases

*(Slide 3 — section divider "1 — Introduction to NOSQL DB")*

### 1.1 Definition of NOSQL Databases

*(Slide 4)*

- **NOSQL databases (Not Only SQL):**
  - It does not mean (as the name suggests) "No SQL" (no SQL at all).
  - Therefore prefer writing **NOSQL** rather than NoSQL.
  - Coined by Carlo Strozzi (1988): a lightweight database model without an SQL interface.
  - Non-relational and widely distributed databases.
  - They allow fast, ad-hoc analysis and organization of data of very large volumes and of disparate data types.
- Also called:
  - Cloud Databases
  - Non-Relational Databases
  - Big Data Databases
- 2011 – NOSQL Meetup in San Francisco: MongoDB, Cassandra, HBase, CouchDB, …

### 1.2 Why NOSQL and Scalability

*(Slide 5)*

- New applications and platforms
  - Google, Facebook, Amazon, Twitter, …
  - New needs:
    - Large volumes of data
    - Heterogeneous data
    - High availability of data
- Scalability: extensibility
  - **Vertical Scaling – Scale up:**
    - Add extra resources to a single node
  - **Horizontal Scaling – Scale out:**
    - Add extra nodes
- Distributed systems are needed to have a scalable application

> **[Diagram / Visual — (Slide 5)]:** Two side-by-side illustrations. On the left, a small server icon with an arrow labeled "SCALE UP" pointing down to a much larger single server. On the right, a small server icon with an arrow labeled "SCALE OUT" pointing down to a cluster of four smaller servers labeled "NODE" in a 2×2 grid, captioned "DISTRIBUTED DATABASE". Takeaway: scale up makes one machine bigger, while scale out adds more machines.

### 1.3 Distributed Systems

*(Slide 6)*

- **Distributed system:** a software system that coordinates several computers
  - By exchanging messages over a local network
  - Uses hardware that is not very specialized and is easily replaceable in case of failure
  - Application: distribution of data on servers organized in "data centers":
    - management of very large volumes of data,
    - ensuring continuity of service in case of service unavailability on one server.

### 1.4 The Data Center in a Distributed System

*(Slide 7)*

- A data center
  - Racks of servers (cabinet / bay)
  - Communication
    - Rack level: 1 GB/s – 10 GB/s *(source writes "GO/S", i.e. gigabytes per second)*
    - Between racks: 100 MB/s *(source: "MO/S")*
    - Inter data centers: internet

> **[Diagram / Visual — (Slide 7)]:** A network diagram. At the top, "Data Center Clients" (desktop computers, laptops, tablets, phones) connect to a cloud labeled "Internet". Below it, a dashed box labeled "Data Center" contains three tiers: the **Core Network** (two L3 switches), the **Aggregation Network** (four L3 switches, richly interconnected), and the **Access Network** (four L2/L3 rack switches). Each rack switch connects to a rack of servers (three servers per rack, four racks shown). Red lines are "10 GE Link" (core and aggregation tier), green lines are "1 GE Link" (towards servers). Legend: 10 GE Link (red line), 1 GE Link (green line), L3 Switch, L2/L3 Rack Switch, Server.

### 1.5 Data Center Examples

*(Slide 8)*

- Examples:
  - Sources
    - A Systems Overview of Commercial Data Centers: Initial Energy and Cost Analysis (2019), S. Khaliq Uzaman et al.
    - baxtel.com
  - Google:
    - ~2.5 million servers and 14 data centers (2015)
    - 24 data centers in 2020
  - Facebook:
    - ~180 thousand servers (2015)
    - 17 data centers in 2020
  - Microsoft:
    - ~1 million servers (2015)
    - 27 data centers in 2020
    - Natick Project: data center submerged in the sea
      - 12 racks – 864 servers – 27.6 PB *(source: "PO", petabytes)*.

> **[Diagram / Visual — (Slide 8)]:** Three photographs on the right: "HP Proliant rack server" (a 2U rack-mounted server), "Data center Google" (a long aisle between tall racks of servers with colored cabling), and "Natick Project" (a large white cylindrical capsule with the Microsoft logo being handled on a dock/work site).

### 1.6 Distributed Data Processing Strategies

*(Slide 9)*

- 2 possible strategies:
  - **By distributing the processing ("scaling" of processing):**
    - the processing is distributed over a large number of machines in order to absorb very heavy loads
    - the data is sent to the appropriate places, and remote executions are chained together (typical Workflow scenario implementable with web services)
  - **By distributing the data ("scaling" of data):**
    - the data is distributed over a large number of servers in order to store very large volumes of data,
    - the programs are "pushed" to these servers (it is more efficient to transfer a small program over the network than a large volume of data – e.g. the Map Reduce algorithm).

---

## 2. The CAP Theorem

*(Slide 10 — section divider "2 — CAP Theorem")*

### 2.1 Limits of RDBMSs Joins and ACID

*(Slide 11)*

- **Join operations:** complex queries involving several tables
- **Referential integrity constraint:** links between tables
  - Significant cost in a distributed context
  - Linked data is difficult to distribute
- RDBMSs are transactional: **ACID** constraints (Atomicity, Consistency, Isolation, Durability)
  - **Atomicity:** a transaction is executed entirely or not at all.
  - **Consistency:** every transaction respects the integrity constraints after its execution.
  - **Isolation:** the modifications of a transaction are only visible/modifiable once it has been validated.
  - **Durability:** once a transaction is validated (commit), its changes are permanent.

### 2.2 Limits of RDBMSs in Distributed Systems and the CAP Statement

*(Slide 12)*

- Maintaining ACID properties in a distributed system
  - Difficult at the scale of the entire system
  - At the expense of performance
- Relaxation of ACID properties, or no transactions at all, in NOSQL
- **CAP Theorem (Brewer 2000)**
  - 3 desired properties of distributed systems:
    - **Consistency:** all nodes of the system see exactly the same data at the same time.
    - **Availability:** the loss of nodes does not prevent the survivors from continuing to operate correctly; the data remains accessible.
    - **Partition tolerance:** when the system is partitioned, no failure less serious than a total network outage must prevent it from responding correctly.
  - In a distributed system, it is impossible to satisfy these 3 properties at the same time ⇒ choose 2.

### 2.3 CAP Theorem Diagram

*(Slide 13)*

> **[Diagram / Visual — (Slide 13)]:** A large triangle with vertices **A** (top), **C** (bottom left) and **P** (bottom right).
>
> - Vertex A: "Availability: each client can always read and write."
> - Vertex C: "Consistency: each client has the same view of each piece of data at all times."
> - Vertex P: "Partition-Tolerance: the system works despite the physical partitioning of data."
> - Edge labels as written on the slide: the left edge (A–C) is labeled "Systèmes AC" (AC systems) with the text "SGBDR" (RDBMS) beside it; the right edge (A–P) is labeled "Systèmes CP" (as written on the slide; by the vertices it would logically be AP) with "NoSQL" beside it; the bottom edge (C–P) is labeled "Systèmes AP" (as written; logically CP) with "NoSQL" beneath it.
> - Right-hand column, three small schematics with a write arrow ("écriture") and two readers L1 and L2, showing versions v1 (struck through) → v2:
>   - **CA – Consistency + Availability:** a single database node receiving the write and both reads (L1, L2); no distribution.
>   - **CP – Consistency + Distribution:** two replicated nodes joined by a **synchronous** replication arrow; the write and L1 go to the first node, and L2 (to the second node) has to wait ("attente") until the replica is updated to v2.
>   - **AP – Availability + Distribution:** two nodes joined by an **asynchronous** (dashed) replication arrow; the write and L1 go to the first node (v2) while L2 reads the second node, which still holds v1 (stale but available).

### 2.4 Consistency Examples

*(Slide 14)*

- **Example 1:**
  - 1 single node: no distribution
  - A single DB instance is automatically fully consistent
- **Example 2:**
  - 2 DB servers are involved,
    - Keys [A-M] on server 1
    - Keys [A-M] on server 2 *(as written in the source text; the diagram shows Users N-Z on the second server)*
  - Consistency is easily guaranteed
- **Example 3:**
  - 2 DBs with replicas.
  - Writes are reproduced from one replica to the other.
  - Communication between the nodes to get perfect consistency
  - Performance degrades with more nodes.

> **[Diagram / Visual — (Slide 14)]:** Three schematic boxes. "Example 1": one DB box labeled "Users A-Z". "Example 2": two DB boxes side by side, "Users A-M" and "Users N-Z". "Example 3": two DB boxes both labeled "Users A-Z", joined by a double-headed arrow (replication/synchronization).

### 2.5 Availability Examples

*(Slide 15)*

- **Example 1:**
  - Loss of 100% of the data in case of failure
- **Example 2:**
  - Loss of 50% if one node fails
- Examples 1 and 2 are not highly available
- **Example 3:**
  - 100% availability
  - Load Balance: distribution of concurrent reads

> **[Diagram / Visual — (Slide 15)]:** The same three schematics as Slide 14: Example 1 (one DB "Users A-Z"), Example 2 (two DBs "Users A-M" and "Users N-Z"), Example 3 (two replicated DBs both "Users A-Z" with a double-headed arrow).

### 2.6 Partition Tolerance Explained

*(Slide 16)*

- Example 3 ensures "consistency" and "availability" through replication.
- Suppose 2 DB servers in 2 different Data Centers, and that the network connection between the 2 Data Centers is lost
  - The 2 DBs are unable to synchronize their states.
  - If read/write operations can be handled on these 2 DBs, it can be proven that the 2 servers will no longer be consistent.
  - Disabling write operations during the failure ensures consistency but the "availability" of the cluster will be lost.
  - Example: bank transactions

### 2.7 BASE Properties

*(Slide 17)*

- **BASE:** Basically Available, Soft-state, Eventual consistency
  - **Basically Available**
    - The system guarantees availability, as defined in the CAP theorem
  - **Soft-State**
    - The state of the system may change over time, even without new inputs, because of the eventual consistency principle
  - **Eventual Consistency**
    - Modifications will eventually reach all servers, given enough time
- BASE is more flexible than ACID: it accepts some errors, whose occurrence is fairly rare

### 2.8 Comparison of RDBMS and NOSQL

*(Slide 18)*

**Comparison RDBMS (BDR) vs. NOSQL**

| RDBMS (BDR) | | NOSQL |
|---|---|---|
| Strong consistency | Vs | Eventual consistency |
| Large amount of data | Vs | Enormous amount of data |
| Possible scalability | Vs | Easy scalability |
| SQL | Vs | Map-Reduce |
| Good availability | Vs | Very high availability |
| ACID | Vs | BASE |

---

## 3. Types of NOSQL Databases

*(Slide 19 — section divider "3 — Types of NOSQL DB")*

### 3.1 Overview of the Four NOSQL Types

*(Slide 20)*

- **Key-value (Key-value Store):**
  - Objects of unknown structure identified by a unique key
  - Voldemort, Redis, Riak, …
- **Column-oriented (Column Store):**
  - Manage a large number of values on the same row: "one-to-many" relationships
  - Perform queries by key
  - Suited to storing lists: messages, posts, comments, ...
  - HBase, Cassandra, Hypertable, …
- **Document-oriented (Document databases):**
  - Management of collections of documents
  - Fields and associated values
  - Values can be queried (suited to storing user profiles)
  - MongoDB, CouchDB, Couchbase, …
- **Graph-oriented (Graph databases):**
  - To manage multiple relationships between objects (suited to data from social networks, …)
  - Neo4j, OrientDB, …

### 3.2 DBMSs Positioned on the CAP Triangle

*(Slide 21)*

> **[Diagram / Visual — (Slide 21)]:** A CAP triangle titled "SGBD et triangle CAP" (DBMS and the CAP triangle). Vertices: **Availability (Disponibilité)** at the top, **Consistency (Cohérence)** at bottom left, **Partition tolerance (Distribution)** at bottom right. A legend "Modèle" color-codes the data model: Relational (gold), Key-Value oriented (blue), Column oriented (green), Document oriented (red), Graph oriented (purple). Logos are placed by position:
>
> - Along the left (A–C) edge, in a gold box: **Oracle, SQL Server, MySQL, PostgreSQL, IBM DB2** (relational: consistency + availability).
> - Near the top right (A side), in a purple box: **neo4j, OrientDB, FlockDB** (graph); in a blue box: **Memcached, SimpleDB, Redis** (key-value).
> - Along the right (A–P) edge: in a green box **Apache Spark, Elasticsearch**; in a red box **Amazon DynamoDB, Couchbase, Apache Cassandra** (availability + partition tolerance).
> - Along the bottom (C–P) edge: in a green box **Apache HBase, Google Cloud Bigtable**; in a red box **MongoDB**; in a blue box **Azure Cosmos DB** (consistency + partition tolerance).

### 3.3 Key Value Stores Concept

*(Slide 22 — "NOSQL of Key/Value type (1)")*

- One of the simplest types, a sort of distributed Hashmap
- Designed to save data without defining a schema
- All data is in the form of key/value
  - The value can be a character string, a serialized object, a blob…
  - The data is opaque to the system: it is not possible to access it without going through the key
- Communications boil down to an HTTP REST interface (PUT, GET and DELETE)
- Goal: provide fast access to information, keep the session of a website…
- Have very high read and write performance and considerable horizontal scalability
- Examples: DynamoDB (Amazon), Azure Table Storage (ATS), Redis, BerkeleyDB, Voldemort (LinkedIn)

### 3.4 Key Value Stores CRUD and Example

*(Slide 23 — "NOSQL of Key/Value type (2)")*

- CRUD operations:
  - Create(key,value)
  - Read(key)
  - Update(key,value)
  - Delete(key)

> **[Diagram / Visual — (Slide 23)]:** A relational-to-key/value conversion example. Top left, a UML diagram with three linked classes: **Chien** (`id : integer`, `nom : varchar`, `humeur : varchar`, `date_naissance : date`, `couleur : enum`), **Aboiement** (`id : integer`, `id_chien : integer`, `aboiement : text`) and **Commentaire** (`id : integer`, `id_aboie : integer`, `id_chien : integer`, `commentaire : text`). Top right, a sample table (below). A big arrow points down to a key/value pair: key `Chien_12` points to a value string.

| Id | Nom | Humeur | Date_naissance | Couleur |
|---|---|---|---|---|
| 12 | Stella | Heureuse | 2007-04-01 | NULL |
| 13 | Wimma | Faim | NULL | Noire |
| 9 | Ninja | NULL | NULL | NULL |

Resulting key/value pair:

```text
Key:   Chien_12
Value: Nom_$#_Stella~~Humeur_$#_Heureuse~~Date_naissance_$#_2007-04-01…
```

*(Translation of data values: Heureuse = "Happy", Faim = "Hungry", Noire = "Black", Chien = "Dog", Nom = "Name", Humeur = "Mood", Date_naissance = "Birth date", Couleur = "Color", Aboiement = "Bark", Commentaire = "Comment".)*

### 3.5 Key Value Stores Uses Strengths and Weaknesses

*(Slide 24 — "NOSQL of Key/Value type (3)")*

- **Main uses**
  - data repository with very simple query needs
  - user profiles, preferences
  - shopping cart data
  - sensor data
  - data logs
- **Strengths:**
  - simple data model
  - good horizontal scaling for reads and writes:
    - scalability
    - availability
  - no maintenance required when adding/removing columns
- **Weaknesses:**
  - data model TOO simple: poor for complex data
  - querying only on key: pushes a large part of the complexity onto the application layer itself

### 3.6 Document Databases Concept

*(Slide 25 — "NOSQL document-oriented (1)")*

- Extend the key/value paradigm, with more complex "documents" in place of simple data, and a unique key for each of them
- JSON- or XML-type documents
- Each document is an object and contains one or more fields, and each field contains a typed value (string, date, binary or array)
- Allow storing, extracting and managing document-oriented information (semi-structured data)
- Advantage: being able to retrieve, via a single key, a set of hierarchically structured information
  - In relational databases, this would involve several joins
- Examples: Mongo DB (SourceForge), Couch DB (Apache), RavenDB (intended for .Net / Windows platforms, querying via LINQ)

### 3.7 Document Databases Example

*(Slide 26 — "NOSQL document-oriented (2)")*

> **[Diagram / Visual — (Slide 26)]:** The same relational model as Slide 23 (UML classes Chien, Aboiement, Commentaire and the sample table of dogs Stella, Wimma, Ninja) is converted, by a downward arrow, into a key pointing to a document. Key `Chien_12` points to **Document (V1)**. A second, richer **Document (V2)** nests the barks and comments inside the dog document. The V2 text on the slide is partly scrambled; it is reconstructed below in its logical structure.

Source table (same as Slide 23):

| Id | Nom | Humeur | Date_naissance | Couleur |
|---|---|---|---|---|
| 12 | Stella | Heureuse | 2007-04-01 | NULL |
| 13 | Wimma | Faim | NULL | Noire |
| 9 | Ninja | NULL | NULL | NULL |

**Key:** `Chien_12`

**Document (V1):**

```json
{
  type : « Chien »,
  nom : « Stella »,
  humeur : « Heureuse »,
  date_naissance : 2007-04-01
}
```

**Document (V2)** (reconstructed from the scrambled slide layout):

```json
{
  type : « Chien »,
  nom : « Stella »,
  humeur : « Heureuse »,
  date_naissance : 2007-04-01,
  aboiement : [
    { texte : « j'ai mangé de la pâtée »,
      commentaires : [
        { id_chien : « chien_4 »,
          texte : « on s'en fout! » }
      ]
    }
  ]
}
```

*(Translation of the string values: « Chien » = "Dog"; « Heureuse » = "Happy"; « j'ai mangé de la pâtée » = "I ate pet food"; « on s'en fout! » = "who cares!" / "we don't care!".)*

### 3.8 Document Databases Strengths and Weaknesses

*(Slide 27 — "NOSQL document-oriented (3)")*

- **Strengths:**
  - Simple but powerful data model (expression of nested structures)
  - Good scaling
  - Add/remove "columns" without updating the DB
  - Complex queries
- **Weaknesses:**
  - Unsuitable for interconnected data
  - Query model limited to keys (and indexes)
  - Can then be slow for large queries (with MapReduce)

### 3.9 Document Databases Main Uses

*(Slide 28 — "NOSQL document-oriented (4)")*

- "Document"-type NoSQL DBs are mainly used for:
  - Event logging
  - Content management systems (CMS)
  - Web analytics or real-time analytics
  - Product catalog
  - Operating systems

### 3.10 Column Stores Concept

*(Slide 29 — "NOSQL column-oriented (1)")*

- Evolution of the key/value DB
- Resembles RDBMSs, but with a dynamic number of columns, different from one record to another (no columns carrying NULL values)
- Offer very high performance and a highly scalable architecture
- Examples: HBase (Hadoop), Cassandra (Facebook, Twitter), BigTable (Google)

> **[Diagram / Visual — (Slide 29)]:** Two small tables, relational layout vs. column-oriented layout. Left: a classic grid with columns A–E and rows 1–3, with many empty cells. Right: the same data stored as column/value pairs per row, with no empty cells.

Relational-style grid (left):

| | A | B | C | D | E |
|---|---|---|---|---|---|
| 1 | Foo | Bar | Hello | | |
| 2 | | Tom | | | |
| 3 | | | Java | Scala | Cobol |

Column-oriented storage (right), each cell holds its column name plus its value:

| Row | Stored (column → value) |
|---|---|
| 1 | A → Foo, B → Bar, C → Hello |
| 2 | B → Tom |
| 3 | C → Java, D → Scala, E → Cobol |

### 3.11 Column Stores Core Concepts

*(Slide 30 — "NOSQL column-oriented (2)")*

- Concepts
  - **Column:**
    - Basic entity representing a data field
    - Each column is defined by a key / value pair
    - A column containing other columns is called a **super column**
  - **Super columns:**
    - Located in column families, they are often used like the rows of a table in the relational model
  - **Column family:**
    - Allow grouping several columns (or super columns)
    - Columns are grouped by row
    - Each row is identified by a unique identifier (comparable to the tables of the relational model) and is identified by a unique name

### 3.12 Column Stores Cassandra Example

*(Slide 31 — "NOSQL column-oriented (3)")*

> **[Diagram / Visual — (Slide 31)]:** Nested tables illustrating Cassandra's structure, captioned "Example Cassandra: Column / Super Column / Column Family".
>
> - Outer table **ColumnFamily** with header Key | Value; the key is `AddressBook`.
> - Its value is a **SuperColumns** table (Key | Value) with two entries:
>   - key `person1` → **Column** table (Name | Value): `firstName` = `John`; `lastName` = `Calagan`
>   - key `person2` → **Column** table (Name | Value): `firstName` = `George`; `lastName` = `Truffe`

### 3.13 Column Stores Strengths and Weaknesses

*(Slide 32 — "NOSQL column-oriented (4)")*

- **Strengths:**
  - Data model supporting semi-structured data
  - Naturally indexed (columns)
  - Good horizontal scaling: Map Reduce often used
- **Weaknesses:**
  - To be avoided for interconnected data: if the relationships between the data are as important as the data itself (such as distance or trajectory calculations)
  - To be avoided for complex data reads
  - Requires maintenance when adding / removing columns and their groupings
  - Queries must be pre-written, no ad-hoc queries

### 3.14 Column Stores Uses

*(Slide 33 — "NOSQL column-oriented (5)")*

- Uses
  - Netflix uses it notably for logging and analysis of its customers
  - Ebay uses it for search optimization
  - Adobe uses it for processing structured data and for Business Intelligence (BI)
  - TV companies use it to understand their audience and manage viewer voting (high number of fast writes and basic real-time analysis (Cassandra))
  - Used for event logging and for counters

### 3.15 Graph Databases Concept

*(Slide 34 — "NOSQL graph-oriented (1)")*

- Based on graph theory
- Relies on the notions of nodes, relationships and the properties attached to them
- Designed for data whose relationships are represented as graphs, and which have interconnected elements, with an undetermined number of relationships between them
- Suited to processing social network data
- Examples: Neo4J and InfiniteGraph, OrientDB

### 3.16 Graph Databases Example

*(Slide 35 — "NOSQL graph-oriented (2)")*

> **[Diagram / Visual — (Slide 35)]:** The same relational model and sample table as Slides 23 and 26 are converted, via a downward arrow, into a graph of labeled nodes (green rounded boxes) and labeled directed edges (red text on arrows):
>
> - Central node **Chien_12** with outgoing edges: `type` → "Chien"; `nom` → "Stella"; `humeur` → "Heureuse"; `date_naissance` → "2007-04-01"; `aboiements` → node **Aboiement_59** (printed "Aboiement_5 9").
> - **Aboiement_59** has an edge `texte` → « J'ai mangé de la pâtée! » ("I ate pet food!").
> - Node **Commentaire_83** has an edge `Commentaire_à` ("Comment on") → **Aboiement_59**, and an edge `texte` → « On s'en fout! » ("Who cares!").
> - Node **Chien_4** has an edge `commente` ("comments") → **Commentaire_83**.

Source table (same as Slides 23 and 26):

| Id | Nom | Humeur | Date_naissance | Couleur |
|---|---|---|---|---|
| 12 | Stella | Heureuse | 2007-04-01 | NULL |
| 13 | Wimma | Faim | NULL | Noire |
| 9 | Ninja | NULL | NULL | NULL |

### 3.17 Graph Databases Strengths Weaknesses and Uses

*(Slide 36 — "NOSQL graph-oriented (3)")*

- **Strengths:**
  - Powerful data model
  - Fast for linked data, much faster than RDBMSs
  - Well-established and high-performing query models: Tinkerpop, SPARQL and Cypher
- **Weaknesses:**
  - Fragmentation (sharding):
    - Even though they can scale fairly well
- **Uses:**
  - Recommendation engines
  - Business Intelligence (BI)
  - Social computing
  - Geospatial data, routing, shipping and geolocation services
  - Genealogy
  - Product catalog
  - Life sciences and scientific computing (bioinformatics, …)

---

## 4. MongoDB

*(Slide 37 — section divider "4 — MongoDB")*

### 4.1 MongoDB Introduction

*(Slide 38 — "MongoDB – Introduction")*

- MongoDB (from *Humongous*, meaning enormous)
- Document-oriented NOSQL DBMS, with a flexible and distributable schema
- Written in C++
- Distributed under the AGPL license
- Developed in 2007 by the company MongoDB

### 4.2 MongoDB Data Structure

*(Slide 39 — "MongoDB – Data structure")*

- Data represented in a flexible schema
- Data stored in the form of JSON-like documents (key/value pairs)
- The structure of the document is not fixed at its creation
  - But in general, the documents of the same collection have a similar structure (homogeneity)
- Documents are organized in the form of collections
  - A group of documents related by common indexes

> **[Diagram / Visual — (Slide 39)]:** Three overlapping JSON document cards stacked like a deck, labeled "Collection". The front card shows `{ name: "al", age: 18, status: "D", groups: [ "politics", "news" ] }`; the cards behind show the same fields (partly hidden: `na…`, `ag…`, `st…`, `gr…`). Takeaway: a collection is a set of similarly structured documents.

### 4.3 MongoDB Terminology Compared with SQL

*(Slide 40 — "MongoDB – Terminology")*

| SQL terminology | MongoDB terminology |
|---|---|
| Database | Database |
| Table | Collection |
| Row | Document |
| Column | Field |
| Index | Index |
| Join | Embedding or Reference |
| Primary Key (can be composite) | Primary Key (only one, represented by the field `_id`) |

### 4.4 MongoDB Documents and BSON

*(Slide 41 — "MongoDB – Document")*

- JSON-like data structure, composed of key/value pairs
- Stored on disk as a BSON document
  - BSON (Binary JSON) documents: serialized binary representation of a JSON document
  - Supports more data types than JSON
  - The value part can have any type supported by BSON, including other documents, arrays, and arrays of documents

```javascript
var mydoc = {
    _id: ObjectId("5099803df3f4948bd2f98391"),
    name: { first: "Alan", last: "Turing" },
    birth: new Date('Jun 23, 1912'),
    death: new Date('Jun 07, 1954'),
    contribs: [ "Turing machine", "Turing test", "Turingery" ],
    views : NumberLong(1250000)
}
```

### 4.5 MongoDB Primary Key Field and Naming Rules

*(Slide 42 — "MongoDB – Document")*

- The `_id` field
  - The only mandatory field, used as the primary key in a collection
  - Can be of any type other than Array
- Indexed fields have a size limit (1 MB)
- Field names cannot start with a `$`, contain the character "`.`" or the character "null"

The slide repeats the same example document as Slide 41:

```javascript
var mydoc = {
    _id: ObjectId("5099803df3f4948bd2f98391"),
    name: { first: "Alan", last: "Turing" },
    birth: new Date('Jun 23, 1912'),
    death: new Date('Jun 07, 1954'),
    contribs: [ "Turing machine", "Turing test", "Turingery" ],
    views : NumberLong(1250000)
}
```

### 4.6 MongoDB Document Limits GridFS and Field Order

*(Slide 43 — "MongoDB – Document")*

- Limits
  - Maximum size of a document: 16 MB
  - Use of the GridFS API to store documents larger than the allowed size
    - GridFS splits documents into chunks of equal size, and stores them as separate documents
- MongoDB preserves the order of the document's fields, as defined at their creation, except:
  - The `_id` field must always appear first
  - Update operations that include renaming a field may change the order of the fields in the document
- `_id` fields
  - Creation of a unique index when a collection is created
  - Recommended use of an `ObjectId`: small objects (12 bytes), unique and fast to generate

### 4.7 MongoDB Document Structure References

*(Slide 44 — "MongoDB – Document structure")*

- Two ways to represent relationships between data: **References** and **Embedded Data**
- **References**
  - Inclusion of links or references from one document to another
  - It is up to the application to resolve these references in order to access the associated data
  - This is called using **Normalized Data Models**

> **[Diagram / Visual — (Slide 44)]:** Three small JSON documents with arrows. The `user` document `{ _id: <ObjectId1>, username: "123xyz" }` is referenced by the `contact` document `{ _id: <ObjectId2>, user_id: <ObjectId1>, phone: "123-456-7890", email: "xyz@example.com" }` and by the `access` document `{ _id: <ObjectId3>, user_id: <ObjectId1>, level: 5, group: "dev" }`. The `user_id` fields (highlighted in green) have arrows pointing back to the user's `_id`.

### 4.8 MongoDB Document Structure Embedded Data

*(Slide 45 — "MongoDB – Document structure")*

- **Embedded Data**
  - Saving the associated data in the same document structure
  - It is possible to include documents in a field or an array
  - Allows applications to retrieve and manipulate several levels of hierarchy in a single statement
  - These are the **Denormalized Data Models**

```javascript
{
  _id: <ObjectId1>,
  username: "123xyz",
  contact: {
              phone: "123-456-7890",
              email: "xyz@example.com"
           },
  access: {
              level: 5,
              group: "dev"
          }
}
```

> **[Diagram / Visual — (Slide 45)]:** The document above, with green brackets labeling the `contact` and `access` values as "Embedded sub-document".

### 4.9 Choosing Between References and Embedded Data

*(Slide 46 — "MongoDB – Document structure")*

- How to choose between References and Embedded Data?
  - Choose **references** when:
    - Embedding would produce duplicated data without major benefits in terms of read performance
    - You want to represent complex many-to-many relationships
    - You want to model large hierarchical data sets
  - Choose **embedded data** when:
    - You have "contains" relationships between elements (one-to-one models)
      - Example: person and address
    - You have one-to-many relationships, where the child documents (many) always appear in the context of the parent documents (one)
      - Example: person and several emails

### 4.10 MongoDB Reading Overview

*(Slide 47 — "MongoDB – Reading")*

- Reading
  - Targets a single specific collection of documents
  - Targets specific criteria or conditions, to identify the document to return
  - Can include a projection on the fields of the document to return
  - Can define Modifiers to impose limits, an order, a filter…

```javascript
db.users.find( { age: { $gt: 18 } } ).sort( {age: 1} )
```

> **[Diagram / Visual — (Slide 47)]:** The query above is annotated: `users` = Collection, `{ age: { $gt: 18 } }` = Query Criteria, `.sort( {age: 1} )` = Modifier. Illustration: the `users` collection holds seven documents with ages 18, 28, 21, 38, 18, 38, 31. After "Query Criteria" five remain (ages 28, 21, 38, 38, 31). After "Modifier" the Results are sorted ascending: 21, 28, 31, 38, 38.

### 4.11 MongoDB Reading find and findOne

*(Slide 48 — "MongoDB – Reading")*

- Read operation
  - MongoDB provides a `db.collection.find()` method for extracting data
    - Accepts the query criteria, as well as projections
    - Returns a cursor to the matching documents
  - Also provides a `db.collection.findOne()` method returning a single document

```javascript
db.users.find(
   { age: { $gt: 18 } },
   { name: 1, address: 1 }
).limit(5)
```

Annotations: `users` = collection; `{ age: { $gt: 18 } }` = query criteria; `{ name: 1, address: 1 }` = projection; `.limit(5)` = cursor modifier.

SQL equivalent:

```sql
SELECT _id, name, address
FROM   users
WHERE  age > 18
LIMIT  5
```

Annotations: `SELECT _id, name, address` = projection; `FROM users` = table; `WHERE age > 18` = select criteria; `LIMIT 5` = cursor modifier.

### 4.12 MongoDB Reading Projections

*(Slide 49 — "MongoDB – Reading")*

- Projections
  - Second argument of the `find()` method
  - Can specify the list of fields to display or to exclude
  - Apart from excluding the `_id` field (which is displayed by default), it is forbidden to mix inclusive and exclusive projections

```javascript
db.users.find( { age: 18 }, { name: 1, _id: 0 } )
```

> **[Diagram / Visual — (Slide 49)]:** Annotations: `users` = Collection, `{ age: 18 }` = Query Criteria, `{ name: 1, _id: 0 }` = Projection. Illustration: the `users` collection with ages 18, 28, 21, 38, 18, 38, 31 → after "Query Criteria" two documents with `age: 18` remain → after "Projection" the Results are `{ name: "al" }` and `{ name: "bob" }`.

### 4.13 MongoDB Writing Overview

*(Slide 50 — "MongoDB – Writing")*

- Modification
  - Creation, update or deletion of data
  - These operations modify the data of a single collection
  - Definition of criteria to select the documents to modify or delete

```javascript
db.users.insert(
              {
                name: "sue",
                age: 26,
                status: "A",
                groups: [ "news", "sports" ]
              }
            )
```

> **[Diagram / Visual — (Slide 50)]:** The `insert` call is annotated: `db.users` = Collection, the object = Document. Illustration: the document `{ name: "sue", age: 26, status: "A", groups: [ "news", "sports" ] }` is inserted into the `users` collection, which already contains documents for al (18), lee (28), jan (21), kai (38), sam (18), mel (38), ryan (31); the new `sue` (26) is added as the last, highlighted entry.

### 4.14 MongoDB Writing Document Insertion

*(Slide 51 — "MongoDB – Writing")*

- Document insertion
  - If you add a document without an `_id` field, the system adds it itself by generating a field of type `ObjectId`

```javascript
db.users.insert (
   {
     name: "sue",
     age: 26,
     status: "A"
   }
)
```

Annotations: `db.users.insert (` = collection; each line `name: "sue"`, `age: 26`, `status: "A"` = field: value; the whole braces `{ ... }` = document.

### 4.15 MongoDB Writing Document Updates

*(Slide 52 — "MongoDB – Writing")*

- Updating documents
  - The `update` method can accept criteria for selecting the documents to modify, and options that affect its behavior.
  - An `update` operation modifies a single document by default (several docs if `multi:true`)
  - There is an `upsert` option: if `true`, and the document to modify does not exist in the collection, it is automatically inserted

```javascript
db.users.update(
   { age: { $gt: 18 } },
   { $set: { status: "A" } },
   { multi: true }
)
```

Annotations: `db.users` = collection; `{ age: { $gt: 18 } }` = update criteria; `{ $set: { status: "A" } }` = update action; `{ multi: true }` = update option.

### 4.16 MongoDB Writing Document Removal

*(Slide 53 — "MongoDB – Writing")*

- Deleting documents
  - The `remove` method deletes documents from a collection
  - Accepts criteria for selecting the documents to delete
  - By default deletes all the documents matching the selection criteria (unless otherwise indicated in an appropriate flag)

```javascript
db.users.remove(
   { status: "D" }
)
```

Annotations: `db.users` = collection; `{ status: "D" }` = remove criteria.

### 4.17 MongoDB Writing Atomicity and Document Growth

*(Slide 54 — "MongoDB – Writing")*

- Write operations are atomic at the level of a single document
  - No write operation can atomically affect more than a single document or collection
  - The use of embedded data makes writing easier
  - Data normalization (references to data in other collections) involves several write operations which are not atomic.
- Some modifications (a `push` into arrays, or adding a field) increase the size of documents
  - For the MMAPv1 storage engine, if the size of a document exceeds the size allowed for that document, MongoDB reallocates it on disk
  - If your application requires several modifications that increase the size of documents, consider using references instead

### 4.18 MongoDB Aggregation Pipeline Example

*(Slide 55 — "MongoDB – Aggregate")*

```javascript
db.orders.aggregate( [
    { $match: { status: "A" } },
    { $group: { _id: "$cust_id", total: { $sum: "$amount" } } }
] )
```

Annotations: `db.orders` = Collection; the first line is the `$match` stage; the second line is the `$group` stage.

> **[Diagram / Visual — (Slide 55)]:** A three-step pipeline illustration.
>
> - **orders** collection (4 documents): `{cust_id: "A123", amount: 500, status: "A"}`, `{cust_id: "A123", amount: 250, status: "A"}`, `{cust_id: "B212", amount: 200, status: "A"}`, `{cust_id: "A123", amount: 300, status: "D"}`.
> - After **$match** (`status: "A"`): the first three documents remain (the `status: "D"` one is dropped); the `cust_id` values are highlighted.
> - After **$group** (by `cust_id`, summing `amount`), **Results**: `{ _id: "A123", total: 750 }` and `{ _id: "B212", total: 200 }`.

### 4.19 MongoDB Commands CRUD Queries

*(Slide 56 — "MongoDB – Commands")*

Link to Cheat Sheet: https://dhodgin.files.wordpress.com/2016/11/mongo-shell-cheat-sheet-v3-4.pdf

> **[Diagram / Visual — (Slide 56)]:** An excerpt of the cheat sheet titled "CRUD Queries", with a box "Query commands (db.collection.)" listing:

| Command | Description |
|---|---|
| `find()` | perform a query and return a results cursor |
| `findAndModify()` | atomically find and update |
| `findOne()` | perform a query and return a document |
| `distinct()` | query for distinct documents on a field |
| `insert()` | insert a new document into the collection |
| `remove()` | remove a document from a collection |
| `save()` | wrapper around insert and update to save |
| `update()` | update one or more documents |

### 4.20 MongoDB Commands Update Projection and Query Operators

*(Slide 57 — "MongoDB – Commands")*

> **[Diagram / Visual — (Slide 57)]:** Cheat-sheet excerpt in two columns: left column "Update Operators ($)" and "Projection Operators ($)", right column "Query Operators ($)". Contents are transcribed below exactly.

**Update Operators ($)**

*Fields*

| Operator | Description |
|---|---|
| `$inc` | increment a value by a specified amount |
| `$rename` | rename a field |
| `$setOnInsert` | set a value only if inserting |
| `$set` | set the value of a field on an existing document |
| `$unset` | remove the field from an existing document |

*Array Operators*

| Operator | Description |
|---|---|
| `$` | update the first element in an array that matches |
| `$addToSet` | add element to array if it doesn't exist |
| `$pop` | remove the first or last item of an array |
| `$pullAll` | remove multiple values from an array |
| `$pull` | remove items which match a query statement |
| `$push` | adds an item to an array |

*Array Modifiers*

| Operator | Description |
|---|---|
| `$each` | modify `$push` and `$addToSet` to add many |
| `$slice` | modify `$push` to limit size of updated array |
| `$sort` | modify `$push` to reorder documents in array |
| `$position` | modify `$push` to specify the location to push at in array |

*Bitwise*

| Operator | Description |
|---|---|
| `$bit` | performs bitwise AND and OR updates |

*Isolation*

| Operator | Description |
|---|---|
| `$isolated` | improve isolation of the operation |

**Projection Operators ($)**

| Operator | Description |
|---|---|
| `$` | project the first element in an array that matches |
| `$elemMatch` | project only the first element match |
| `$slice` | limit number of elements projected from array |

**Query Operators ($)**

*Comparison*

| Operator | Description |
|---|---|
| `$gt` | matches values greater than the value |
| `$gte` | matches values greater than or equal the value |
| `$in` | matches values supplied in an array |
| `$lt` | matches values less than the value |
| `$lte` | matches values less than or equal the value |
| `$ne` | matches all values that are not equal to given |
| `$nin` | matches values that do not exist in an array |

*Logical*

| Operator | Description |
|---|---|
| `$or` | joins query clauses with a logical OR |
| `$and` | joins query clauses with a logical AND |
| `$not` | returns documents that do not match |
| `$nor` | joins query clauses with a logical NOR |

*Element*

| Operator | Description |
|---|---|
| `$exists` | matches documents that have a field |
| `$type` | matches a field if it is of a given type |

*Evaluation*

| Operator | Description |
|---|---|
| `$mod` | perform a modulo on a field and select if 0 |
| `$regex` | matches a regex expression on a field |
| `$where` | matches against a JavaScript expression |

*Geospatial*

| Operator | Description |
|---|---|
| `$geoWithin` | matches within a bounding geometry |
| `$geoIntersects` | matches intersection in a geometry |
| `$near` | matches near a geospatial point |
| `$nearSphere` | matches near a point on a sphere |

*Array*

| Operator | Description |
|---|---|
| `$all` | matches arrays that contain all elements given |
| `$elemMatch` | matches multiple conditions in array |
| `$size` | matches if the array is of specified size |

### 4.21 MongoDB Commands Aggregation Operators

*(Slide 58 — "MongoDB – Commands")*

> **[Diagram / Visual — (Slide 58)]:** Cheat-sheet excerpt in two parts: on the left, a box titled "Analytic Queries" containing "Aggregation Operators ($)" with "Pipeline Operators"; on the right, "Aggregation Expression Operators ($)" with Accumulators, Boolean Operators and Comparison Operators. Contents are transcribed below exactly.

**Aggregation Operators ($) — Pipeline Operators**

| Operator | Description |
|---|---|
| `$project` | reshape a document |
| `$match` | match documents against a query |
| `$limit` | restrict the number of documents returned |
| `$skip` | skip over some documents and return the rest |
| `$unwind` | open elements of an array into documents |
| `$group` | group on a field and aggregate values |
| `$sort` | sort on a specified field |
| `$geoNear` | get documents near a geospatial point |

**Aggregation Expression Operators ($)**

*Accumulators ($group and $project stages)*

| Operator | Description |
|---|---|
| `$addToSet` | return a unique array of values for group |
| `$first` | return the first value in a group |
| `$last` | return the last value in a group |
| `$max` | return the highest value in a group |
| `$min` | return the lowest value in a group |
| `$avg` | return an average of all values in a group |
| `$push` | return an array of values for a grouped field |
| `$sum` | return the sum of all values in a group |
| `$stdDevPop` | return the population standard deviation of the input |
| `$stdDevSamp` | return the sample standard deviation of the input |

*Boolean Operators*

| Operator | Description |
|---|---|
| `$and` | returns true when all values in array are true |
| `$or` | returns true when any value in its array are true |
| `$not` | returns boolean value that is opposite of input |

*Comparison Operators*

| Operator | Description |
|---|---|
| `$cmp` | return the result of a compare as an integer |
| `$eq` | return true if two values are equal |
| `$gt` | return true if first value greater than 2nd |
| `$gte` | return true if first value greater or equal to 2nd |
| `$lt` | return true if first value less than 2nd |
| `$lte` | return true if first value less than or equal 2nd |
| `$ne` | return true if two values are not equal |
