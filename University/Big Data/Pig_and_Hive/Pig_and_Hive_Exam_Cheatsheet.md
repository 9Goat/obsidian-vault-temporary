---
title: Pig and Hive - Complete Exam Cheatsheet & Q&A
type: cheatsheet
course: Pig and Hive
tags:
  - exam-prep
  - cheatsheet
  - pig-and-hive
  - pig
  - hive
  - hadoop
---

# Pig and Hive — Complete Exam Cheatsheet & Q&A

Comprehensive exam summary of **Querying Data with Pig and Hive** (*Interrogation des données avec Pig et Hive*, Hmida HMIDA, Fudan University / ISET-Bizerte, Big Data Management DSI3). Consolidates all lecture slides, TP labs (Pig & Hive), and TD2 exercises with corrections.

Related course notes: [[00_Pig_and_Hive_MOC|Master MOC]] | [[01_Pig_Architecture_and_Overview|01]] | [[02_Pig_Data_Model_and_Language_Basics|02]] | [[03_Pig_Latin_Operators|03]] | [[04_Hive_Architecture_and_Data_Model|04]] | [[05_Hive_DDL_Data_Types_and_Loading|05]] | [[06_HiveQL_DML_Queries_and_ACID_Transactions|06]] | [[07_Pig_and_Hive_TD2_and_TP_Exercises|07]]

---

## 1. Motivation: Why Pig & Hive Exist

Plain Hadoop MapReduce has major development friction:
- **Java MapReduce:** Requires too many lines of code for simple data processing.
- **Python Streaming:** Difficult to set up and maintain for complex multi-step pipelines.
- **SQL Background:** SQL is a widespread standard; Pig and Hive let organizations leverage existing SQL-literate engineers and codebases.

---

## 2. Apache Pig

### 2.1 Overview & Modules
- **Origin:** Created by **Yahoo! in 2006**; became an **Apache project in 2007** (`http://pig.apache.org`).
- **Goal:** Make Hadoop accessible to scientific non-computer-scientists (physicists, statisticians, mathematicians) without Java complexity.
- **Data & Storage:** Reads **structured and unstructured** data from many sources; stores results in **HDFS**. Can be embedded in other languages.
- **Two Modules:**
  - **Pig Latin:** High-level procedural **Data Flow Language**.
  - **Pig Engine:** Automatically parses, optimizes, and executes Pig Latin scripts as a **series of MapReduce jobs** on Hadoop.

### 2.2 Pig Compilation Architecture (5 Stages)
A `.pig` script goes through 5 sequential stages in the **Pig Engine** before running on the Hadoop cluster:
1. **Query Parser:** Checks syntax; verifies relations and fields exist.
2. **Semantic Checking:** Verifies data types and logical validity of operations.
3. **Logical Optimizer:** Reorders/simplifies operations (e.g., pushing `FILTER` earlier).
4. **Logical-to-Physical Translator:** Converts the logical plan into physical operators.
5. **Physical-to-MapReduce Translator:** Converts the physical plan into **MapReduce jobs** (`Map`, `Combine`, `Reduce`) launched on Hadoop.

### 2.3 Execution Modes & Tools

| Mode / Tool | Command / Syntax | Behavior & Details |
| :--- | :--- | :--- |
| **Local Mode** | `pig -x local [script.pig]` | Test mode on local machine; **no Hadoop/HDFS**; paths resolve on **local filesystem**. |
| **MapReduce Mode** | `pig -x mapreduce [script.pig]` | Runs MapReduce jobs in background; paths resolve on **HDFS**. |
| **Grunt** | `pig` | Interactive CLI accepting both **Pig Latin** and **HDFS commands** (`exec`, `cat`, etc.). |
| **Script File** | `pig idusers.pig` | Executes a `.pig` file non-interactively. |
| **Java API** | — | Embedded execution from Java applications. |

### 2.4 Pig Data Model

#### Scalar Data Types
- String constants use **single quotes** (`'abc'`); control characters must be escaped with `\`.

| Pig Type | Description | Java Interface / Class | Source Width Note |
| :--- | :--- | :--- | :--- |
| `int` | Signed integer | `java.lang.Integer` | Source says *4 bits* (actual: **4 bytes / 32 bits**) |
| `long` | Signed long integer | `java.lang.Long` | Source says *8 signed bits* (actual: **8 bytes / 64 bits**) |
| `float` | Single-precision real | `java.lang.Float` | Source says *5 bits* (actual: **4 bytes / 32 bits**) |
| `double` | Double-precision real | `java.lang.Double` | Source says *8 bits* (actual: **8 bytes / 64 bits**) |
| `chararray` | String / char array | `java.lang.String` | Variable length UTF-8 |
| `bytearray` | Raw byte array | `DataByteArray` (`byte[]`) | Default type when schema is omitted |

#### Complex Data Types

| Type | Syntax / Literal | Ordered? | Key Property |
| :--- | :--- | :--- | :--- |
| **Tuple** | `(field1, field2, ...)` | **Yes** | Ordered collection of fields; supports positional access (`$0`). |
| **Bag** | `{tuple1, tuple2, ...}` | **No** | Unordered collection of tuples; **no positional access syntax**. |
| **Map** | `[key1#val1, key2#val2]` | **No** | Key-value pairs; keys are `chararray`. |

#### Relations & Schemas (Schema-on-Read)
- **Relation:** A **bag of tuples** (`Relation → Bag → Tuples → Fields`).
- **Flexible Structure:** Tuples in the same relation do **not** need the same number of fields or the same type at the same column position.
- **Schema:** Declared as an n-tuple `(name1:type1, name2:type2, ...)`. Unlike RDBMS tables, `AS (...)` is a **declaration, not an enforced constraint**.

### 2.5 Field Access & Pig Latin Syntax

#### Field Access Operators
- **By name:** `nom`, `prix`
- **By position:** `$0` (1st field), `$1` (2nd field), ...
- **Ambiguous relation:** `relation.champ`
- **Tuple field element:** `relation.champ.element` (dot `.`) — e.g., `segments.P1.z1`
- **Map field value:** `relation.champ#key` (hash `#`) — e.g., `heros.infos#metier`
- **Post-JOIN disambiguation:** `relation::champ` (double colon `::`) — e.g., `airports::country`
- **Bag field:** **No direct element access syntax** (must use `FLATTEN` or aggregates).

#### Language Rules & 3 Script Phases
- **Comments:** `/* multi-line */` or `-- single-line`
- **Statements:** Every statement **must end with `;`** and produces a relation: `output = OPERATOR input ARGS;`
- **No variables, loops, or user-defined control-flow procedures.**
- **3 Phases of Every Pig Script:**
  1. **Load** data (`LOAD`)
  2. **Transform** relations (`FILTER`, `FOREACH`, `GROUP`, `JOIN`, `ORDER`, ...)
  3. **Output** results (`DUMP` or `STORE`) — **Lazy execution:** MapReduce jobs only start at `DUMP` or `STORE`!

### 2.6 Pig Latin Operators & Built-in Functions

| Operator | Syntax & Behavior | Key Example |
| :--- | :--- | :--- |
| `LOAD` | `LOAD [LOCAL] 'path' [USING PigStorage('sep')] [AS (schema)];` | `A = LOAD 'f.csv' USING PigStorage(',') AS (id:int, name:chararray);` |
| `STORE` | `STORE rel INTO 'path' [USING PigStorage('sep')];` (triggers MR job) | `STORE B INTO 'out' USING PigStorage(';');` |
| `DUMP` | `DUMP rel;` (triggers MR job & prints to screen) | `DUMP B;` |
| `SAMPLE` | `SAMPLE rel;` (displays random sample tuples) | `SAMPLE A;` |
| `DESCRIBE` | `DESCRIBE rel;` (prints schema; no MR job) | `DESCRIBE A;` |
| `ORDER` | `ORDER rel BY field [ASC\|DESC], ...;` (note: `ORDER ... BY`, not `ORDER BY ...`) | `S = ORDER A BY prix DESC;` |
| `LIMIT` | `LIMIT rel N;` (keeps first `N` tuples) | `Top3 = LIMIT S 3;` |
| `DISTINCT` | `DISTINCT rel;` (removes duplicate tuples) | `U = DISTINCT A;` |
| `FILTER` | `FILTER rel BY cond;` (`< <= > >= !=`, `AND OR NOT`, `IS [NOT] NULL`; **no `<>`**) | `F = FILTER A BY prix >= 100 AND prix <= 200;` |
| `FOREACH` | `FOREACH rel GENERATE expr [AS alias], ...;` (supports `field ..` range projection) | `P = FOREACH A GENERATE nom, prix*0.8 AS promo;` |
| `GROUP` | `GROUP rel BY field;` or `GROUP rel ALL;` → outputs `(group, rel_bag)` | `G = GROUP cmd BY client_id;` |
| **Aggregates** | `SUM`, `AVG`, `MIN`, `MAX`, `COUNT` applied to `bag.field` (or `COUNT(bag)`) | `R = FOREACH G GENERATE group, SUM(cmd.montant);` |
| `JOIN` | `JOIN r1 BY k1 [LEFT\|RIGHT], r2 BY k2;` (**inner join** by default) | `J = JOIN clients BY id LEFT, cmd BY cid;` |
| `CROSS` | `CROSS r1, r2;` (Cartesian product) | `C = CROSS A, B;` |

#### Nested `FOREACH` Block (Per-Group Filtering)
Use `{ ... }` inside `FOREACH` to filter a group's bag before aggregating:
```pig
nb_big_cmd = FOREACH cmd_client {
    big_cmd = FILTER commandes BY montant >= 500.0;
    GENERATE group, COUNT(big_cmd.numCmd) AS nb_cmd;
};
```

#### Built-in Functions
- **Bags:** `FLATTEN(bag)` (unnests bag into flat rows), `SIZE(bag)`, `DIFF(bag1, bag2)` (non-common elements)
- **Strings:** `TOKENIZE(str)` (splits string into bag of words), `SPLIT`, `UPPER`, `LOWER`, `SUBSTRING`, `STARTSWITH`, `ENDSWITH`
- **Math:** `ABS`, `FLOOR`, `CEIL`
- **Dates:** `ADDDURATION`, `DAYSBETWEEN`, `GETDAY`
- **UDFs:** Custom functions written in **Python**, **Java**, etc.

### 2.7 Debugging & Execution Plans
- **`DESCRIBE rel;`:** Prints schema (names and types).
- **`ILLUSTRATE rel | -script s.pig;`:** Runs on a tiny generated sample and shows **one row through every stage** (great for testing `FILTER` / `JOIN`).
- **`EXPLAIN rel | -script s.pig [-out file] [-dot|-xml];`:** Prints:
  1. **New Logical Plan** (`LOLoad`, `LOForEach`, `LOCogroup`, `LOSort`, `LOStore`)
  2. **Physical Plan** (`Load`, `New For Each`, `Local/Global Rearrange`, `Package`, `POSort`, `Store`)
  3. **MapReduce Plan** (Map, Combine, Reduce plans; e.g., `GROUP` + `ORDER BY` compiles to **3 MR jobs**: count+combiner → quantile sampling → global sort).
- **Graphviz Visual:** `EXPLAIN -script wc.pig -out wc.dot -dot` then `dot -Tpng -out wc.png wc.dot`.

#### Pig Wordcount Example
```pig
lines = LOAD './shakespeare.txt' AS (line: chararray);
words = FOREACH lines GENERATE FLATTEN(TOKENIZE(line)) AS word;
word_groups = GROUP words BY word;
word_count = FOREACH word_groups GENERATE COUNT(words) AS count, group;
ordered_word_count = ORDER word_count BY count DESC;
STORE ordered_word_count INTO './word_count_result';
```

---

## 3. Apache Hive

### 3.1 Overview & Characteristics
- **Origin:** Data Warehouse software originally created by **Facebook**.
- **Not a Database / Classic DW:**
  - Data stays in **HDFS**; Hive only maintains **metadata** (schemas, locations, partitions) in a relational **Metastore** (**Derby** by default; **MySQL** in lab).
  - Translates **HiveQL** (SQL-like) queries into **MapReduce** (or **Tez** / **Spark**) jobs.
- **Schema-on-Write (Table-First):** Must `CREATE TABLE` first, then `LOAD` data, then query.
- **Supported File Formats:** `TEXTFILE`, `SEQUENCE FILE`, `ORC`, `RCFILE` (Record Columnar File).
- **Execution Interfaces:** `hive` CLI / **Beeline**, `.hql` scripts, **Java API**, **ThriftServer** (RPC), **JDBC**.

### 3.2 Hive Architecture & Required Services

#### Query Execution Flow (9 Steps)
1. **UI → Driver:** `execute query`
2. **Driver → Compiler:** `getPlan`
3. **Compiler → Metastore:** `getMetadata`
4. **Metastore → Compiler:** `sendMetadata`
5. **Compiler → Driver:** `sendPlan`
6. **Driver → Execution Engine:** `executePlan`
   - *6.1 (DDL):* Execution Engine ↔ Metastore (`metadataOps for DDLs`)
   - *6.1–6.2 (MR):* Execution Engine → **JobTracker** (`executeJob` / `JobDone`), which dispatches Map/Reduce **TaskTrackers** (using **SerDe** to deserialize/serialize HDFS data via **NameNode** & **DataNodes**). *(Hadoop 2/YARN equivalents: JobTracker = ResourceManager, TaskTracker = NodeManager).*
   - *6.3:* Execution Engine ↔ NameNode (`DFS operations`)
7. **Driver → UI:** `fetchResults` (via **8. Execution Engine → Driver** `sendResults` and **9. DataNode → Execution Engine** `fetchResults`).

> **Key Rule:** The **Compiler** reads the Metastore to build plans; the **Execution Engine** touches it only for DDLs. The **Driver** never reads the Metastore directly.

#### Required Lab Services
Before launching `hive`:
1. `mysql`
2. `hive-metastore`
3. `hive-server2`
Start with: `service <service_name> start`

### 3.3 Hive Data Model (4 Levels)
1. **Databases:** Top-level namespace for tables, views, etc. (`DEFAULT` is the default DB).
2. **Tables:** Homogeneous data with an enforced schema.
3. **Partitions:** Organizes table storage into subdirectories by a **partitioning key** (e.g., `country=US/`).
4. **Buckets (Clusters):** **2nd level of partitioning** splitting a partition into a fixed number of files by **hashing a different column** from the partition key.

### 3.4 Hive Data Types

| Category | Hive Types | Pig Equivalent |
| :--- | :--- | :--- |
| **Integers** | `TINYINT` (1B), `SMALLINT` (2B), `INT` (4B), `BIGINT` (8B) | `int`, `long` |
| **Floats** | `FLOAT`, `DOUBLE` | `float`, `double` |
| **Boolean** | `BOOLEAN` (`TRUE` / `FALSE`) | *(no native boolean in slide)* |
| **Strings** | `STRING` (UTF8/other), `VARCHAR`, `CHAR` | `chararray` |
| **Time** | `TIMESTAMP` (seconds.nanoseconds since 01/01/1970 UTC), `DATE` | `datetime` |
| **Structured** | `ARRAY<type>` | **Bag** `{tuple(...)}` |
| | `STRUCT<f1:t1, f2:t2>` | **Tuple** `(f1, f2)` |
| | `MAP<key_type, val_type>` | **Map** `[k#v]` |

### 3.5 DDL: Tables, File Formats, SerDe & Loading

#### Table Creation & Format Directives
```sql
CREATE [EXTERNAL] TABLE table_name (col1 TYPE, col2 TYPE, ...)
ROW FORMAT DELIMITED
  FIELDS TERMINATED BY ','
  COLLECTION ITEMS TERMINATED BY '|'
  MAP KEYS TERMINATED BY ':'
  LINES TERMINATED BY '\n'
STORED AS TEXTFILE
LOCATION '/hdfs/path'
TBLPROPERTIES ("skip.header.line.count"="1");
```
- **OpenCSVSerde** (handles quoted CSV fields):
  ```sql
  ROW FORMAT SERDE 'org.apache.hadoop.hive.serde2.OpenCSVSerde'
  WITH SERDEPROPERTIES ("separatorChar" = ",", "quoteChar" = "\"")
  ```
- **Managed vs. External Tables:**
  - **Managed (Internal):** `LOAD DATA INPATH` **moves** the HDFS file into `/user/hive/warehouse/`; `DROP TABLE` deletes **both metadata and data**.
  - **External (`CREATE EXTERNAL TABLE`):** Leaves data in place at `LOCATION`; `DROP TABLE` deletes **metadata only** (HDFS files remain).
- **Integrity Constraints:** Base Hive DDL has **no enforced constraints**; `PRIMARY KEY` / `FOREIGN KEY` added in **Hive 2**, `UNIQUE` / `NOT NULL` / `CHECK` added in **Hive 3** (declared, not enforced like an RDBMS).

#### Other DDL Commands
- **Databases:** `CREATE DATABASE db;`, `USE db;`
- **Alter / Drop / Truncate:** `ALTER TABLE t ADD COLUMNS (c1 STRING, c2 DATE);`, `DROP TABLE t;`, `TRUNCATE TABLE t;`
- **Inspect:** `SHOW DATABASES | TABLES | PARTITIONS t | TBLPROPERTIES t | CREATE TABLE t | INDEXES ON t | COLUMNS IN t | FUNCTIONS | TRANSACTIONS;` and `DESCRIBE [DATABASE] name;` / `DESCRIBE t.col;`

#### Loading Data
- `LOAD DATA INPATH '/hdfs/path/file.csv' [OVERWRITE] INTO TABLE t;` → **Moves** file from HDFS into Hive warehouse.
- `LOAD DATA LOCAL INPATH 'local_file.csv' [OVERWRITE] INTO TABLE t;` → **Copies** file from local Linux disk into HDFS.
- With `OVERWRITE`: replaces existing data; without it: **appends**.

### 3.6 HiveQL DML & ACID Transactions

#### INSERT Forms (Generates a MapReduce job!)
- `INSERT INTO t VALUES (1, 'Lundi'), (2, 'Mardi');` (appends literals)
- `INSERT INTO TABLE t_copy SELECT * FROM t;` (appends query result)
- `INSERT OVERWRITE TABLE t_copy SELECT * FROM t;` (replaces table contents)
- `INSERT OVERWRITE [LOCAL] DIRECTORY '/tmp/out' SELECT ...;` (saves query result to local disk or HDFS)

#### UPDATE, DELETE & MERGE — 3 Mandatory ACID Prerequisites
Plain `TEXTFILE` tables **fail** on `UPDATE` and `DELETE`. All **3 conditions** must hold:
1. Table uses **ORC format** (`STORED AS ORC`).
2. Table supports **bucketing** (`CLUSTERED BY (col) INTO N BUCKETS`).
3. **ACID transactions enabled** globally AND per-table (`TBLPROPERTIES ('transactional'='true')`).

#### 6 Configuration Properties to Enable ACID (`hive-site.xml` or `SET` in shell)
```sql
SET hive.support.concurrency=true;
SET hive.txn.manager=org.apache.hadoop.hive.ql.lockmgr.DbTxnManager;
SET hive.enforce.bucketing=true;
SET hive.exec.dynamic.partition.mode=nostrict;
SET hive.compactor.initiator.on=true;
SET hive.compactor.worker.threads=1;
```

#### Complete Transactional Table Example
```sql
CREATE TABLE employee_trans (id INT, name STRING, age INT, gender STRING)
CLUSTERED BY (gender) INTO 2 BUCKETS
STORED AS ORC
TBLPROPERTIES ('transactional'='true');

UPDATE employee_trans SET age = 45 WHERE id = 3;
DELETE FROM employee_trans WHERE id = 4;
```

### 3.7 HiveQL `SELECT` & Wordcount

#### Query Grammar & Logical Evaluation Order
```sql
SELECT [ALL | DISTINCT] select_expr, ...
FROM table_reference
[WHERE where_condition]
[GROUP BY col_list]
[HAVING having_condition]
[ORDER BY col_list]
[LIMIT [offset,] rows]
```
- **Logical Execution Order:** `FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT`
- **Consequences:**
  - `WHERE` filters **rows before grouping** (cannot use aggregates like `COUNT(*)`).
  - `HAVING` filters **groups after grouping**.
  - Every non-aggregated column in `SELECT` **must** appear in `GROUP BY`.
  - Subqueries in `FROM` **must have an alias**: `FROM (SELECT ...) q1`.
  - `LIMIT 5, 10` skips 5 rows, returns 10.

#### HiveQL Wordcount Example
```sql
CREATE EXTERNAL TABLE lines (line STRING);
LOAD DATA INPATH '/user/uti/shakespeare.txt' OVERWRITE INTO TABLE lines;
CREATE TABLE words AS SELECT explode(split(line, ' ')) AS word FROM lines;
CREATE TABLE word_counts AS
SELECT word, count(1) AS nb FROM words GROUP BY word ORDER BY nb DESC;
```
*(Output written to `/user/hive/warehouse/word_counts/000000_0`)*

### 3.8 Hive CLI & Beeline Commands

| Command | Action |
| :--- | :--- |
| `quit` / `exit` | Exit interactive shell |
| `reset` | Reset config to defaults |
| `set <k>=<v>` | Set config variable (**no error shown if misspelled!**) |
| `set` / `set -v` | Print overridden vars / print **all** Hadoop & Hive vars |
| `add/list/delete FILE[S] \| JAR[S] \| ARCHIVE[S] <path>` | Manage resources in distributed cache |
| `! <cmd>` / `dfs <cmd>` | Run OS shell command / HDFS command from Hive shell |
| `source <filepath>` | Execute a `.hql` script file inside CLI |
| `EXPLAIN <query>` | Print logical/physical/MR execution plan |

---

## 4. Pig vs. Hive Comparison & Translation Patterns

### 4.1 Pig vs. Hive Side-by-Side

| Dimension | Apache Pig | Apache Hive |
| :--- | :--- | :--- |
| **Creator** | Yahoo! (2006) | Facebook |
| **Language** | **Pig Latin** (procedural data-flow) | **HiveQL** (declarative SQL-like) |
| **Schema** | **Schema-on-read** (optional, declared in `LOAD`) | **Schema-on-write** (table-first, stored in Metastore) |
| **Metadata** | None (no catalog) | **Metastore** (Derby / MySQL) |
| **Grouping Model** | Groups into **bags** `(group, bag)` | Groups into **rows** (`GROUP BY` + `SELECT` aggregates) |
| **Unnesting** | `FLATTEN(TOKENIZE(line))` | `explode(split(line, ' '))` |
| **Join Disambiguation** | `relation::field` | `table_alias.field` |
| **Result Output** | `DUMP` (screen) / `STORE` (HDFS) | `SELECT` (screen) / `INSERT OVERWRITE [LOCAL] DIRECTORY` |
| **ACID Updates/Deletes** | Not supported (append/overwrite only) | Supported (ORC + Bucketing + `transactional=true`) |

### 4.2 Cross-Cutting Translation Idioms

| Task | Pig Latin Idiom | HiveQL Idiom |
| :--- | :--- | :--- |
| **Top-N per group count** | `LIMIT (ORDER (FOREACH (GROUP r BY k) GENERATE group, COUNT(r) AS nb) BY nb DESC) N` | `SELECT k, COUNT(*) nb FROM t GROUP BY k ORDER BY nb DESC LIMIT N;` |
| **Conditional count per group** | `FOREACH (GROUP r BY k) { x = FILTER r BY cond; GENERATE group, COUNT(x); }` | `SELECT k, SUM(IF(cond, 1, 0)) FROM t GROUP BY k;` |
| **Percentage of total** | `CROSS` grouped counts with `GROUP ... ALL` total | `CROSS JOIN (SELECT COUNT(*) AS cnt FROM t) total` (include `total.cnt` in `GROUP BY`) |
| **Edge list → in/out counts** | 2 `GROUP`s (by origin, by dest) or `UNION` | `UNION ALL` two projections with `1 as in, 0 as out` flags, then `SUM` |
| **2-hop graph (no loops)** | Rename copies → self-`JOIN` → `FILTER u1 != u3` → `DISTINCT` | Self-`JOIN` → `WHERE a != c` → `SELECT DISTINCT` |
| **Sessionization (gap > 30m)** | `FILTER` + self-join | `WHERE NOT EXISTS (SELECT 1 FROM t p2 WHERE p2.u=p1.u AND p2.ts < p1.ts AND p1.ts - p2.ts <= 1800000)` |

---

## 5. Exam Traps & Common Pitfalls

- **Pig `local` vs `mapreduce` paths:** `pig -x local` reads **local disk**; `pig -x mapreduce` reads **HDFS**.
- **Pig scalar bit-width typo:** Course slides say 4/8/5/8 *bits* — real Java sizes are **32/64/32/64 bits** (4/8/4/8 bytes).
- **Bag has no position:** You **cannot** index a bag by `$0`; only tuples are ordered.
- **`.`, `#`, `::` in Pig:** `.` = tuple field, `#` = map key, `::` = post-`JOIN` relation disambiguation.
- **Pig `GROUP BY` bag name:** After `G = GROUP A BY k;`, the bag is named **`A`** (input relation), **not `G`**. Use `COUNT(A)`, never `COUNT(*)`.
- **Pig `!=` and `NULL`:** Use `!=` (no `<>`). Test `IS NOT NULL` explicitly (`x != 3` is false/unknown for NULL).
- **Hive is NOT a database:** Data lives in **HDFS**; Metastore only stores metadata.
- **Hive `LOAD DATA INPATH` moves files:** Unlike `LOCAL INPATH` (copies), HDFS `INPATH` **moves** the file unless the table is `EXTERNAL`.
- **Hive `DROP TABLE`:** Deletes data + metadata on **managed** tables; deletes **metadata only** on **external** tables.
- **Hive `UPDATE`/`DELETE` failure:** Fails unless **ORC + Bucketing + `transactional=true` + 6 ACID config properties** are all set.
- **Hive integer division:** `SUM(IF(...)) / COUNT(*)` can truncate to 0; multiply by `1.0` or `100.0` or `CAST(... AS DOUBLE)`.
- **Hive `GROUP BY` & Subquery aliases:** All non-aggregated `SELECT` columns must be in `GROUP BY` (including `total.cnt` after `CROSS JOIN`); `FROM (SELECT ...)` **must** have an alias (`q1`).
- **Time units & CSV headers:** Outbrain sessionization 30 min = **1,800,000 ms** (not 1800 or 30). Use `TBLPROPERTIES ("skip.header.line.count"="1")` to skip CSV headers.

---

## 6. TD2 & TP Solved Exercises Quick Reference

### 6.1 TD2 Ex 1 — Twitter Followers (`tw.txt`: `user_id \t follower_id`) (Pig)
- **Q1 (Clean, Follower Count ≥ 3, Following Count):**
  - Load with `PigStorage('\t')`, filter `IS NOT NULL` on both fields.
  - Followers per user: `GROUP B BY user_id` → `COUNT(B)` → `ORDER DESC` → `FILTER nb_followers >= 3`.
  - Users followed: `GROUP B BY follower_id` → `COUNT(B)`.
- **Q2 (2-Level Relations, No Loops, No Duplicates):**
  - Rename `B1(u1, u2)` and `B2(u2_bis, u3)` → `JOIN B1 BY u2, B2 BY u2_bis` → `GENERATE u1, u3` → `FILTER u1 != u3` → `DISTINCT`.

### 6.2 TD2 Ex 2 & 3 — US Air Traffic (`vols`, `airports`) (Pig & Hive)
1. **Flight time > 7h (420 min):**
   - Pig: `DISTINCT (FOREACH (FILTER vols BY AirTime > 420) GENERATE Origin, Dest)`
   - Hive: `SELECT DISTINCT Origin, Dest FROM vols WHERE AirTime > 420;`
2. **Destination countries of weather-delayed flights:**
   - Pig: `FILTER vols BY WeatherDelay > 0` → `JOIN ... BY Dest, airports BY iata` → `GENERATE airports::country` → `DISTINCT`
   - Hive: `SELECT DISTINCT a.country FROM vols v JOIN airports a ON v.Dest = a.iata WHERE v.WeatherDelay > 0;`
3. **Top cancellation cause:**
   - Pig: `FILTER vols BY Cancelled == 1` → `GROUP ... BY CancellationCode` → `COUNT` → `LIMIT (ORDER ... DESC) 1`
   - Hive: `SELECT CancellationCode, COUNT(*) nb FROM vols WHERE Cancelled = 1 GROUP BY CancellationCode ORDER BY nb DESC LIMIT 1;`
4. **Top 20 airports + daily/monthly in & out counts (Hive):**
   - `UNION ALL` `Origin` and `Dest` with `1`/`0` flags (`entrant`, `sortant`), then `GROUP BY` and `SUM`.
5. **Proportion of delayed flights (> 15 min) (Hive):**
   - `SELECT SUM(IF(ArrDelay > 15 OR DepDelay > 15, 1, 0)) / COUNT(*) FROM vols;`
6. **Percentage of delayed flights per carrier (Hive):**
   - Add `GROUP BY UniqueCarrier` and `* 100`.
7. **Most used routes (Hive):**
   - `SELECT Origin, Dest, COUNT(*) nb FROM vols GROUP BY Origin, Dest ORDER BY nb DESC;`

### 6.3 TD2 Ex 4 — Outbrain Weblogs (`page_views.csv`) (HiveQL)
- **Q1–Q2:** `CREATE TABLE page_views (...) ROW FORMAT DELIMITED FIELDS TERMINATED BY ',' STORED AS TEXTFILE TBLPROPERTIES ("skip.header.line.count"="1");` then `LOAD DATA LOCAL INPATH 'page_views.csv' INTO TABLE page_views;`.
- **Q3–Q4 (Simultaneous users):** `GROUP BY timestamp HAVING COUNT(DISTINCT uuid) > 1` (or `>= 3`). *Must use `DISTINCT uuid`!*
- **Q5 (% per traffic_source):** `CROSS JOIN (SELECT COUNT(*) AS cnt FROM page_views) total` and `GROUP BY traffic_source, total.cnt`.
- **Q6 (Users from all 3 sources):** `GROUP BY uuid HAVING COUNT(DISTINCT traffic_source) = 3`.
- **Q7 (30-min sessions per platform):** `CREATE TEMPORARY TABLE sessions AS` using `NOT EXISTS` with `(p1.timestamp - p2.timestamp) <= 1800000`, then `SELECT platform, COUNT(*) FROM sessions GROUP BY platform;`.

### 6.4 TP Homework (Credit Loans in Pig & Crime Data in Hive)
- **Credit Loans (Pig):** Use `GROUP unpaid ALL` for global `SUM`/`AVG`; `CROSS` with total for global %; nested `FOREACH (GROUP loans BY loan_intent) { ... }` for per-group repaid/unpaid %.
- **Crime Data (`CrimeData_200K.csv`, Hive):** Declare `dispatch_date_time` as `STRING` (or `TIMESTAMP`) so `month(dispatch_date_time)` works; use `TBLPROPERTIES ("skip.header.line.count"="1")`; `COUNT(DISTINCT dc_dist)` for district count.

---

## 7. Exam Questions & Answers (Full Preparation)

### A. Architecture & Concepts

**Q1. Why were Pig and Hive created if Hadoop already had MapReduce?**
- **A:** Writing MapReduce in Java requires too many lines of code, and Python Streaming is hard to configure for complex pipelines. Pig (Yahoo!, 2006) provides a high-level data-flow scripting language for non-CS scientists, while Hive (Facebook) provides a SQL-like warehouse layer so organizations can reuse SQL skills and existing code.

**Q2. List the 5 stages of the Pig Engine in exact order. What is the final output?**
- **A:** (1) **Query Parser** → (2) **Semantic Checking** → (3) **Logical Optimizer** → (4) **Logical-to-Physical Translator** → (5) **Physical-to-MapReduce Translator**. The final output is a series of **MapReduce jobs** launched on the Hadoop cluster.

**Q3. What is the difference between `pig -x local` and `pig -x mapreduce`?**
- **A:** `pig -x local` runs on the local machine without Hadoop/HDFS and resolves file paths on the **local filesystem**. `pig -x mapreduce` runs MapReduce jobs on Hadoop and resolves paths on **HDFS**.

**Q4. "Hive is a relational database." True or false? Explain.**
- **A:** **False.** Hive is a data warehouse system that maintains **metadata** (in a relational **Metastore**, Derby by default) describing data that remains stored in **HDFS**. It translates HiveQL queries into MapReduce, Tez, or Spark jobs.

**Q5. Walk through Hive's query execution flow from UI to HDFS and back.**
- **A:** **UI → Driver** (`execute query`) → **Compiler** (`getPlan`) → **Metastore** (`getMetadata`/`sendMetadata`) → **Compiler → Driver** (`sendPlan`) → **Execution Engine** (`executePlan`) → **JobTracker** (`executeJob` → Map/Reduce **TaskTrackers** using SerDe on **HDFS NameNode/DataNodes**) → **Execution Engine → Driver** (`sendResults`) → **UI** (`fetchResults`).

**Q6. Which two Hive components interact with the Metastore, and when?**
- **A:** The **Compiler** reads metadata during query planning (`getMetadata`/`sendMetadata`), and the **Execution Engine** updates metadata during DDL operations (`metadataOps for DDLs`). The Driver never talks to the Metastore directly.

**Q7. Which 3 services must be running before starting the `hive` shell in the lab?**
- **A:** `mysql`, `hive-metastore`, and `hive-server2` (started via `service <name> start`).

**Q8. Distinguish between Hive Partitioning and Bucketing.**
- **A:** **Partitioning** splits a table into subdirectories based on the values of a **partitioning key** (e.g., `country=US/`). **Bucketing (clustering)** is a **2nd level** of partitioning that splits each partition into a fixed number of files by **hashing a different column**.

---

### B. Data Models, Types & Syntax

**Q9. What is a Pig relation, and how does its schema differ from an RDBMS table?**
- **A:** A Pig relation is a **bag of tuples**. Unlike an RDBMS table, Pig uses **schema-on-read**: tuples do not need to have the same number of fields or the same data types in the same column position. `AS (...)` is just a declaration.

**Q10. Why is there no syntax for accessing elements of a Pig Bag by position?**
- **A:** Because a **bag is unordered** (the notion of position does not exist). Only **tuples** are ordered and support positional access (`$0`, `$1`). To access elements inside a bag, you must `FLATTEN` it or pass it to an aggregate.

**Q11. Identify what each Pig operator accesses: `.`, `#`, `$0`, `::`.**
- **A:** `.` accesses a field inside a **tuple** (`segments.P1.z1`); `#` accesses a value by key inside a **map** (`heros.infos#metier`); `$0` accesses the 1st field by **position**; `::` **disambiguates** a field's source relation after a `JOIN` (`airports::country`).

**Q12. Map Pig's scalar types to their Java classes and state the slide's bit-width error.**
- **A:** `int` (`Integer`), `long` (`Long`), `float` (`Float`), `double` (`Double`), `chararray` (`String`), `bytearray` (`DataByteArray`). The slide erroneously lists widths as 4/8/5/8 *bits*; actual Java widths are **32/64/32/64 bits** (4/8/4/8 bytes).

**Q13. Compare Pig's complex types to Hive's structured types.**
- **A:** Pig **Tuple** `(...)` ↔ Hive `STRUCT<...>`; Pig **Bag** `{...}` ↔ Hive `ARRAY<...>`; Pig **Map** `[k#v]` ↔ Hive `MAP<k, v>`.

**Q14. What are Hive's 4 integer types and their byte sizes?**
- **A:** `TINYINT` (1 byte), `SMALLINT` (2 bytes), `INT` (4 bytes), `BIGINT` (8 bytes).

**Q15. Which Pig statements trigger MapReduce execution, and which do not?**
- **A:** **Trigger execution:** `DUMP` and `STORE` (lazy evaluation waits until one of these). **Do not run full job:** `LOAD`, `FILTER`, `FOREACH`, `GROUP`, `DESCRIBE`, `EXPLAIN`, `ILLUSTRATE`, `SAMPLE`.

---

### C. Hive DDL, Loading & ACID Transactions

**Q16. What is the difference between `LOAD DATA INPATH` and `LOAD DATA LOCAL INPATH`?**
- **A:** `INPATH` loads from **HDFS** and **moves** the file into Hive's warehouse directory. `LOCAL INPATH` loads from the **local Linux disk** and **copies** the file into HDFS. Adding `OVERWRITE` replaces existing table data instead of appending.

**Q17. Compare Managed (Internal) vs. External tables in Hive.**
- **A:** On a **managed** table, `LOAD` moves the data into `/user/hive/warehouse/` and `DROP TABLE` deletes **both metadata and data**. On an **external** table (`CREATE EXTERNAL TABLE ... LOCATION`), data stays in its original HDFS path and `DROP TABLE` deletes **metadata only**.

**Q18. How do you ignore the header row of a CSV file in Hive?**
- **A:** Add `TBLPROPERTIES ("skip.header.line.count"="1")` to the `CREATE TABLE` statement.

**Q19. When are integrity constraints (`PK`, `FK`, `UNIQUE`, `NOT NULL`, `CHECK`) supported in Hive?**
- **A:** `PRIMARY KEY` and `FOREIGN KEY` since **Hive 2**; `UNIQUE`, `NOT NULL`, and `CHECK` since **Hive 3**. However, they are metadata declarations and are not enforced like in an RDBMS.

**Q20. Why does `UPDATE table SET ...` fail on a standard Hive table, and what are the 3 prerequisites to make it work?**
- **A:** Standard `TEXTFILE` tables are immutable in HDFS. `UPDATE` and `DELETE` require: (1) **ORC** file format (`STORED AS ORC`), (2) **Bucketing** (`CLUSTERED BY ... INTO N BUCKETS`), and (3) **ACID transactions enabled** globally (6 config properties) and per-table (`TBLPROPERTIES ('transactional'='true')`).

**Q21. Name the 6 configuration properties required to enable Hive ACID transactions.**
- **A:** `hive.support.concurrency=true`, `hive.txn.manager=org.apache.hadoop.hive.ql.lockmgr.DbTxnManager`, `hive.enforce.bucketing=true`, `hive.exec.dynamic.partition.mode=nostrict`, `hive.compactor.initiator.on=true`, `hive.compactor.worker.threads=1`.

---

### D. HiveQL `SELECT` & Pig Latin Operations

**Q22. What is the logical evaluation order of a HiveQL `SELECT` query, and why does it matter?**
- **A:** `FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT`. Because `WHERE` runs **before** `GROUP BY`, it cannot contain aggregate functions (`COUNT(*)`); `HAVING` runs **after** `GROUP BY` to filter groups.

**Q23. After `G = GROUP cmd BY client_id;`, how do you compute the total amount per client in Pig?**
- **A:** `R = FOREACH G GENERATE group AS client_id, SUM(cmd.montant) AS total;`
*(Trap: the bag is named `cmd`, the input relation, not `G`.)*

**Q24. How do you perform a per-group filtered count in Pig vs. Hive?**
- **A:**
  - **Pig:** `FOREACH G { sub = FILTER rel BY cond; GENERATE group, COUNT(sub); };`
  - **Hive:** `SELECT k, SUM(IF(cond, 1, 0)) FROM t GROUP BY k;`

**Q25. How do Pig and Hive split text lines into individual word rows for Wordcount?**
- **A:**
  - **Pig:** `FOREACH lines GENERATE FLATTEN(TOKENIZE(line)) AS word;`
  - **Hive:** `SELECT explode(split(line, ' ')) AS word FROM lines;`

**Q26. What does `JOIN a BY k, b BY k` do by default in Pig, and how do you keep unmatched left rows?**
- **A:** By default it performs an **inner join**. To keep unmatched rows from `a`, use `JOIN a BY k LEFT, b BY k;`.

---

### E. Exam Coding & Scenario Questions

**Q27. Write a Pig script to find the Top 3 departments with the most employees from `employee.csv` (`eid, fname, lname, dept`).**
- **A:**
  ```pig
  emp = LOAD 'employee.csv' USING PigStorage(',') AS (eid:chararray, fname:chararray, lname:chararray, dept:chararray);
  grp = GROUP emp BY dept;
  cnt = FOREACH grp GENERATE group AS dept, COUNT(emp.eid) AS nb_emp;
  top3 = LIMIT (ORDER cnt BY nb_emp DESC) 3;
  DUMP top3;
  ```

**Q28. Translate Q27 into HiveQL.**
- **A:**
  ```sql
  SELECT dept, COUNT(eid) AS nb_emp
  FROM employee
  GROUP BY dept
  ORDER BY nb_emp DESC
  LIMIT 3;
  ```

**Q29. In TD2 Ex 4 (Outbrain), how do you find users who connected from all 3 traffic sources?**
- **A:**
  ```sql
  SELECT uuid
  FROM page_views
  GROUP BY uuid
  HAVING COUNT(DISTINCT traffic_source) = 3;
  ```

**Q30. In TD2 Ex 4, explain the `NOT EXISTS` sessionization query and the `1800000` constant.**
- **A:** A page view `p1` is the **start of a new session** if there is no earlier page view `p2` by the same user (`p2.uuid = p1.uuid AND p2.timestamp < p1.timestamp`) within 30 minutes (`p1.timestamp - p2.timestamp <= 1800000`). Since `timestamp` is in milliseconds, 30 min = $30 \times 60 \times 1000 = 1,800,000\text{ ms}$.

**Q31. In TD2 Ex 2/3 Q4, why is `UNION ALL` used to compute airport flight counts?**
- **A:** Each row in `vols` represents one flight that involves **two** airports (`Origin` as outgoing, `Dest` as incoming). `UNION ALL` duplicates each flight into two rows (one tagged `entrant=1, sortant=0` on `Dest`, one tagged `entrant=0, sortant=1` on `Origin`) so a single `GROUP BY airport` with `SUM` counts both directions accurately.

**Q32. In TD2 Ex 1 Q2, how do you find 2-level Twitter follower relations without loops or duplicates in Pig?**
- **A:** Project two copies with distinct names (`B1(u1, u2)` and `B2(u2_bis, u3)`), self-join `JOIN B1 BY u2, B2 BY u2_bis`, project `u1, u3`, filter out loops (`FILTER ... BY u1 != u3`), and apply `DISTINCT`.
