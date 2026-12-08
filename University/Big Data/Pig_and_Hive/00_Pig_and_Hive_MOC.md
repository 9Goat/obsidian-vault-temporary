---
title: Pig and Hive - Master MOC
type: moc
scope: course
course: Pig and Hive
tags:
  - moc
  - course
  - exam-prep
  - pig-and-hive
---

# Pig and Hive - Master MOC

Master index for **Querying Data with Pig and Hive** (lecture *Interrogation des données avec Pig et Hive*, Hmida HMIDA, Fudan University / ISET-Bizerte, Big Data Management DSI3). The course is split into **architecture notes** (how the engines work), **language notes** (what you write) and **practice notes** (what you are asked to solve). For the MongoDB half of the exam, see [[00_NoSQL_MOC|NoSQL - Master MOC]].

## Syllabus

### Module 1 — Pig

| Chapter | Key Topics | Status |
| :--- | :--- | :--- |
| [[01_Pig_Architecture_and_Overview\|01: Pig Architecture & Overview]] | MapReduce limits, Yahoo! 2006, Pig Latin + Pig Engine, 5-stage compilation pipeline, `local`/`mapreduce` modes, Grunt/script/Java API | to-study |
| [[02_Pig_Data_Model_and_Language_Basics\|02: Pig Data Model & Language Basics]] | Scalar/complex types, relation, schema, field access (`.`, `#`, `$n`, `::`), statement anatomy, 3 script phases, operator table | to-study |
| [[03_Pig_Latin_Operators\|03: Pig Latin Operators]] | `LOAD`, `STORE`/`DUMP`/`SAMPLE`/`DESCRIBE`, `ORDER`/`LIMIT`/`DISTINCT`, `FILTER`, `FOREACH`, `GROUP`, aggregates, `JOIN`/`CROSS`, built-ins, debugging commands, employee/salary lab | to-study |

### Module 2 — Hive

| Chapter | Key Topics | Status |
| :--- | :--- | :--- |
| [[04_Hive_Architecture_and_Data_Model\|04: Hive Architecture & Data Model]] | Metastore/Derby, "not a database", Driver→Compiler→Execution Engine flow, DB/table/partition/bucket, required services | to-study |
| [[05_Hive_DDL_Data_Types_and_Loading\|05: Hive DDL, Data Types & Loading]] | Data types, `ROW FORMAT` directives, `LOAD DATA` (move vs. copy), external tables, SerDe, `ALTER`/`SHOW`/`DESCRIBE`, CLI/Beeline, HiveQL wordcount | to-study |
| [[06_HiveQL_DML_Queries_and_ACID_Transactions\|06: HiveQL DML, Queries & ACID]] | `INSERT INTO`/`OVERWRITE`, ACID prerequisites (ORC + bucketing + transactional), six config properties, `SELECT` grammar, joins, nested queries | to-study |

### Module 3 — Exam Practice

| Chapter | Key Topics | Status |
| :--- | :--- | :--- |
| [[07_Pig_and_Hive_TD2_and_TP_Exercises\|07: TD2 & TP Solved Exercises]] | Ex1 Twitter (Pig), Ex2/Ex3 Air Traffic (Pig + Hive Q1–Q7), Ex4 Outbrain weblogs (HiveQL Q1–Q7b), credit-loan and crime-data homework | to-study |

---

## Exam Checklist

- [ ] Explain the limits of plain MapReduce and how Pig answers them.
- [ ] Name the five Pig Engine stages in order and say what each outputs.
- [ ] Distinguish `pig -x local` from `pig -x mapreduce` (filesystem and job behaviour).
- [ ] Reproduce the Pig scalar/complex type tables and correct the source's bit-width errors.
- [ ] Explain relation = bag of tuples, schema, and the `.` / `#` / `$n` / `::` access operators.
- [ ] Write a Pig script that loads, filters, groups, counts, orders and limits — without notes.
- [ ] Say which Pig statement triggers the job and why the others do not.
- [ ] Explain why Hive is **not** a database, and what the metastore holds.
- [ ] Draw the Hive architecture flow (UI → Driver → Compiler → Metastore → Execution Engine → JobTracker → HDFS).
- [ ] Write `CREATE TABLE` / `CREATE EXTERNAL TABLE` with `ROW FORMAT`, `STORED AS`, `TBLPROPERTIES`.
- [ ] List the three ACID prerequisites and the six transaction config properties.
- [ ] Translate any `GROUP → FOREACH` aggregate into a Hive `GROUP BY` query and back.
- [ ] Solve a TD2-style query in both Pig Latin and HiveQL (e.g. percentage per group).
- [ ] Write the sessionization `NOT EXISTS` query and explain the 1 800 000 ms threshold.

---

## Command Index

Every command that appears in the four source documents, and where it is documented. Nothing is listed here that is not in a note.

### Pig Latin operators & functions → [[03_Pig_Latin_Operators|03]]

| Command | Purpose | Note section |
| :--- | :--- | :--- |
| `LOAD [LOCAL] 'path' [USING PigStorage(sep)] [AS (schema)]` | read a file into a relation | §1 |
| `STORE r INTO 'file' USING PigStorage(sep)` | write a relation to HDFS | §2 |
| `DUMP r` | compute and print | §2 |
| `SAMPLE r` | print a few random tuples | §2 |
| `DESCRIBE r` | print the schema | §2 / §2.1 |
| `ILLUSTRATE r \| -script s` | one sample row through every stage | §2.1 |
| `EXPLAIN r \| -script s [-out f] [-dot\|-xml]` | logical / physical / MapReduce plans | §2.1 |
| `ORDER r BY f [ASC\|DESC], ...` | sort | §3 |
| `LIMIT r N` | keep first N | §3 |
| `DISTINCT r` | remove duplicates | §3 |
| `FILTER r BY cond` (`< <= > >= !=`, `AND OR NOT`, `IS [NOT] NULL`) | row selection | §4 |
| `FOREACH r GENERATE e [AS f], ...` (incl. `..` range) | projection / computation | §5 |
| `GROUP r BY f` | group into `(group, bag)` | §6 |
| `FOREACH g GENERATE SUM/AVG/MIN/MAX/COUNT(bag.f)` | aggregates | §7 |
| `JOIN a BY k [LEFT\|RIGHT], b BY k` | join | §8 |
| `CROSS a, b` | Cartesian product | §8 |
| `FLATTEN`, `SIZE`, `DIFF` | bag functions | §9 |
| `SPLIT`, `UPPER`, `LOWER`, `SUBSTRING`, `STARTSWITH`, `ENDSWITH`, `TOKENIZE` | string functions | §9 |
| `ABS`, `FLOOR`, `CEIL` | math functions | §9 |
| `ADDDURATION`, `DAYSBETWEEN`, `GETDAY` | date functions | §9 |
| UDFs (Python, Java) | user-defined functions | §9 |
| `$0`, `r.f`, `r.f.e`, `r.f#k`, `a::f` | field access forms | [[02_Pig_Data_Model_and_Language_Basics#4. Field Access\|02 §4]] |

### Pig shell / launcher → [[01_Pig_Architecture_and_Overview|01]]

| Command | Purpose | Note section |
| :--- | :--- | :--- |
| `pig -x local` | local mode, no Hadoop | §5 |
| `pig -x mapreduce` | MapReduce mode, HDFS | §5 |
| `pig script.pig` | run a script file | §5.1 |
| `grunt>` | interactive shell | §5.2 |
| `exec script.pig`, `cat file` | grunt shell helpers | [[03_Pig_Latin_Operators#2.1 Debugging and inspection commands\|03 §2.1]] |
| `hadoop fs -cat path` | read job output | (TP lab) |

### Hive DDL → [[05_Hive_DDL_Data_Types_and_Loading|05]]

| Command | Purpose | Note section |
| :--- | :--- | :--- |
| `CREATE DATABASE db` / `USE db` | database lifecycle | §5.1 |
| `CREATE [EXTERNAL] TABLE t (...) ROW FORMAT ... STORED AS ... LOCATION ... TBLPROPERTIES (...)` | create a table | §1, §3, §5.2 |
| `ROW FORMAT DELIMITED FIELDS / COLLECTION ITEMS / MAP KEYS / LINES TERMINATED BY` | file parsing | §3 |
| `ROW FORMAT SERDE ... WITH SERDEPROPERTIES (...)` | custom SerDe (OpenCSVSerde) | §5.2 |
| `ALTER TABLE t ADD COLUMNS (...)` | add columns | §5.3 |
| `DROP TABLE t` | drop (metadata only if external) | §5.4 |
| `SHOW DATABASES / TABLES / PARTITIONS / TBLPROPERTIES / CREATE TABLE / INDEXES / COLUMNS / FUNCTIONS / transactions` | list objects | §5.5 |
| `DESCRIBE DATABASE / table / table.column` | describe an object | §5.5 |
| `LOAD DATA [LOCAL] INPATH 'p' [OVERWRITE] INTO TABLE t` | load files | §4 |

### HiveQL DML, SELECT, config & CLI → [[06_HiveQL_DML_Queries_and_ACID_Transactions|06]] and [[05_Hive_DDL_Data_Types_and_Loading|05]]

| Command | Purpose | Note section |
| :--- | :--- | :--- |
| `INSERT INTO t VALUES (...)` / `INSERT INTO t SELECT ...` | append rows | 06 §2 |
| `INSERT OVERWRITE TABLE t SELECT ...` | replace rows | 06 §2 |
| `INSERT OVERWRITE LOCAL DIRECTORY 'd' SELECT ...` | write result to a directory | 06 §8 |
| `UPDATE t SET c=v WHERE ...` | update (needs ACID table) | 06 §3 |
| `DELETE FROM t WHERE ...` | delete (needs ACID table) | 06 §3 |
| `MERGE`, `TRUNCATE TABLE` | listed DML/DDL | 06 §8 |
| `SELECT [ALL\|DISTINCT] ... FROM ... [WHERE] [GROUP BY] [HAVING] [ORDER BY] [LIMIT [off,] n]` | query grammar | 06 §6 |
| `JOIN ... ON (...)` | join | 06 §7.3 |
| nested `SELECT` in `FROM` (needs alias) | subquery | 06 §7.4 |
| `EXPLAIN <query>` | print the plan | 06 §8 |
| `SET hive.support.concurrency=true;` … (6 properties) | enable ACID | 06 §4 |
| `quit` / `exit`, `reset`, `set`, `set <k>=<v>`, `set -v`, `add FILE[S]/JAR[S]/ARCHIVE[S]`, `list ...`, `delete ...`, `! cmd`, `dfs cmd`, `<query>`, `source file` | Hive CLI / Beeline | 05 §6 |
| `service <name> start` | start MySQL / metastore / hiveserver2 | [[04_Hive_Architecture_and_Data_Model#7. Required Services for Hive\|04 §7]] |

---

## Key Definitions Index

| Item | Anchor |
| :--- | :--- |
| Apache Pig definition | [[01_Pig_Architecture_and_Overview#^def-pig]] |
| Pig's two modules | [[01_Pig_Architecture_and_Overview#^def-pig-modules]] |
| Execution modes (`local` / `mapreduce`) | [[01_Pig_Architecture_and_Overview#^def-pig-modes]] |
| Pig scalar types | [[02_Pig_Data_Model_and_Language_Basics#^def-pig-scalar]] |
| Pig complex types (map/tuple/bag) | [[02_Pig_Data_Model_and_Language_Basics#^def-pig-complex]] |
| Relation definition | [[02_Pig_Data_Model_and_Language_Basics#^def-relation]] |
| Relation schema | [[02_Pig_Data_Model_and_Language_Basics#^def-schema]] |
| Statement anatomy | [[02_Pig_Data_Model_and_Language_Basics#^def-pig-statement]] |
| The 3 phases of a Pig script | [[02_Pig_Data_Model_and_Language_Basics#^def-pig-script-phases]] |
| GROUP BY output shape | [[03_Pig_Latin_Operators#^def-groupby]] |
| Aggregates (`SUM/AVG/MIN/MAX/COUNT`) | [[03_Pig_Latin_Operators#^def-aggregates]] |
| Apache Hive definition | [[04_Hive_Architecture_and_Data_Model#^def-hive]] |
| Metastore / "not a database" | [[04_Hive_Architecture_and_Data_Model#^def-hive-metastore]] |
| Hive data model (DB/table/partition/bucket) | [[04_Hive_Architecture_and_Data_Model#^def-hive-datamodel]] |
| Hive data types | [[05_Hive_DDL_Data_Types_and_Loading#^def-hive-types]] |
| `ROW FORMAT` directives | [[05_Hive_DDL_Data_Types_and_Loading#^def-hive-fileformat]] |
| `LOAD DATA` (INPATH vs. LOCAL INPATH) | [[05_Hive_DDL_Data_Types_and_Loading#^def-hive-load]] |
| Hive DML overview | [[06_HiveQL_DML_Queries_and_ACID_Transactions#^def-hive-dml]] |
| Three ACID prerequisites | [[06_HiveQL_DML_Queries_and_ACID_Transactions#^thm-hive-acid]] |
| Transactional table anatomy | [[06_HiveQL_DML_Queries_and_ACID_Transactions#^def-hive-transactional-table]] |
| SELECT clause evaluation order | [[06_HiveQL_DML_Queries_and_ACID_Transactions#^thm-hive-select-order]] |

---

## Quick Lookup

- **Pig operators table:** [[02_Pig_Data_Model_and_Language_Basics#6. Operator Reference Table|Operator Reference]]
- **Pig field access rules:** [[02_Pig_Data_Model_and_Language_Basics#4. Field Access|Field Access]]
- **Pig `GROUP BY` shape:** [[03_Pig_Latin_Operators#6. GROUP BY|GROUP BY]]
- **Pig debugging commands:** [[03_Pig_Latin_Operators#2.1 Debugging and inspection commands|DESCRIBE / ILLUSTRATE / EXPLAIN]]
- **Hive architecture flow:** [[04_Hive_Architecture_and_Data_Model#5. Hive Architecture|Hive Architecture]]
- **Hive CLI/Beeline commands:** [[05_Hive_DDL_Data_Types_and_Loading#6. Hive CLI and Beeline Commands|CLI & Beeline]]
- **ACID enabling config:** [[06_HiveQL_DML_Queries_and_ACID_Transactions#4. Enabling Transactions|Enabling Transactions]]
- **Pig ↔ Hive translation patterns:** [[07_Pig_and_Hive_TD2_and_TP_Exercises#6. Cross-Cutting Patterns to Memorize|Cross-Cutting Patterns]]
