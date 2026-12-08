---
title: HiveQL DML, Queries and ACID Transactions
type: exam-note
course: Pig and Hive
module: 2 - Hive
status: to-study
confidence: low
source: "course: pig and hive.md"
source_section: "Sections 3.10-3.11; TP Hive sections 4-6"
aliases:
  - HiveQL DML
  - Hive ACID
tags:
  - exam-prep
  - pig-and-hive
  - hive
  - hiveql
---

# HiveQL DML, Queries and ACID Transactions

The write side of Hive: `LOAD`, `INSERT`, `UPDATE`, `DELETE`, `MERGE`; why `UPDATE`/`DELETE` **fail by default** and the three prerequisites that make them work; and the full `SELECT` grammar with the TP's filtering, grouping, join and nested-query patterns.

## Contents

- [[#1. DML Overview]]
- [[#2. INSERT - Three Forms]]
- [[#3. UPDATE and DELETE - The ACID Prerequisites]]
- [[#4. Enabling Transactions]]
- [[#5. Creating a Transactional Table]]
- [[#6. SELECT - Query Format]]
- [[#7. SELECT in Practice - Filtering, Grouping, Join, Nesting]]
- [[#8. Saving Results and Other Commands]]
- [[#9. Active Recall Self-Quiz]]

---

## 1. DML Overview

> [!info] Definition: DML in HiveQL
> Hive's Data Manipulation Language covers `LOAD`, `INSERT INTO`, `UPDATE`, `DELETE` and `MERGE`. It is written **LMD** in the source (the French acronym *Langage de Manipulation de Données*).
^def-hive-dml

Basic DML as shown on the course slide:

```sql
INSERT INTO produit VALUES (10, 'Papier A4', 20.5, 50);
UPDATE produit set prix = prix*0.8;
DELETE FROM produit WHERE id=10;
```

> [!warning] Exam Trap: these three lines do not all work out of the box
> `INSERT` works on any table. **`UPDATE` and `DELETE` fail** on a normal table — they require **ORC format + bucketing + ACID transactions enabled** (see §3). The slide presents them as ordinary DML; the TP shows the error you actually get.

---

## 2. INSERT - Three Forms

```sql
CREATE TABLE jours(num int, nom string);
INSERT INTO jours VALUES(1, 'Lundi');
INSERT INTO jours VALUES(2, 'Mardi');
INSERT INTO jours VALUES(3, 'Mercredi');
```

> [!warning] Note — MapReduce
> The insert command **generates a MapReduce job** that you can view on YARN (`http://localhost:8088`).

From the cramming sheet, the same operation in more compact forms:

```sql
INSERT INTO jours VALUES (1, 'Lundi');
INSERT INTO jours VALUES (2, 'Mardi'), (3, 'Mercredi');
INSERT INTO TABLE jours_copy SELECT * FROM jours; -- append the result of a query
INSERT OVERWRITE TABLE jours_copy SELECT * FROM jours; -- replace the content
```

> [!info] Definition: INSERT INTO vs. INSERT OVERWRITE
> - `INSERT INTO ...` **appends** rows to the table.
> - `INSERT OVERWRITE ...` **replaces** the table's contents.
> - `INSERT INTO t VALUES (...)` inserts literals; `INSERT INTO t SELECT ...` inserts the result of a query.
^def-hive-insert

---

## 3. UPDATE and DELETE - The ACID Prerequisites

> [!abstract] Theorem: three conditions for UPDATE / DELETE
> To execute `UPDATE` and `DELETE`, a few conditions must be met:
> 1. The table uses the **ORC format**.
> 2. The table supports **bucketing**.
> 3. **ACID transactions** are enabled on Hive.
^thm-hive-acid

Try to update the table `jours`:

```sql
UPDATE jours set nom = upper(nom) WHERE num = 1;
```

**An error is then displayed.** To run these queries, you must first **enable transactions** in Hive.

> [!warning] Exam Trap: `jours` cannot be updated — ever
> `jours` was created as a plain `TEXTFILE` table with no bucketing. Even after enabling ACID globally, `UPDATE jours` still fails because the **table itself** is not ORC + bucketed + `transactional`. Enabling transactions is necessary but **not sufficient**: the table must be (re)created correctly.

---

## 4. Enabling Transactions

There are **two methods**.

**Method 1 — modify `hive-site.xml`, then restart Hive:**

```xml
<property>
<name>hive.support.concurrency</name>
<value>true</value>
</property>
<property>
<name>hive.txn.manager</name>
<value>org.apache.hadoop.hive.ql.lockmgr.DbTxnManager</value>
</property>
<property>
<name>hive.enforce.bucketing</name>
<value>true</value>
</property>
<property>
<name>hive.exec.dynamic.partition.mode</name>
<value>nostrict</value>
</property>
<property>
<name>hive.compactor.initiator.on</name>
<value>true</value>
</property>
<property>
<name>hive.compactor.worker.threads</name>
<value>1</value>
</property>
```

**Method 2 — from the hive shell:**

```sql
SET hive.support.concurrency=true;
SET hive.txn.manager=org.apache.hadoop.hive.ql.lockmgr.DbTxnManager;
# For Hive 2.0
SET hive.enforce.bucketing=true;
SET hive.exec.dynamic.partition.mode=nostrict;
# For the Hive metastore
SET hive.compactor.initiator.on=true;
SET hive.compactor.worker.threads=1;
```

> [!tip] Which six properties matter
> **Concurrency** (`support.concurrency`), **transaction manager** (`txn.manager = DbTxnManager`), **bucketing enforcement**, **dynamic partition mode = nostrict**, **compactor initiator on**, **compactor worker threads = 1**. The compactor is what physically merges the delta files that ACID writes create.

---

## 5. Creating a Transactional Table

Then create a table that **supports transactions**:

```sql
CREATE TABLE employee_trans (
id int,
name string,
age int,
gender string)
clustered by (gender) into 2 buckets
STORED AS ORC
TBLPROPERTIES ('transactional'='true');
-- insert data
INSERT INTO employee_trans VALUES(1,'James',30,'M');
INSERT INTO employee_trans VALUES(2,'Ann',40,'F');
INSERT INTO employee_trans VALUES(3,'Jeff',41,'M');
INSERT INTO employee_trans VALUES(4,'Jennifer',20,'F');
-- Update
UPDATE employee_trans
SET age=45
WHERE id=3;
-- Deletion
DELETE FROM employee_trans
WHERE id=4;
-- Check the data
SELECT * FROM employee_trans;
```

> [!info] Definition: the anatomy of a transactional table
> `CLUSTERED BY (gender) INTO 2 BUCKETS` → **bucketing** (condition 2). `STORED AS ORC` → **ORC format** (condition 1). `TBLPROPERTIES ('transactional'='true')` → **ACID enabled for this table** (condition 3). All three must be present, or `UPDATE`/`DELETE` fail.
^def-hive-transactional-table

> [!warning] Exam Trap: bucketing column choice
> The table is bucketed on **`gender`**, not on the primary key `id`. That is legal — bucketing only needs a column, not the PK. But note that ACID updates on non-key columns rewrite whole buckets, which is why ORC + compaction matter.

---

## 6. SELECT - Query Format

```sql
SELECT [ALL | DISTINCT] select_expr, select_expr, ...
FROM table_reference
[WHERE where_condition]
[GROUP BY col_list]
[HAVING having_condition]
[ORDER BY col_list]
[LIMIT [offset,] rows]
```

> [!abstract] Theorem: clause evaluation order
> Logically the clauses run in this order, **not** in the order written:
> **FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT**.
> Consequence: **`WHERE` filters rows *before* grouping; `HAVING` filters groups *after* grouping**, and you cannot use a `SELECT` alias in `WHERE` (but you can in `ORDER BY`/`HAVING` in Hive).
^thm-hive-select-order

> [!warning] Exam Trap: `LIMIT [offset,] rows`
> Hive's `LIMIT` supports an **offset**: `LIMIT 5, 10` = skip 5, return 10. Don't confuse with the `LIMIT n` used in the TP's top-N queries.

---

## 7. SELECT in Practice - Filtering, Grouping, Join, Nesting

### 7.1 Filtering

Employees (**without duplicates**) who received a salary between 5000 and 7000:

```sql
SELECT distinct employee_id
FROM salary
WHERE payment >= 5000 AND payment <= 7000;
```

> [!tip] Same query, Pig vs. Hive
> Pig: `DISTINCT (FILTER sal BY payment >= 5000 AND payment <= 7000)` — see [[03_Pig_Latin_Operators#10.5 Filtering — employees paid between 5000 and 7000|note 03 §10.5]]. Hive: `SELECT DISTINCT ... WHERE ...`. Note that in Pig `DISTINCT` **wraps** the filter; in SQL `DISTINCT` is a **SELECT modifier**.

### 7.2 Number of employees per department, top 3

```sql
SELECT department_id, count(id) AS nb_emp
FROM employee
GROUP BY department_id
ORDER BY nb_emp DESC
LIMIT 3;
```

### 7.3 Join

Department name of each employee (first 4 employees):

```sql
SELECT fname, lname, dept_name
FROM employee JOIN department ON (employee.department_id = department.id) limit 4;
```

> [!warning] Exam Trap: `GROUP BY` completeness
> In Hive, every non-aggregated column in `SELECT` **must** appear in `GROUP BY` (unless `hive.groupby.orderby.position.alias`-style relaxations are on). `SELECT department_id, fname, count(*) ... GROUP BY department_id` is invalid.

### 7.4 Nested query

Average number of employees per department:

```sql
SELECT AVG(nb_emp)
FROM (SELECT department_id, count(id) AS nb_emp
FROM employee
GROUP BY department_id
) q1;
```

> [!warning] Exam Trap: a subquery in `FROM` must have an alias
> `... FROM (SELECT ...) q1;` — dropping `q1` is a syntax error. The same applies to the derived tables used in TD2 (see [[07_Pig_and_Hive_TD2_and_TP_Exercises|note 07]]).

> [!example]- Worked Example: HAVING vs. WHERE
> **Problem:** Return departments with **more than 5** employees.
>
> **Solution:**
> ```sql
> SELECT department_id, COUNT(*) AS nb_emp
> FROM employee
> GROUP BY department_id
> HAVING COUNT(*) > 5;
> ```
> You **cannot** write `WHERE COUNT(*) > 5` — `WHERE` runs before grouping, when no aggregate exists yet. `HAVING` runs **after** `GROUP BY`. If the condition is on a raw column (e.g. `WHERE department_id = 3`), use `WHERE` so fewer rows are grouped.

---

## 8. Saving Results and Other Commands

**Save the results:**

```sql
INSERT OVERWRITE LOCAL DIRECTORY '/tmp/prod/cher' SELECT idProduit, nom, prix, stock
FROM produit
WHERE prix > 100.0;
```

> [!info] Definition: INSERT OVERWRITE LOCAL DIRECTORY
> Writes a query result to a **directory on the local file system** (`LOCAL`), overwriting it. Without `LOCAL` it writes to **HDFS**. This is the Hive analogue of Pig's `STORE`.

**Other commands:**

- **DDL**
  - `CREATE DATABASE/SCHEMA, TABLE, VIEW, FUNCTION, INDEX`
  - `DROP DATABASE/SCHEMA, TABLE, VIEW, INDEX`
  - `TRUNCATE TABLE`
  - `ALTER DATABASE/SCHEMA, TABLE, VIEW`
  - `SHOW DATABASES/SCHEMAS, TABLES, TBLPROPERTIES, VIEWS, PARTITIONS, FUNCTIONS, INDEX[ES], COLUMNS, CREATE TABLE`
  - `DESCRIBE DATABASE/SCHEMA, table_name, view_name, materialized_view_name`
- **DML**
  - `LOAD`
  - `INSERT INTO`
  - `UPDATE`
  - `DELETE`
  - `MERGE`
- `EXPLAIN`

> [!tip] `EXPLAIN` is the Hive twin of Pig's EXPLAIN
> Both engines let you inspect the plan before running it. Hive's `EXPLAIN <query>` prints the operator tree and the MapReduce stages — compare with Pig's `EXPLAIN` in [[03_Pig_Latin_Operators#2.1 Debugging and inspection commands|note 03 §2.1]].

---

## 9. Active Recall Self-Quiz

> [!question]- Q1: You run `UPDATE jours SET nom = upper(nom) WHERE num = 1;` and get an error. List the three things that must be true for it to work.
> **Answer:** The table must (1) use **ORC**, (2) support **bucketing**, and (3) have **ACID transactions enabled**. `jours` satisfies none of them, so it must be **recreated** as `CLUSTERED BY ... INTO n BUCKETS STORED AS ORC TBLPROPERTIES('transactional'='true')`.

> [!question]- Q2: Enabling ACID globally is not enough — why?
> **Answer:** ACID is a **per-table** property (`'transactional'='true'`) in addition to global config. A legacy `TEXTFILE`, non-bucketed table remains non-updatable even with `hive.txn.manager=DbTxnManager` set.

> [!question]- Q3: Which six configuration properties enable transactions, and which one is the transaction manager?
> **Answer:** `hive.support.concurrency`, **`hive.txn.manager` = `org.apache.hadoop.hive.ql.lockmgr.DbTxnManager`**, `hive.enforce.bucketing`, `hive.exec.dynamic.partition.mode=nostrict`, `hive.compactor.initiator.on`, `hive.compactor.worker.threads`.

> [!question]- Q4: Difference between `INSERT INTO` and `INSERT OVERWRITE`?
> **Answer:** `INSERT INTO` **appends**; `INSERT OVERWRITE` **replaces** the table's contents. Both can take `VALUES` or a `SELECT`.

> [!question]- Q5: Why does `WHERE` come before `GROUP BY` but `HAVING` after?
> **Answer:** `WHERE` filters **rows before grouping** (so aggregates don't exist yet — you can't use `COUNT(*)` there). `HAVING` filters **groups after aggregation**. Putting an aggregate in `WHERE` is an error.

> [!question]- Q6: Rewrite "average number of employees per department" and explain the mandatory alias.
> **Answer:**
> ```sql
> SELECT AVG(nb_emp)
> FROM (SELECT department_id, COUNT(id) AS nb_emp
>       FROM employee GROUP BY department_id) q1;
> ```
> A subquery in `FROM` **must be aliased** (`q1`), otherwise Hive cannot resolve the derived table.

> [!question]- Q7: Where does `INSERT OVERWRITE LOCAL DIRECTORY` write, and how does it differ from `STORE` in Pig?
> **Answer:** It writes to a **local** directory (without `LOCAL`, to HDFS). Pig's `STORE` writes to HDFS (or local in local mode) with `PigStorage`. Both are the "materialize the result" step of their respective pipelines.

> [!question]- Q8: Does `INSERT INTO jours VALUES (...)` run a MapReduce job?
> **Answer:** **Yes** — the TP notes that `INSERT` generates a **MapReduce job** visible on YARN. Hive is not a row-store; even a small insert goes through the job machinery.
