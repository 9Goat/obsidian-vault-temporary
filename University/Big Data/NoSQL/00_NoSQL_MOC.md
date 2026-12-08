---
title: "NoSQL - Master MOC"
type: moc
scope: course
course: NoSQL
tags:
  - moc
  - course
  - exam-prep
  - nosql
---

# NoSQL - Master MOC

Master index for the **NoSQL & MongoDB** course (Fudan University lecture *Bases de données NOSQL* by Hmida HMIDA; ISET-Bizerte TD/TP material by H. HMIDA). Start from the module tables below, work through each chapter, then test yourself with the built-in active-recall quizzes.

## Syllabus

### Module 1 — NoSQL Foundations

| Chapter | Key Topics | Status |
| :--- | :--- | :--- |
| [[01_Introduction_to_NoSQL_and_Distributed_Systems\|01: Introduction to NoSQL & Distributed Systems]] | NOSQL definition, scalability (scale up/out), distributed systems, data centers, processing vs. data distribution | to-study |
| [[02_CAP_Theorem_BASE_and_RDBMS_Comparison\|02: CAP Theorem, BASE & RDBMS Comparison]] | RDBMS limits, ACID, CAP theorem, replication scenarios, BASE, RDBMS vs. NoSQL | to-study |
| [[03_Types_of_NoSQL_Databases\|03: Types of NoSQL Databases]] | Key-Value, Document, Column, Graph; CAP triangle positioning; relational→NoSQL mapping | to-study |

### Module 2 — MongoDB Architecture & Modeling

| Chapter | Key Topics | Status |
| :--- | :--- | :--- |
| [[04_MongoDB_Architecture_and_Data_Modeling\|04: MongoDB Architecture & Data Modeling]] | SQL↔Mongo terminology, BSON, `_id` rules, 16 MB/GridFS, References vs. Embedded, TD3 modeling | to-study |

### Module 3 — MongoDB CRUD & Querying

| Chapter | Key Topics | Status |
| :--- | :--- | :--- |
| [[05_MongoDB_CRUD_Operations_and_Query_Operators\|05: MongoDB CRUD & Query Operators]] | DB/collection commands, import, insert/find/update/delete, projections, regex, all operator cheat sheets, atomicity | to-study |

### Module 4 — MongoDB Aggregation

| Chapter | Key Topics | Status |
| :--- | :--- | :--- |
| [[06_MongoDB_Aggregation_Pipeline_and_Operators\|06: MongoDB Aggregation Pipeline & Operators]] | `$match`, `$project`, `$sort`, `$unwind`, `$group`, `$lookup`, `$out`/`$merge`, accumulators, HAVING equivalent | to-study |

### Module 5 — Exam Practice & Lab Solutions

| Chapter | Key Topics | Status |
| :--- | :--- | :--- |
| [[07_MongoDB_TD3_and_TP_Solved_Exercises\|07: TD3 & TP Solved Exercises]] | TD3 Ex1–Ex3, TP restaurants & Tunisie weather queries, all solutions hidden in collapsible callouts | to-study |

---

## Exam Checklist

- [ ] Define NOSQL (Not Only SQL) and list its four core characteristics.
- [ ] Distinguish vertical (scale up) vs. horizontal (scale out) scaling and explain why NOSQL prefers scale-out.
- [ ] State the CAP theorem and justify why distributed systems must choose **CP or AP** (never CA).
- [ ] Explain ACID vs. BASE and map each property.
- [ ] Reproduce the RDBMS vs. NoSQL comparison table from memory.
- [ ] Describe the four NOSQL families with one example and one use case each.
- [ ] Position MongoDB, Cassandra, HBase, Neo4j, Redis on the CAP triangle.
- [ ] Build a normalized vs. denormalized MongoDB model and justify the choice.
- [ ] Write `find`, projection, and every query operator (incl. `$elemMatch`) without notes.
- [ ] Write `update`/`updateMany` with `$set`, `$inc`, `$push`, `$addToSet`, `$pull`.
- [ ] Build a multi-stage `aggregate` pipeline (`$match → $unwind → $group → $sort`) and explain `$lookup`/`$out`/`$merge`.
- [ ] Solve a TD3-style modeling + query problem end-to-end.

---

## Key Definitions, Theorems & Formulas Index

| Item | Anchor / Note |
| :--- | :--- |
| NOSQL definition | [[01_Introduction_to_NoSQL_and_Distributed_Systems#^def-nosql]] |
| Vertical vs. horizontal scaling | [[01_Introduction_to_NoSQL_and_Distributed_Systems#^def-scaling]] |
| ACID properties | [[02_CAP_Theorem_BASE_and_RDBMS_Comparison#^def-acid]] |
| CAP theorem | [[02_CAP_Theorem_BASE_and_RDBMS_Comparison#^thm-cap]] |
| BASE properties | [[02_CAP_Theorem_BASE_and_RDBMS_Comparison#^def-base]] |
| Four NOSQL families | [[03_Types_of_NoSQL_Databases#^def-nosql-families]] |
| SQL ↔ MongoDB terminology | [[04_MongoDB_Architecture_and_Data_Modeling#^def-sql-mongo-terms]] |
| BSON | [[04_MongoDB_Architecture_and_Data_Modeling#^def-bson]] |
| References vs. Embedded model choice | [[04_MongoDB_Architecture_and_Data_Modeling#^def-modeling-choice]] |
| Single-document atomicity | [[05_MongoDB_CRUD_Operations_and_Query_Operators#^def-atomicity]] |
| Aggregation pipeline | [[06_MongoDB_Aggregation_Pipeline_and_Operators#^def-aggregation]] |

---

## Quick Operator Lookup

- **Query operators:** [[05_MongoDB_CRUD_Operations_and_Query_Operators#5.1 Query Operators (`$`)]]
- **Update operators:** [[05_MongoDB_CRUD_Operations_and_Query_Operators#6. Update: `update`, `updateOne`, `updateMany` & Update Operators]]
- **Aggregation stages:** [[06_MongoDB_Aggregation_Pipeline_and_Operators#2. Pipeline Stages Reference]]
- **Aggregation expression operators:** [[06_MongoDB_Aggregation_Pipeline_and_Operators#4. Aggregation Expression Operators Cheat Sheet]]
