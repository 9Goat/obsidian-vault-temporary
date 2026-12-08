---
title: "NoSQL & MongoDB — Complete Exam Cheatsheet"
type: cheatsheet
course: NoSQL
scope: course
tags:
  - exam-prep
  - nosql
  - mongodb
  - cheatsheet
  - cap-theorem
  - aggregation
  - crud
---

# NoSQL & MongoDB — Complete Exam Cheatsheet

One-file summary of the whole course: **theory** (NoSQL foundations, CAP, BASE, database families) + **practice** (MongoDB modeling, CRUD, query operators, aggregation, TD/TP exercises) + **exam Q&A**.

Built from:
[[01_Introduction_to_NoSQL_and_Distributed_Systems]], [[02_CAP_Theorem_BASE_and_RDBMS_Comparison]], [[03_Types_of_NoSQL_Databases]], [[04_MongoDB_Architecture_and_Data_Modeling]], [[05_MongoDB_CRUD_Operations_and_Query_Operators]], [[06_MongoDB_Aggregation_Pipeline_and_Operators]], [[07_MongoDB_TD3_and_TP_Solved_Exercises]], plus `course: NoSQL mongodb.md`, `TD NoSQL mongo.md`, `TP NoSQL MongoDb.md`.

**How to use:** read the tables for a fast pass → drill the **§10 Exam Traps** → finish with **§11 Questions & Answers**. Code blocks are copy-ready `mongosh` syntax.

---

## 0. Course Map (60 seconds)

| # | Block | One-line |
| :-- | :-- | :-- |
| 1 | NoSQL foundations | Not Only SQL; schema-less, scale-out, highly available, BASE. |
| 2 | CAP / ACID / BASE | Distributed systems pick **CP or AP** (never CA); ACID vs BASE. |
| 3 | Four families | Key-Value, Document, Column, Graph (+ CAP positions). |
| 4 | MongoDB architecture | BSON, `_id`, 16 MB limit / GridFS, References vs Embedded. |
| 5 | CRUD & querying | `insert/find/update/delete` + `$` operators, projections, regex. |
| 6 | Aggregation | Pipeline stages (`$match → $unwind → $group → $sort`), `$lookup`, `$out`/`$merge`. |
| 7 | Exercises | TD3 (modeling + queries) and TP (restaurants + Tunisia weather). |

---

## 1. NoSQL Foundations

### 1.1 Definition & history

| Item | Fact |
| :-- | :-- |
| **Meaning** | **NOSQL = Not Only SQL** — *not* "No SQL". Prefer the spelling **NOSQL**. |
| **Coined by** | **Carlo Strozzi (1988)** — lightweight DB without an SQL interface. |
| **Modern revival** | **2011** NOSQL Meetup, San Francisco (MongoDB, Cassandra, HBase, CouchDB…). |
| **Nature** | Non-relational, widely distributed DBs for fast ad-hoc analysis of huge, disparate data. |
| **Other names** | Cloud Databases, Non-Relational Databases, Big Data Databases. |

### 1.2 Objective + 4 core characteristics

- **Objective:** efficiently manage **very large volumes** of (often unstructured/semi-structured) data with **high availability** and **horizontal scaling** that RDBMSs struggle to deliver.
- **Four traits:**
  1. **Schema-less** (no fixed schema) — flexible document/record structure.
  2. **Horizontal scalability (scale-out)** — distribute data across servers/clusters via **sharding**.
  3. **High availability & fault tolerance** — native **replication** across nodes.
  4. **BASE model** — Basically Available, Soft state, Eventual consistency.

### 1.3 Why NoSQL + scalability

Three new demands from Google/Facebook/Amazon/Twitter: **large volumes**, **heterogeneous data**, **high availability**.

| | **Vertical scaling (scale up)** | **Horizontal scaling (scale out)** |
| :-- | :-- | :-- |
| What you add | CPU/RAM/disk to **one node** | **More nodes** (machines) forming a cluster |
| Limits | Hardware ceiling, expensive, single point of failure | ~Unlimited, commodity hardware, fault tolerant |
| Used by | Classic RDBMS | NoSQL / distributed systems |

> Distributed systems are required for a **truly scalable** application.

### 1.4 Distributed systems & data centers

- **Distributed system:** software coordinating several computers that **exchange messages over a network**, use **commodity, easily replaceable hardware**, and distribute data across **data centers** to (1) manage huge volumes, (2) ensure **service continuity** if one server fails.
- **Data center = racks of servers** (cabinets/bays) with tiered bandwidth:

| Link | Bandwidth |
| :-- | :-- |
| **Rack level** | 1–10 GB/s |
| **Between racks** | 100 MB/s |
| **Inter data centers** | Internet |

- **Tiered network:** Core (L3) → Aggregation (L3) → Access (L2/L3 rack switches) → server racks.
- **Famous data centers:** Google (~2.5M servers, 14 DCs in 2015 → 24 in 2020); Facebook (~180k servers → 17 DCs); Microsoft (~1M servers → 27 DCs; **Natick Project** = underwater DC, 12 racks / 864 servers / 27.6 PB).

### 1.5 Two distributed processing strategies

| Strategy | Idea | Example |
| :-- | :-- | :-- |
| **Distribute processing** | Spread computation over many machines to absorb heavy loads; send data to where it's processed; chain remote executions. | Workflow / web services |
| **Distribute data** | Spread data over many servers; **push the program to the data** (a small program is cheaper to move than terabytes). | **MapReduce** |

> ⚠️ Big-data rule: **move computation to the data**, never the data to a central server.

---

## 2. CAP Theorem, ACID, BASE & RDBMS Comparison

### 2.1 Why RDBMS struggle + ACID

- RDBMS costs in a distributed context: **JOINs** across tables + **referential integrity** (linked data is hard to distribute).
- Maintaining strict ACID at scale is **difficult and hurts performance** → NoSQL **relaxes ACID** or drops multi-record transactions.

| ACID | Meaning |
| :-- | :-- |
| **A — Atomicity** | Transaction executes **entirely or not at all**. |
| **C — Consistency** | Transaction respects all **integrity constraints** after execution. |
| **I — Isolation** | Changes visible/modifiable only once the transaction is **validated**. |
| **D — Durability** | After `commit`, changes are **permanent**. |

### 2.2 CAP Theorem (Brewer, 2000)

> In a distributed system it is **impossible to satisfy C, A and P simultaneously** → **choose 2**.

| Property | Meaning |
| :-- | :-- |
| **C — Consistency** | All nodes see **exactly the same data at the same time**. |
| **A — Availability** | Loss of nodes doesn't stop survivors; **every request gets a response**. |
| **P — Partition tolerance** | System keeps responding despite a **network cut** between nodes. |

**Replication scenarios** (write $v_1 \to v_2$; readers $L_1, L_2$):

| Choice | Setup | Behaviour |
| :-- | :-- | :-- |
| **CA** | **Single node**, no distribution | Always consistent; **0% fault tolerance** (only single-node RDBMS). |
| **CP** | 2 nodes, **synchronous** replication | $L_2$ **waits** until replica = $v_2$ → consistent, but a partitioned write is blocked. |
| **AP** | 2 nodes, **asynchronous** replication | $L_2$ immediately reads **stale $v_1$** → available but temporarily inconsistent. |

**The 3 architecture examples (`Users` dataset):**

| Example | Setup | Consistency | Availability |
| :-- | :-- | :-- | :-- |
| 1 | 1 node (`Users A–Z`) | Auto-consistent | **0%** — lose 100% of data if it fails |
| 2 | 2 **sharded** nodes, no replica (A–M / N–Z) | Easy (disjoint keys) | Poor — lose **50%** if one node dies |
| 3 | 2 **replicated** nodes (both A–Z) | Needs inter-node sync; degrades as nodes grow | **100%** + load balancing |

**During a partition (Example 3, 2 DCs, link cut):**
- **Choose A over C** → allow reads/writes on both → servers **diverge (inconsistent)**.
- **Choose C over A** → disable writes → consistent but **unavailable** (e.g. **bank transactions**).

> ⚠️ **P is unavoidable** in a real distributed system → pick **CP** (MongoDB, HBase) or **AP** (Cassandra, DynamoDB). **CA** exists only in single-node setups.

### 2.3 BASE

| BASE | Meaning |
| :-- | :-- |
| **B — Basically Available** | Guarantees availability as defined in CAP. |
| **S — Soft state** | State may change over time **even without new input** (async propagation). |
| **E — Eventual consistency** | Modifications **eventually reach all servers**, given enough time. |

> BASE is more flexible than ACID: it tolerates rare, temporary inconsistencies.

### 2.4 RDBMS vs NoSQL (master table)

| Criteria | RDBMS | NoSQL |
| :-- | :-- | :-- |
| **Data model** | Tables (rows/columns) | Documents, Key-Value, Columns, Graphs |
| **Schema** | Rigid, predefined | Dynamic, flexible (schema-less) |
| **Consistency** | Strong | Eventual |
| **Data volume** | Large | Enormous |
| **Scalability** | Vertical (possible) | Horizontal (easy) |
| **Query/processing** | SQL | Map-Reduce + NoSQL APIs |
| **Availability** | Good | Very high |
| **Transactions** | Strict **ACID** | **BASE** |
| **Joins** | Native, optimized | Avoided (embedding / app-level) |

---

## 3. Types of NoSQL Databases

### 3.1 The four families

| Family | Principle | Examples | Recommended apps |
| :-- | :-- | :-- | :-- |
| **Key-Value** | `(key, value)` pairs, value opaque; distributed hashmap | Redis, Riak, Voldemort, DynamoDB, ATS, BerkeleyDB | Sessions, carts, caching, profiles, sensors, logs |
| **Document** | Semi-structured documents (JSON/BSON/XML), queryable fields | **MongoDB**, CouchDB, Couchbase, RavenDB | Catalogs, CMS, profiles, web/real-time analytics, event logging |
| **Column** | Column families, **dynamic columns per row**, no NULLs stored, key queries | HBase, Cassandra, Hypertable, BigTable | Big-data analytics, IoT, time series, logging, counters |
| **Graph** | Nodes + directed edges + properties | Neo4j, OrientDB, InfiniteGraph, FlockDB | Social networks, recommendations, fraud detection, geospatial/routing, genealogy |

### 3.2 CAP triangle positions

| Edge | Category | Systems |
| :-- | :-- | :-- |
| **A–C** (CA) | Relational | Oracle, SQL Server, MySQL, PostgreSQL, IBM DB2 |
| **A–P** (AP) | Document/KV/Column | **Cassandra, DynamoDB**, Couchbase (also Apache Spark, Elasticsearch listed green) |
| **C–P** (CP) | Column/Document/KV | **MongoDB**, HBase, Google Bigtable, Azure Cosmos DB |
| Near A | Graph/KV | Neo4j, OrientDB, FlockDB; Memcached, SimpleDB, Redis |

> Remember the exam pair: **MongoDB = CP**, **Cassandra/DynamoDB = AP**.

### 3.3 Key-Value stores

- Distributed **hashmap**, schema-less; value = string / serialized object / blob.
- **Data is opaque** → can only be accessed **through its key**.
- Interface (HTTP REST): `PUT`, `GET`, `DELETE`; CRUD = `Create(k,v)`, `Read(k)`, `Update(k,v)`, `Delete(k)`.
- **Relational→KV example:** table row → `Key: Chien_12`, `Value: Nom_$#_Stella~~Humeur_$#_Heureuse~~...`.
- **Strengths:** simple, high read/write scale, no column maintenance.
- **Weaknesses:** model too simple; query **only on key** → complexity moves to the app.

### 3.4 Document stores

- Extend key-value: value becomes a **structured document**, accessed by a unique key.
- Fields have typed values (string, date, binary, array, **nested document**).
- **Key advantage:** retrieve a whole **hierarchy with one key** instead of multiple joins.
- **Relational→Document example:** `Chien_12` → JSON with nested `aboiement[]` → `commentaires[]`.
- **Strengths:** powerful nested model, good scaling, add/remove fields freely, complex queries.
- **Weaknesses:** poor for **highly interconnected** data; query model limited to keys/indexes; can be slow on large analytics (MapReduce).

### 3.5 Column stores

- Evolution of key-value; resembles RDBMS **but with dynamic columns per record**; **no NULL columns stored**.
- **Sparse storage:** store only `(column → value)` pairs that exist.
  - Row1: `A→Foo, B→Bar, C→Hello`; Row2: `B→Tom`; Row3: `C→Java, D→Scala, E→Cobol`.
- **Vocabulary:** **Column** = key/value field; **Super column** = column containing columns; **Column family** = columns/super-columns grouped by row (≈ relational table), each row has a unique key.
- **Cassandra example:** `AddressBook` → `person1 → {firstName:John, lastName:Calagan}`.
- **Strengths:** semi-structured, naturally indexed (columns), good horizontal scale (MapReduce).
- **Weaknesses:** avoid **interconnected data** and complex reads; maintenance when changing columns/groups; **no ad-hoc queries** (must pre-write).
- **Uses:** Netflix logging, eBay search, Adobe BI, TV audience/voting, event logging, counters.

### 3.6 Graph stores

- Based on **graph theory**: **nodes**, **relationships (directed edges)**, **properties**.
- Designed for **interconnected elements** with an unbounded number of relationships.
- **Relational→Graph example:** `Chien_12 —aboiements→ Aboiement_59 —Commentaire_à← Commentaire_83 ←commente— Chien_4`.
- **Query languages:** Tinkerpop, SPARQL, Cypher.
- **Strengths:** powerful model; **much faster than RDBMS for linked data**.
- **Weaknesses:** **sharding is hard** (traversals cross servers).

### 3.7 Same data, four models (mental picture)

| Model | Shape of `Chien_12` |
| :-- | :-- |
| Key-Value | One opaque string blob keyed by `Chien_12`. |
| Document | JSON object, barks/comments nested inside. |
| Column | Row keyed `Chien_12` with `(column,value)` pairs. |
| Graph | Node `Chien_12` + edges to `Aboiement_59` → `Commentaire_83`. |

---

## 4. MongoDB Architecture & Data Modeling

### 4.1 Fast facts

| Item | Fact |
| :-- | :-- |
| Name | From **Humongous** (enormous) |
| Type | Document-oriented NoSQL DBMS, flexible & distributable schema |
| Written in | **C++** |
| License | **AGPL** |
| Created | **2007** by MongoDB |
| Storage | JSON-like **documents** grouped into **collections** (docs share common indexes; usually similar structure) |

### 4.2 SQL ↔ MongoDB terminology

| SQL | MongoDB |
| :-- | :-- |
| Database | Database |
| **Table** | **Collection** |
| **Row** | **Document** |
| **Column** | **Field** |
| Index | Index |
| **Join** | **Embedding** or **Reference** |
| Primary key (can be composite) | Primary key = **`_id`** (only one) |

### 4.3 BSON

> **BSON = Binary JSON** — the serialized binary form of a JSON document stored on disk.

- Supports **more types** than JSON: `ObjectId`, `Date`, `NumberLong`, binary, nested docs, arrays, arrays of documents.

```javascript
var mydoc = {
  _id: ObjectId("5099803df3f4948bd2f98391"),
  name: { first: "Alan", last: "Turing" },
  birth: new Date('Jun 23, 1912'),
  contribs: [ "Turing machine", "Turing test" ],
  views: NumberLong(1250000)
}
```

### 4.4 `_id` + limits + naming rules

| Rule | Detail |
| :-- | :-- |
| **`_id`** | **Only mandatory field**, primary key; **any BSON type except `Array`**. |
| Auto ID | Omitted → MongoDB generates a **12-byte `ObjectId`** (unique, fast). |
| Index | `_id` gets a **unique index** automatically. |
| **Indexed field size** | Max **1 MB**. |
| **Field names** | Cannot start with `$`, contain `.`, or contain `null` char. |
| **Document size** | Max **16 MB**; larger files → **GridFS** (splits into **equal-size chunks** as separate docs). |
| **Field order** | Preserved **except**: `_id` always **first**; a **rename** update may reorder. |

### 4.5 References vs Embedded (the key modeling decision)

| | **References** (Normalized) | **Embedded** (Denormalized) |
| :-- | :-- | :-- |
| How | Store `_id` links; app or `$lookup` resolves | Nest sub-documents/arrays in the parent |
| Read | Multiple queries / joins | **Single statement** |
| Atomicity | Multiple writes → **not atomic together** | **Single-document atomic write** |
| Choose when | • Duplication with no read gain<br>• Complex **many-to-many**<br>• Large **hierarchical** data<br>• Frequent doc **growth** (avoids realloc in MMAPv1) | • **"Contains"/1-1** (person↔address)<br>• **1-many** where children always belong to parent (person↔emails)<br>• Need single-doc atomicity |

**Embedded example:**

```javascript
{
  _id: ObjectId("..."),
  username: "123xyz",
  contact: { phone: "123-456-7890", email: "xyz@example.com" },
  access:  { level: 5, group: "dev" }
}
```

### 4.6 Modeling workflow (exam recipe)

1. Identify **documents** and their **access patterns** (schema is **query-driven**).
2. Ask: *is the child always read/written with the parent?* → **embed**; else → **reference**.
3. Check cardinality: 1-1 / 1-many → embed; many-many / large hierarchy → reference.
4. Check growth: fields that grow often → prefer references (MMAPv1 realloc).
5. Split into **as many collections as the needed queries** demand (TD3 Ex3 makes 2 denormalized collections).

---

## 5. MongoDB CRUD & Querying

### 5.1 DB / collection commands

```javascript
db.operation()                 // on current DB
db.collection.operation()      // on a collection

show dbs                       // list databases
db                             // current database
use bibliotheque               // select (created on first insert)
db.dropDatabase()              // drop current DB
db.help()                      // list DB operations

db.createCollection("livres")  // create collection
show collections
db.livres.drop()               // drop collection
```

### 5.2 Importing data

- **Compass (GUI):** create DB `emplacements` → collection `restaurants` → **Add data → Import file** → `restaurants.json`.
- **CLI / Docker:**
```bash
docker cp restaurants.json mongodb:/
docker exec -it mongodb bash
# create db + collection in mongosh, then quit
mongoimport -d emplacements -c restaurants /restaurants.json
```

### 5.3 Create — insert

```javascript
db.livres.insertOne({ Titre: "MongoDB: the definitive guide", Prix: 42.73 });
db.livres.insertMany([ { Titre: "Book A" }, { Titre: "Book B" } ]);
```
- Methods: `insert()`, `insertOne()`, `insertMany()`.
- Omitted `_id` → auto **ObjectId**; **no schema checks** on insert.

### 5.4 Read — `find` / `findOne` + modifiers

```javascript
db.collection.find(query, projection)   // cursor (20 shown; type `it` for more)
db.collection.findOne(query, projection)
```

| Modifier | Effect |
| :-- | :-- |
| `.pretty()` | Formatted output |
| `.sort({ f: 1 })` | `1` asc, `-1` desc; multi-key `.sort({ borough:1, name:-1 })` |
| `.limit(n)` | Keep first n |
| `.skip(n)` | Skip n |
| `.count()` / `.countDocuments(q)` | Count |
| `.distinct("field")` | Unique values |
| `.findAndModify()` | Atomic find + update |

### 5.5 Projections

**Format:** `{ field: 1 }` include, `{ field: 0 }` exclude.

| Rule | Detail |
| :-- | :-- |
| `_id` | **Included by default**; hide with `_id: 0`. |
| Mixing | **Cannot mix `1` and `0`**, **except** excluding `_id` with inclusions. ✅ `{name:1,_id:0}` · ❌ `{name:1,grades:0}` |
| Nested / arrays | Quoted dot notation: `"address.street":1`, `"address.coord.coordinates.0"` |

**SQL equivalent:**

```javascript
db.users.find({ age: { $gt: 18 } }, { name: 1, address: 1 }).limit(5)
```
```sql
SELECT _id, name, address FROM users WHERE age > 18 LIMIT 5;
```

### 5.6 Exact match & regex

```javascript
db.restaurants.find({ borough: "Brooklyn", cuisine: "Italian" }) // implicit AND
db.restaurants.find({ name: null })      // null OR missing

db.restaurants.find({ name: /pizza/i })  // contains (case-insensitive)
db.restaurants.find({ name: /^A/ })      // starts with A
db.restaurants.find({ name: /a$/ })      // ends with a
db.restaurants.find({ name: /^.{7}$/ })  // exactly 7 chars
db.restaurants.find({ name: /[0-9]/ })   // contains a digit
```
Regex options: **`i`** case-insensitive, **`m`** multiline.

### 5.7 Query operators (`$`)

| Category | Operator | Meaning | Example |
| :-- | :-- | :-- | :-- |
| **Comparison** | `$gt`,`$gte` | `>`,`>=` | `{age:{$gt:18}}` |
| | `$lt`,`$lte` | `<`,`<=` | `{score:{$gte:10,$lte:14}}` |
| | `$ne` | `!=` | `{age:{$ne:10}}` |
| | `$in`,`$nin` | IN / NOT IN | `{age:{$in:[10,20,30]}}` |
| **Logical** | `$or` | OR | `{$or:[{a:{$gt:10}},{a:{$lt:5}}]}` |
| | `$and` | AND | `{$and:[{a:{$gt:5}},{a:{$lt:10}}]}` |
| | `$not` | negate an operator | `{"g.score":{$not:{$gte:10}}}` |
| | `$nor` | none match | `{$nor:[{a:1},{b:2}]}` |
| **Element** | `$exists` | field exists | `{champ:{$exists:true}}` |
| | `$type` | BSON type | `{age:{$type:"number"}}` |
| **Evaluation** | `$mod` | modulo | `{qty:{$mod:[4,0]}}` |
| | `$regex` | regex | `{name:{$regex:/^A/}}` |
| | `$where` | JS expression | `{$where:"this.a > this.b"}` |
| **Array** | `$all` | contains **all** | `{tags:{$all:["ssl","security"]}}` |
| | `$size` | exact length n | `{grades:{$size:4}}` |
| | `$elemMatch` | multiple conditions **on the same element** | `{grades:{$elemMatch:{grade:"C",score:{$lt:40}}}}` |
| **Geospatial** | `$geoWithin`,`$geoIntersects`,`$near`,`$nearSphere` | geometry | — |

### 5.8 Array semantics (exam-critical)

| Goal | Query |
| :-- | :-- |
| **At least one** score `< 10` | `{"grades.score":{$lt:10}}` |
| **All** scores `< 10` (none ≥ 10) | `{"grades.score":{$not:{$gte:10}}}` |
| Two conditions on **same** array element | `{$elemMatch:{grade:"C",score:{$lt:40}}}` |
| Conditions may be on **different** elements | dot notation: `{"grades.grade":"C","grades.score":{$lt:40}}` |

> **Projection operators:** `$` (first matching element), `$elemMatch` (first match), `$slice` (limit array elements).

### 5.9 Update

```javascript
db.collection.update(
  { filter },
  { <updateOperator>: { field: value } },
  { multi: true|false,   // default FALSE → only first doc
    upsert: true|false } // insert if none matches
)
```
Modern: `updateOne(...)`, `updateMany(...)`; `save()` wraps insert/update.

> ⚠️ **`update()` changes only the FIRST match by default** → use `updateMany()` or `{multi:true}`.

| Category | Operator | Effect | Example |
| :-- | :-- | :-- | :-- |
| **Fields** | `$set` | set (create if missing) | `{$set:{status:"A"}}` |
| | `$unset` | remove field | `{$unset:{cuisine:""}}` |
| | `$setOnInsert` | set only on upsert-insert | `{$setOnInsert:{createdAt:new Date()}}` |
| | `$inc` | increment (negative = decrement) | `{$inc:{"grades.0.score":2}}` |
| | `$mul` | multiply | `{$mul:{price:1.1}}` |
| | `$min`,`$max` | update only if lower/higher | `{$min:{lowScore:10}}` |
| | `$rename` | rename field | `{$rename:{a:"b"}}` |
| | `$currentDate` | set to now | `{$currentDate:{lastUpdated:true}}` |
| **Arrays** | `$push` | append (duplicates ok) | `{$push:{arr:val}}` |
| | `$addToSet` | append **only if absent** | `{$addToSet:{tags:"nosql"}}` |
| | `$pop` | remove first (`-1`) / last (`1`) | `{$pop:{arr:-1}}` |
| | `$pull` | remove all matching | `{$pull:{arr:{$lt:5}}}` |
| | `$pullAll` | remove listed values | `{$pullAll:{scores:[0,5]}}` |
| | `$` (positional) | update first matching element | `{$set:{"grades.$.grade":"B"}}` |
| **Array modifiers** | `$each` | add many (with `$push`/`$addToSet`) | `{$push:{arr:{$each:[1,2]}}}` |
| | `$position` | insert index | `{$push:{arr:{$each:[1],$position:0}}}` |
| | `$slice` | limit array size after push | `{$push:{arr:{$each:[1],$slice:-5}}}` |
| | `$sort` | reorder array after push | `{$push:{arr:{$each:[...],$sort:{score:-1}}}}` |
| **Misc** | `$bit`, `$isolated` | bitwise / isolation | — |

### 5.10 Delete

```javascript
db.collection.remove({ filter }, { justOne: true }); // default false → deletes ALL matches
db.restaurants.deleteOne({ name: "Foo" });           // first match only
db.restaurants.deleteMany({ borough: "Bronx" });     // all matches
db.restaurants.deleteMany({});                        // empty collection
```

### 5.11 Atomicity & document growth

- Writes are **atomic at the level of a single document**; **no** write is atomic across documents/collections.
- **Embedded** → one atomic write; **Normalized** → multiple non-atomic writes.
- **MMAPv1 growth:** `$push`/adding fields can grow a document → reallocation on disk; if docs grow often, prefer **references**.

---

## 6. MongoDB Aggregation

### 6.1 Pipeline

`db.collection.aggregate([ stage1, stage2, ... ], { options })` → documents flow through stages, each transforming and passing results on.

```
input → $match → $project/$sort → $group → output (or $out/$merge)
```

### 6.2 Stage reference

| Stage | Role | Example |
| :-- | :-- | :-- |
| `$match` | Filter (like `find` query) | `{ $match:{status:"A"} }` |
| `$project` | Reshape / include / exclude / compute | `{ $project:{_id:0,name:1} }` |
| `$sort` | Sort (`1` asc, `-1` desc) | `{ $sort:{nb:-1} }` |
| `$limit` | First n | `{ $limit:5 }` |
| `$skip` | Skip n | `{ $skip:10 }` |
| `$unwind` | Array → 1 doc per element | `{ $unwind:"$grades" }` |
| `$group` | Group + aggregate | `{ $group:{_id:"$borough",total:{$sum:1}} }` |
| `$lookup` | Left outer join | `{ $lookup:{from:"...",localField:"...",foreignField:"...",as:"..."} }` |
| `$out` | Write output, **replaces** collection | `{ $out:"staten" }` |
| `$merge` | **Merge/update** into existing | `{ $merge:{into:"q2",on:"_id",whenMatched:"merge",whenNotMatched:"discard"} }` |
| `$count` | Count docs | `{ $count:"total" }` |
| `$addFields` | Add computed fields, keep rest | `{ $addFields:{total:{$add:["$a","$b"]}} }` |
| `$geoNear` | Docs near a point | — |

### 6.3 SQL ↔ aggregation mapping

| SQL | MongoDB |
| :-- | :-- |
| `WHERE` | `$match` **before** `$group` |
| `GROUP BY` | `$group` |
| `HAVING` | `$match` **after** `$group` |
| `ORDER BY` | `$sort` |
| `LIMIT` | `$limit` |
| `SELECT` | `$project` |
| `JOIN` | `$lookup` (+ `$unwind`) |
| `COUNT(*)` | `{ $group:{_id:null, n:{$sum:1}} }` |

**HAVING example:**

```javascript
db.restaurants.aggregate([
  { $group: { _id: "$cuisine", nb: { $sum: 1 } } },
  { $match: { nb: { $gt: 1000 } } }
]);
```

### 6.4 `$group` details

- `_id` = grouping key: `null` → whole collection; `"$field"` → one field; `{k1:"$f1",k2:"$f2"}` → multi-field.
- Field refs inside expressions **must** start with `$` (`"$amount"`).

### 6.5 `$unwind`

- Array of 4 elements → **4 documents**, one per element.
- **Always `$unwind` before grouping/averaging over array elements** ($avg can't reach inside nested arrays).

### 6.6 `$lookup`

```javascript
db.managers.aggregate([
  { $lookup: {
      from: "restaurants",
      localField: "res_id",
      foreignField: "restaurant_id",
      as: "Restaurant"
  } }
]);
```
> ⚠️ `as` is **always an array**, even with one match → follow with `$unwind:"$Restaurant"` to use joined fields as scalars.

### 6.7 `$out` vs `$merge`

| | `$out` | `$merge` |
| :-- | :-- | :-- |
| Behaviour | Creates **or fully replaces** target collection | **Incrementally** updates/inserts |
| Matching | — | `on:"_id"`, `whenMatched`, `whenNotMatched` |
| Use | Snapshot/copy output | Enrich an existing collection |

### 6.8 Aggregation expression operators

**Accumulators** (in `$group` / `$project`):

| Operator | Returns |
| :-- | :-- |
| `$sum` | Sum (`{$sum:1}` counts docs) |
| `$avg` | Average |
| `$min` / `$max` | Lowest / highest |
| `$first` / `$last` | First / last in group |
| `$push` | Array of **all** values (dupes) |
| `$addToSet` | Array of **unique** values |
| `$stdDevPop` / `$stdDevSamp` | Population / sample std-dev |

**Boolean:** `$and`, `$or`, `$not`.
**Comparison:** `$cmp`, `$eq`, `$gt`, `$gte`, `$lt`, `$lte`, `$ne`.

### 6.9 Reusable stages (variables)

```javascript
var filtrage = { $match: { name: /Staten Island/ } };
var decomp   = { $unwind: "$grades" };
var groupage = { $group: { _id: "$_id", "Score moyen": { $avg: "$grades.score" } } };
db.restaurants.aggregate([filtrage, decomp, groupage]);
```

---

## 7. Query Recipes & Patterns (all from TD/TP)

### 7.1 "Every element satisfies X" vs "at least one"

```javascript
// at least one score < 10
{ "grades.score": { $lt: 10 } }
// ALL scores < 10  →  no score ≥ 10
{ "grades.score": { $not: { $gte: 10 } } }
```

### 7.2 Regex variants (letters t, r, b in any order)

```javascript
// simplest: each letter present (order-free)
{ $and: [ { name: /t/i }, { name: /r/i }, { name: /b/i } ] }
// explicit permutations
{ $or: [ {name:/t.*b.*r/i}, {name:/t.*r.*b/i}, {name:/b.*r.*t/i},
         {name:/b.*t.*r/i}, {name:/r.*b.*t/i}, {name:/r.*t.*b/i} ] }
// single alternation
{ name: /(t.*b.*r)|(t.*r.*b)|(b.*r.*t)|(b.*t.*r)|(r.*b.*t)|(r.*t.*b)/i }
```

### 7.3 Exact-match on a nested array element (`$elemMatch`)

```javascript
db.restaurants.find({
  grades: { $elemMatch: { grade: "C", score: { $lt: 40 } } }
}, { "grades.grade": 1, "grades.score": 1, _id: 0 });
```

### 7.4 Add a computed field with a condition (zone by latitude)

```javascript
// declarative (3 passes)
db.tunisie.updateMany({}, { $set: { zone: "centre" } });
db.tunisie.updateMany({ lat: { $lt: 34 } }, { $set: { zone: "sud" } });
db.tunisie.updateMany({ lat: { $gte: 36 } }, { $set: { zone: "nord" } });

// imperative
db.tunisie.find().forEach(doc => {
  let z = 'centre';
  if (doc.lat > 36) z = 'nord';
  else if (doc.lat < 34) z = 'sud';
  db.tunisie.update({ _id: doc._id }, { $set: { zone: z } });
});
```

### 7.5 Average over a nested array (must unwind)

```javascript
db.etudiants.aggregate([
  { $unwind: "$matières" },
  { $match: { "matières.libellé": "POO" } },
  { $group: { _id: null, moyenne: { $avg: "$matières.examen" } } }
]);
```

### 7.6 Min/max per document (unwind → group)

```javascript
db.restaurants.aggregate([
  { $unwind: "$grades" },
  { $group: { _id: "$_id",
              "Score minimal": { $min: "$grades.score" },
              "Score maximal": { $max: "$grades.score" } } },
  { $sort: { "Score minimal": 1, "Score maximal": -1 } }
]);
```

### 7.7 Join then flatten then project

```javascript
db.enseignements.aggregate([
  { $match: { volume_semaine: { $gt: 3 } } },
  { $lookup: { from: "niveaux", localField: "id_niveau", foreignField: "_id", as: "niv" } },
  { $unwind: "$niv" },
  { $project: { _id: 0, année: "$niv.année", spécialité: "$niv.spécialité" } }
]);
```

### 7.8 Save result to a collection

```javascript
db.restaurants.aggregate([
  { $match: { "grades.score": { $not: { $gt: 6 } } } },
  { $project: { name: 1, restaurant_id: 1, "grades.score": 1 } },
  { $out: "q2" }
]);
```

### 7.9 Enrich an existing collection

```javascript
db.restaurants.aggregate([
  { $project: { address: 1 } },
  { $merge: { into: "q2", on: "_id",
              whenMatched: "merge", whenNotMatched: "discard" } }
]);
```

---

## 8. Solved Exercises (condensed)

### 8.1 TD3 Ex1 — normalized `niveaux` / `matières` / `enseignements`

| Task | Query |
| :-- | :-- |
| Insert DSI31 | `db.matières.insertOne({_id:"DSI31",type:"Cours intégré"}); db.niveaux.insertOne({_id:"N_DSI3",année:3,spécialité:"DSI"}); db.enseignements.insertOne({id_niveau:"N_DSI3",code_matière:"DSI31",volume_semaine:1.5})` |
| Levels with a subject > 3h/week | `$match volume_semaine>3` → `$lookup niveaux` → `$unwind` → `$group` → `$project` |
| 2nd-year specialties with subject starting `A` | `$lookup niveaux` → `$unwind` → `$match année:2` → `$lookup matières` → `$unwind` → `$match /^A/` → `$group` |
| Total weekly volume per level | `$group by id_niveau sum volume_semaine` → `$lookup niveaux` → `$unwind` → `$project` |

### 8.2 TD3 Ex2 — `etudiants` collection

| # | Task | Query |
| :-- | :-- | :-- |
| 2a | Add Anglais (14.25/13) | `updateOne({_id:...},{$push:{matières:{libellé:"Anglais",ds:14.25,examen:13}}})` |
| 2b | Add `absences:0` | `updateMany({},{$set:{absences:0}})` |
| 2c | Increment TI1 absences | `updateMany({"niveau.année":1,"niveau.spécialité":"TI"},{$inc:{absences:1}})` |
| 2d | Delete > 4 absences | `deleteMany({absences:{$gt:4}})` |
| 2e | Group=1 for names starting A | `updateMany({nom:/^A/},{$set:{groupe:1}})` |
| 2f | DSI3, group 1, name A | `find({"niveau.année":3,"niveau.spécialité":"DSI",groupe:1,nom:/^A/},{_id:0,nom:1,prénom:1})` |
| 2g | Exam grade < 10 | `find({"matières.examen":{$lt:10}},{...})` |
| 2h | No grade < 8 | `find({"matières.ds":{$not:{$lt:8}},"matières.examen":{$not:{$lt:8}}})` |
| 2i | No grade 10–14 in Algorithmique I | `matières:{$not:{$elemMatch:{libellé:"Algorithmique I",$or:[{ds:{$gte:10,$lte:14}},{examen:{$gte:10,$lte:14}}]}}}` |
| 2j | Count per group, desc | `$group by groupe sum 1` → `$sort {nb_etudiants:-1}` |
| 2k | Avg POO exam in SEM21 | `$match année 2/SEM/groupe1` → `$unwind matières` → `$match POO` → `$group _id:null avg examen` |

### 8.3 TD3 Ex3 — sales app (query-driven denormalization)

- **`comportement_clients`:** customer fields + `produits_achetes[]` (`numero_article`, `description`, `prix_unitaire`, `prix_facture`).
- **`comportement_representants`:** rep fields + `clients_traites[]` (client info + `dates_commandes[]`).
- Rationale: one document per access pattern → no joins on read.

### 8.4 TP Ex1 — `restaurants`

| # | Task | Query |
| :-- | :-- | :-- |
| 1 | Name contains a digit | `find({name:/[0-9]/},{name:1})` |
| 2 | No score > 6 | `find({"grades.score":{$not:{$gt:6}}},{name:1,restaurant_id:1,"grades.score":1})` |
| 3 | Min/max score per restaurant | `$unwind grades` → `$group min/max` → `$sort` |
| 4 | Save Q2 to `q2` | same + `$out:"q2"` |
| 5 | Add address to `q2` | `$lookup`→`$out` / `forEach` / `$merge` |

### 8.5 TP Ex2 — Tunisia weather (`meteo.tunisie`)

| # | Task | Query |
| :-- | :-- | :-- |
| 1 | Name contains "bir"/"Bir" | `find({name:/[bB]ir/},{name:1,_id:0})` |
| 2 | Add `zone` by latitude | 3 `updateMany` passes (centre/sud/nord) |
| 3 | Letters t, r, b | `$and` of 3 regexes (or permutations) |
| 4 | Wind speed > 15 | `find({"daily.wind_speed":{$gt:15}},...)` |
| 5 | All humidity < 47 | `find({"daily.humidity":{$not:{$gte:47}}},...)` |
| 6 | Avg temp & max wind Bizerte | `$match name` → `$unwind daily` → `$group avg temp.day, max wind_speed` |
| 7 | Hottest day | `$unwind daily` → `$sort {"daily.temp.day":-1}` → `$limit 1` |
| 8 | Bizerte on a date | `$unwind daily` → `$match name + "daily.dt":ISODate(...)` → `$project` |

> ⚠️ The source's **8th variant 3** is invalid as written (two sibling objects inside `$match`). Correct form:
> ```javascript
> { $match: { name: "Bizerte", $and: [
>     { "daily.dt": { $gte: new Date("2021-12-15") } },
>     { "daily.dt": { $lt: new Date("2021-12-16") } }
> ] } }
> ```

---

## 9. Numbers & Rapid Facts

| Fact | Value |
| :-- | :-- |
| `_id` ObjectId size | **12 bytes** |
| Max document size | **16 MB** |
| Max indexed field size | **1 MB** |
| `find()` shows before `it` | **20 docs** |
| CAP properties | **3**, choose **2** |
| NoSQL families | **4** |
| ACID / BASE letters | 4 / 3 |
| Rack vs between-rack bandwidth | 1–10 GB/s vs 100 MB/s |
| MongoDB license / language / year | AGPL / C++ / 2007 |

---

## 10. Exam Traps (one-line fixes)

1. **"NoSQL = No SQL"** → ❌ It's **Not Only SQL**.
2. **CA in a distributed cluster** → ❌ Impossible; P is unavoidable → **CP or AP** only.
3. **MongoDB is AP** → ❌ MongoDB is **CP**; Cassandra/DynamoDB are **AP**.
4. **ACID Consistency = CAP Consistency** → ❌ ACID = integrity constraints; CAP = all nodes see the same latest data.
5. **`update()` updates all matches** → ❌ Only the **first**; use `updateMany`/`{multi:true}`.
6. **`remove()` deletes one** → ❌ Deletes **all** matches by default (`justOne:false`).
7. **Mix include/exclude projections** → ❌ Forbidden except `_id:0`.
8. **`_id` can be an Array** → ❌ Any BSON type **except Array**.
9. **`size` means document size** → ❌ That's **16 MB**; `$size` is array length.
10. **Dot notation = same element** → ❌ It checks across the array; use **`$elemMatch`** for same element.
11. **`{field:{$lt:10}}` = all < 10** → ❌ Means **at least one**; all → **`{$not:{$gte:10}}`**.
12. **`$lookup` returns a scalar** → ❌ Always an **array**; `$unwind` after.
13. **`$out` merges** → ❌ It **replaces**; `$merge` merges.
14. **`$avg` works on nested arrays directly** → ❌ Must **`$unwind`** first.
15. **`$match` after `$group` = WHERE** → ❌ It's **HAVING**.
16. **Column DBs support ad-hoc queries** → ❌ Queries must be **pre-written**.
17. **Graph DBs shard easily** → ❌ **Sharding is hard** (cross-server traversals).
18. **Key-Value values are queryable** → ❌ **Opaque**; only by key.
19. **Embedding is always best** → ❌ Many-to-many/large hierarchies/growing docs → **references**.
20. **Multi-document writes atomic** → ❌ Atomicity is **single-document only**.

---

## 11. Questions & Answers

### A. Foundations

**Q1. What does NOSQL stand for, and why is the capitalization emphasized?**
**A.** **Not Only SQL** (not "No SQL"). Writing NOSQL avoids the false impression that SQL is forbidden.

**Q2. Who coined the term and when?**
**A.** **Carlo Strozzi in 1988** (lightweight DB without an SQL interface); revived at the **2011** San Francisco NOSQL Meetup.

**Q3. List the four main characteristics of NoSQL databases.**
**A.** (1) Schema-less, (2) horizontal scalability via sharding, (3) high availability/fault tolerance via replication, (4) BASE model.

**Q4. Distinguish vertical vs horizontal scaling, and say which NoSQL prefers.**
**A.** Vertical (scale up) = more CPU/RAM/disk on one node (finite, costly, single point of failure). Horizontal (scale out) = add commodity nodes to a cluster (near-unlimited, fault-tolerant). NoSQL prefers **horizontal**.

**Q5. Why can't Big Data simply scale up one server forever?**
**A.** Hardware ceilings, prohibitive cost, and a single point of failure — no fault tolerance.

**Q6. What is a distributed system?**
**A.** Software coordinating several computers that exchange messages over a network, use commodity/replaceable hardware, and spread data across data centers for volume + service continuity.

**Q7. Give the bandwidth tiers inside and across data centers.**
**A.** Rack level **1–10 GB/s**; between racks **100 MB/s**; between data centers the **Internet**.

**Q8. Distinguish "scaling of processing" from "scaling of data".**
**A.** Processing scaling spreads computation and chains remote executions (workflow/web services). Data scaling partitions data across servers and **pushes programs to the data** (MapReduce).

**Q9. Why push the program to the data rather than the reverse?**
**A.** Moving a small program is far cheaper than moving terabytes/petabytes of data over the network.

**Q10. What does "schema-less" mean in practice?**
**A.** Documents need no rigid predefined structure; fields can differ between records, so heterogeneous/evolving data is stored without a global schema migration.

### B. CAP / ACID / BASE

**Q11. State the CAP theorem.**
**A.** A distributed system can guarantee at most **two** of Consistency, Availability, Partition Tolerance; you must choose.

**Q12. Define C, A and P precisely.**
**A.** **C** = all nodes see exactly the same data at the same time. **A** = every request receives a response and data stays accessible despite node loss. **P** = the system keeps responding correctly despite a network cut.

**Q13. Why must a real distributed system be CP or AP, never CA?**
**A.** Network partitions are **unavoidable**, so P can't be dropped; CA only fits a single node.

**Q14. Which systems are CP vs AP?**
**A.** **CP:** MongoDB, HBase, Bigtable. **AP:** Cassandra, DynamoDB, Couchbase.

**Q15. Explain the synchronous (CP) replication scenario.**
**A.** Two nodes; a write to node 1 and a read from node 2 means the reader **waits** until the replica is updated → consistent but potentially blocked.

**Q16. Explain the asynchronous (AP) replication scenario.**
**A.** A write hits node 1; a reader on node 2 immediately gets the **stale old value** → available but temporarily inconsistent.

**Q17. In Example 3, what are the two choices during a partition?**
**A.** **Allow reads/writes on both** → inconsistent (choose A); or **disable writes** → consistent but unavailable (choose C, e.g. banking).

**Q18. Define ACID.**
**A.** **A**tomicity (all-or-nothing), **C**onsistency (constraints respected), **I**solation (changes visible only after validation), **D**urability (permanent after commit).

**Q19. Define BASE.**
**A.** **B**asically Available, **S**oft state (state can change without input), **E**ventual consistency (updates eventually reach all servers).

**Q20. What is the difference between ACID Consistency and CAP Consistency?**
**A.** ACID = transaction preserves integrity constraints (types, FKs, rules). CAP = all nodes return the same, most recent data simultaneously (linearizability).

**Q21. Contrast RDBMS and NoSQL on schema, scaling, and transactions.**
**A.** RDBMS: rigid schema, vertical scaling, ACID. NoSQL: flexible schema, horizontal scaling, BASE.

### C. Database families

**Q22. Name the four NoSQL families with one example each.**
**A.** Key-Value (**Redis**), Document (**MongoDB**), Column (**Cassandra/HBase**), Graph (**Neo4j**).

**Q23. Why is a Key-Value store bad for "filter users by age"?**
**A.** Values are **opaque**; you can only access data by its key, so secondary filtering must be done in the application.

**Q24. How do column stores save space on sparse data?**
**A.** They store only existing `(column,value)` pairs → **no NULL cells**, and columns vary per row.

**Q25. Which family should you avoid for ad-hoc queries, and why?**
**A.** **Column stores** — data/column families are designed around pre-written access patterns, no arbitrary queries.

**Q26. Why do graph DBs struggle with sharding?**
**A.** Traversals follow arbitrary edges across nodes → frequent cross-server hops → poor performance.

**Q27. What is the key advantage of document stores over relational joins?**
**A.** One key retrieves a whole nested hierarchy in a **single** operation instead of multiple joins.

**Q28. What query languages do graph DBs use?**
**A.** Tinkerpop, SPARQL, Cypher.

**Q29. Which family handles "one-to-many lists" (messages, posts, comments) best?**
**A.** **Column-oriented** stores (key-queried lists).

**Q30. Map the `Chien` example across all four models.**
**A.** KV = opaque blob under `Chien_12`; Document = JSON with nested barks/comments; Column = row of `(col,val)` pairs; Graph = node with edges to `Aboiement_59` and `Commentaire_83`.

### D. MongoDB architecture & modeling

**Q31. Give the SQL↔MongoDB terminology mapping.**
**A.** Table→**Collection**, Row→**Document**, Column→**Field**, Join→**Embedding/Reference**, composite PK→**single `_id`**.

**Q32. What is BSON?**
**A.** **Binary JSON** — the binary serialization stored on disk, supporting more types than JSON (ObjectId, Date, NumberLong, binary, nested docs/arrays).

**Q33. State all `_id` rules.**
**A.** Only mandatory field; primary key; any BSON type **except Array**; auto **ObjectId** (12 bytes) if omitted; gets a unique index automatically.

**Q34. List MongoDB's size and naming limits.**
**A.** Document **16 MB**; indexed field **1 MB**; field names can't start with `$`, contain `.`, or `null`.

**Q35. How are files > 16 MB stored?**
**A.** **GridFS** — splits them into equal-size chunks stored as separate documents.

**Q36. What are the field-order rules?**
**A.** Order is preserved except `_id` is always first and a `rename` update may reorder.

**Q37. References vs embedded — when to choose which?**
**A.** **References** for many-to-many, large hierarchies, duplication without read gain, or frequently growing docs. **Embedded** for 1-1 "contains", 1-many where children belong to the parent, and single-document atomicity.

**Q38. Why is schema design "query-driven" in MongoDB?**
**A.** You shape documents around the exact access patterns so reads are single-document (no joins) — e.g. TD3 Ex3 creates two denormalized collections.

**Q39. Model `Niveau`–`Matière` normalized.**
**A.** Three collections: `niveaux`, `matières`, and a junction `enseignements` holding `id_niveau`, `code_matière`, `coefficient`, `volume_semaine`. No duplication; needs `$lookup` for full info.

**Q40. Derive the relational schema from the student document.**
**A.** `Etudiant(#id_etudiant, nom, prénom, groupe, #id_niveau)`, `Niveau(#id_niveau, année, spécialité)`, `Matière(#id_matiere, libellé)`, `Note(#id_etudiant, #id_matiere, ds, examen)`.

### E. CRUD & querying

**Q41. Why is `{name:1, grades:0}` invalid?**
**A.** It mixes inclusion and exclusion; only excluding `_id` alongside inclusions is allowed.

**Q42. `update()` vs `remove()` default scope?**
**A.** `update()` → **first** match only; `remove()` → **all** matches.

**Q43. `$push` vs `$addToSet`?**
**A.** `$push` always appends (duplicates allowed); `$addToSet` adds only if absent.

**Q44. How do you find documents where ALL array scores are < 10?**
**A.** `{ "grades.score": { $not: { $gte: 10 } } }` — "no element ≥ 10".

**Q45. When must you use `$elemMatch`?**
**A.** When **multiple conditions must hold on the same array element** (e.g. grade "C" AND score < 40).

**Q46. Write: restaurants whose name contains a digit.**
**A.** `db.restaurants.find({ name: /[0-9]/ }, { name: 1 })`.

**Q47. Write: increment absences of TI1 students by 1.**
**A.** `db.etudiants.updateMany({"niveau.année":1,"niveau.spécialité":"TI"},{$inc:{absences:1}})`.

**Q48. Write: delete all students with more than 4 absences.**
**A.** `db.etudiants.deleteMany({ absences: { $gt: 4 } })`.

**Q49. Write: students with no exam grade below 10.**
**A.** `db.etudiants.find({"matières.examen":{$not:{$lt:10}}})` (per-element qualification as in TD3).

**Q50. What does the positional `$` operator do in an update?**
**A.** Updates the **first array element** matched by the query, e.g. `{$set:{"grades.$.grade":"B"}}`.

**Q51. Explain single-document atomicity and its modeling consequence.**
**A.** A write is atomic only within one document; embedded data gives one atomic write, while references need multiple non-atomic writes.

**Q52. What is the MMAPv1 growth issue?**
**A.** `$push`/new fields grow documents; exceeding allocated space forces disk reallocation → prefer references for frequently growing docs.

### F. Aggregation

**Q53. How does the aggregation pipeline work?**
**A.** `aggregate([stage1, stage2,...])` passes documents through stages, each transforming and forwarding them.

**Q54. Which `$match` position equals WHERE vs HAVING?**
**A.** Before `$group` = **WHERE**; after `$group` = **HAVING**.

**Q55. Why `$unwind` before `$avg` on an array field?**
**A.** `$avg` works on scalar values across documents, not inside a nested array; `$unwind` creates one document per array element.

**Q56. Write the total number of documents using `$group`.**
**A.** `db.c.aggregate([{ $group: { _id: null, Total: { $sum: 1 } } }])`.

**Q57. What does `$lookup` return, and what often follows it?**
**A.** A **left outer join** producing an **array** in `as`; follow with `$unwind` to flatten.

**Q58. `$out` vs `$merge`?**
**A.** `$out` creates/replaces a collection; `$merge` updates/inserts into an existing one with `on`/`whenMatched`/`whenNotMatched`.

**Q59. `$push` vs `$addToSet` inside `$group`?**
**A.** `$push` collects all values (dupes); `$addToSet` collects only unique values.

**Q60. Write: count restaurants per borough.**
**A.** `db.restaurants.aggregate([{ $group: { _id: "$borough", nb: { $sum: 1 } } }])`.

**Q61. Write: average exam grade of POO for SEM21.**
**A.** `db.etudiants.aggregate([{$match:{"niveau.année":2,"niveau.spécialité":"SEM",groupe:1}},{$unwind:"$matières"},{$match:{"matières.libellé":"POO"}},{$group:{_id:null,moyenne:{$avg:"$matières.examen"}}}])`.

**Q62. Write: hottest day and its city.**
**A.** `db.tunisie.aggregate([{$unwind:"$daily"},{$sort:{"daily.temp.day":-1}},{$limit:1},{$project:{name:1,"daily.temp.day":1,_id:0}}])`.

**Q63. Write: min and max score per restaurant, sorted.**
**A.** `db.restaurants.aggregate([{$unwind:"$grades"},{$group:{_id:"$_id",min:{$min:"$grades.score"},max:{$max:"$grades.score"}}},{$sort:{min:1,max:-1}}])`.

### G. Scenario / design questions

**Q64. A social network with deep friend relationships — which family and why?**
**A.** **Graph** (Neo4j): traversals over interconnected nodes are much faster than relational joins; languages like Cypher/SPARQL.

**Q65. A shopping-cart/session service needing ultra-fast key lookups — which family?**
**A.** **Key-Value** (Redis): trivial `(key,value)` model, very high read/write and horizontal scale.

**Q66. A product catalog with varying attributes — which family?**
**A.** **Document** (MongoDB): flexible schema, nested fields, queryable fields.

**Q67. Time-series / high-write logging with pre-known queries — which family?**
**A.** **Column** (Cassandra/HBase): fast writes, column families, pre-written access patterns.

**Q68. For a bank transfer during a partition, choose CP or AP? Justify.**
**A.** **CP**: stale replicas could let one account be overdrawn twice; disabling writes preserves consistency at the cost of temporary availability.

**Q69. Design a MongoDB model for a blog: posts + comments.**
**A.** **Embed** comments in each post (1-many where comments always shown with the post; single-document atomicity). Reference authors/users if reused across posts.

**Q70. Why did TD3 Ex3 create two collections instead of one normalized schema?**
**A.** Each collection matches a distinct read pattern (customer behavior vs rep behavior) so each query reads one document without joins — the essence of query-driven MongoDB modeling.

---

## 12. One-Page Recall Sheet

```
NOSQL = Not Only SQL | schema-less · scale-out · HA/replication · BASE
Scaling: up=1 node (RDBMS) · out=more nodes (NoSQL)
DC BW: rack 1–10 GB/s · between racks 100 MB/s · inter-DC internet
CAP: pick 2; P unavoidable → CP (Mongo,HBase) or AP (Cassandra,Dynamo)
ACID → strong/relational ; BASE → eventual/NoSQL
Families: KV(Redis) Doc(Mongo) Col(Cassandra) Graph(Neo4j)

Mongo: table=collection row=document col=field join=embed/ref
_id: mandatory, any type except Array, 12B ObjectId, unique index
Limits: doc 16MB → GridFS · indexed field 1MB · no $ . null in names
Model: embed (1-1, 1-many child-owned, atomic) ; ref (m:n, big hierarchy, growth)

find(q,proj) | proj: 1/0 never mixed except _id:0
regex /i /m ; dot notation ; $elemMatch = same element
all<X → {$not:{$gte:X}} ; any<X → {$lt:X}
update(): first only (multi:true / updateMany) ; remove(): all (justOne:true)
$set $unset $inc $mul $min $max $rename $currentDate
$push $addToSet $pop $pull $pullAll $each $position $slice $sort $
Atomicity = single document

aggregate([...]) ; WHERE=$match before group ; HAVING=$match after group
$group _id:null = whole coll ; $sum:1 counts
$unwind array→docs (before avg) ; $lookup → array (+unwind)
$out replaces · $merge upserts
accum: $sum $avg $min $max $first $last $push $addToSet
```
