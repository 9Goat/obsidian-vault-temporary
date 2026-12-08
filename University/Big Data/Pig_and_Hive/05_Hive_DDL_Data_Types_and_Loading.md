---
title: Hive DDL, Data Types and Loading
type: exam-note
course: Pig and Hive
module: 2 - Hive
status: to-study
confidence: low
source: "course: pig and hive.md"
source_section: "Sections 3.6-3.9 and 3.12; TP Hive sections 2-3"
aliases:
  - Hive DDL
  - Hive Data Types
tags:
  - exam-prep
  - pig-and-hive
  - hive
  - hiveql
---

# Hive DDL, Data Types and Loading

The schema side of Hive: how to declare types, how `ROW FORMAT` maps a file onto columns, how `LOAD DATA` moves or copies files, and the full DDL vocabulary (databases, external tables, SerDes, `ALTER`, `SHOW`, `DESCRIBE`). For the engine behind it, see [[04_Hive_Architecture_and_Data_Model|06: Hive Architecture and Data Model]].

## Contents

- [[#1. Table Schema and DDL]]
- [[#2. Hive Data Types]]
- [[#3. File Format Directives]]
- [[#4. Loading Data into Hive]]
- [[#5. DDL in Practice - Databases, ALTER, DROP, SHOW, DESCRIBE]]
- [[#6. Hive CLI and Beeline Commands]]
- [[#7. Wordcount in HiveQL]]
- [[#8. Active Recall Self-Quiz]]

## 1. Table Schema and DDL

- The **Data Definition Language**:
  - **Very close to SQL**.
  - **No integrity constraints** (in the base DDL — see the version note below).
  - **Details about the source file**.

**Example — table creation:**

```sql
CREATE TABLE produit (
    idProduit INT,
    nom STRING,
    prix FLOAT,
    qualite INT
)
ROW FORMAT DELIMITED FIELDS TERMINATED BY '\t';
```

> [!info] Definition: Integrity constraints by version
> The `primary key` and `foreign key` constraints are only supported **from version 2 onwards**. The `unique`, `not null` and `check` constraints have been added **since version 3**.
^def-hive-constraints

> [!warning] Exam Trap: "no integrity constraints"
> The slide says DDL has **no integrity constraints**; the TP then says PK/FK exist **from v2** and `unique`/`not null`/`check` **from v3**. Both are true for their version: on old Hive, nothing is enforced; on Hive 2/3, constraints are **declared but still not enforced** unless enabled. Don't claim Hive enforces them like an RDBMS.

---

## 2. Hive Data Types

Hive defines the following types:

- **Integer family:** `BIGINT` (8 bytes), `INT` (4), `SMALLINT` (2), `TINYINT` (1 byte).
- **Floating point:** `FLOAT` and `DOUBLE`.
- **Boolean:** `BOOLEAN` with value `TRUE` or `FALSE`.
- **Strings:** `STRING` (the encoding can be specified — UTF8 or other), `VARCHAR` and `CHAR`.
- **Time:** `TIMESTAMP` expressed as **number of seconds.nanoseconds since 01/01/1970 UTC**.
- **Structured data, as with Pig:**
  - `ARRAY<type>` — a **list** of the given type.
  - `STRUCT<nom1:type1, nom2:type2...>` — a **structure grouping several values**.
  - `MAP<typecle, typeval>` — a sequence of **key,value pairs** (`typecle` = key type, `typeval` = value type).

> [!info] Definition: Hive vs. Pig nested types
> Hive's `ARRAY` ≈ Pig **bag** (list of one type), `STRUCT` ≈ Pig **tuple** (named fields), `MAP` = Pig **map**. The **names differ**, the nesting idea is the same.
^def-hive-types

> [!warning] Exam Trap: `INT` widths
> Unlike the Pig slide (which said 4 *bits*), the Hive slide is correct: `TINYINT` 1, `SMALLINT` 2, `INT` 4, `BIGINT` 8 **bytes**. Keep the two courses' numbers straight.

---

## 3. File Format Directives

Creating a table is done as follows:

```sql
CREATE TABLE nom (schéma) ROW FORMAT DELIMITED description du format
```

*(`nom` = name, `schéma` = schema, `description du format` = format description)*

The directives located after the schema indicate **how the data is stored in the CSV file**:

> [!info] Definition: ROW FORMAT directives
> - `FIELDS TERMINATED BY ';'` — there is a `;` to separate the **fields** *(the slide's code shows `','`; the text says `;`)*.
> - `COLLECTION ITEMS TERMINATED BY ','` — there is a `,` between the **elements of an ARRAY**.
> - `MAP KEYS TERMINATED BY ':'` — there is a `:` between the **keys and the values of a MAP**.
> - `LINES TERMINATED BY '\n'` — there is a `\n` at the **end of a line**.
> - `STORED AS TEXTFILE` — it is a **CSV**.
^def-hive-fileformat

> [!tip] Reading order of a table definition
> `CREATE TABLE name (cols)` → **how to split a line into columns** (`FIELDS TERMINATED BY`) → **how to split a collection** (`COLLECTION ITEMS` / `MAP KEYS`) → **how to split lines** (`LINES TERMINATED BY`) → **file type** (`STORED AS`). If any layer is wrong, every column shifts — a classic "all my values are in the last column" bug.

---

## 4. Loading Data into Hive

> [!warning] Exam Trap: LOAD MOVES the file
> `LOAD DATA INPATH ...` **moves** the source file into Hive's own folder — **the original disappears** from its HDFS location. Use **`CREATE EXTERNAL TABLE`** to prevent the move.

Load a CSV file **from HDFS** into a table:

```sql
LOAD DATA INPATH '/user/ventes/produits.csv' OVERWRITE INTO TABLE produit;
```

- Hive **moves** the source file into its own folders.
  - Use **`CREATE EXTERNAL TABLE`** to prevent the move.

Load a **local** file:

```sql
LOAD DATA LOCAL INPATH 'clients.csv' OVERWRITE INTO TABLE client;
```

> [!info] Definition: INPATH vs. LOCAL INPATH
> - **`LOAD DATA INPATH '...'`** — path is on **HDFS**; the file is **moved** (cut) into the table directory.
> - **`LOAD DATA LOCAL INPATH '...'`** — path is on the **local Linux disk**; the file is **copied** into HDFS.
> - **`OVERWRITE`** replaces existing table contents; without it, data is **appended**.
^def-hive-load

---

## 5. DDL in Practice - Databases, ALTER, DROP, SHOW, DESCRIBE

### 5.1 Create and select a database

```sql
CREATE DATABASE demo;
```

```sql
USE demo;
-- The default database is DEFAULT
```

### 5.2 Create the TP tables

```sql
create table employee
(id int,
fname string,
lname string,
department_id int
)
ROW FORMAT DELIMITED FIELDS TERMINATED BY ',';

create table department
(id int,
dept_name string
)
ROW FORMAT SERDE 'org.apache.hadoop.hive.serde2.OpenCSVSerde'
WITH SERDEPROPERTIES (
"separatorChar" = ",",
"quoteChar" = "\""
) ;

create external table salary
(
salary_id int,
employee_id int,
payment double,
payment_date date
)
ROW FORMAT DELIMITED FIELDS TERMINATED BY ','
location '/user/uti/salary';
```

> [!tip] Three different table styles in one example
> `employee` = **delimited** CSV. `department` = **OpenCSVSerde** (handles quotes properly). `salary` = **external** table pointing at an existing `location` (data is **not moved**). Recognizing which style a table uses is a frequent exam question.

### 5.3 Add a column

```sql
CREATE TABLE test(id int);
ALTER TABLE test ADD COLUMNS (name string, dob date);
```

### 5.4 Drop a table

```sql
DROP TABLE test;
```

### 5.5 SHOW and DESCRIBE

**Display the available objects:**

```sql
Show Databases;
Show Tables;
Show Partitions <table>;
Show TblProperties <table>;
Show Create Table <table>;
Show Indexes on <table>;
Show Columns in <table>;
Show Functions;
Show transactions;
```

**Display the structure or the properties of an object:**

```sql
Describe database <db_name>;
Describe <table>;
Describe <table.column>;
```

> [!warning] Exam Trap: `DROP` on an external table
> `DROP TABLE` on an **external** table deletes the **metadata only** — the underlying HDFS files **remain**. On a **managed/internal** table it deletes both. This is the whole point of `CREATE EXTERNAL TABLE`.

---

## 6. Hive CLI and Beeline Commands

| Command | Description |
|---|---|
| `Quit \| exit` | Use quit or exit to leave the interactive shell. |
| `Reset` | Resets the configuration to the default values (as of Hive 0.10: see HIVE-3202). |
| `set <key>=<value>` | Sets the value of a particular configuration variable (key). Note: If you misspell the variable name, the CLI will not show an error. |
| `set` | Prints a list of configuration variables that are overridden by the user or Hive. |
| `set -v` | Prints all Hadoop and Hive configuration variables. |
| `add FILE[S] <filepath> <filepath>*`<br>`add JAR[S] <filepath> <filepath>*`<br>`add ARCHIVE[S] <filepath> <filepath>*` | Adds one or more files, jars, or archives to the list of resources in the distributed cache. |
| `list FILE[S] [<filepath>*]`<br>`list JAR[S] [<filepath>*]`<br>`list ARCHIVE[S] [<filepath>*]` | Lists or checks whether the given resources are already added to the distributed cache or not. |
| `delete FILE[S] <filepath>*`<br>`delete JAR[S] <filepath>*`<br>`delete ARCHIVE[S] <filepath>*` | Removes the resource(s) from the distributed cache. |
| `! <command>` | Executes a shell command from the Hive shell. |
| `dfs <dfs command>` | Executes a dfs command from the Hive shell. |
| `<query string>` | Executes a Hive query and prints results to standard output. |
| `source <filepath>` | Executes a script file inside the CLI. |

> [!note] Source note
> Slides 39–41 (Java JDBC client example) and slide 42 (Python Thrift client example) were excluded from the source material, so no client-code examples appear here.

---

## 7. Wordcount in HiveQL

### 7.1 The HiveQL script

```sql
CREATE EXTERNAL TABLE lines (line STRING); --

LOAD DATA INPATH '/user/uti/shakespeare.txt' OVERWRITE INTO TABLE lines;
CREATE TABLE words AS SELECT explode(split(line, ' ')) AS word FROM lines;
CREATE TABLE word_counts AS SELECT word, count(1) AS nb FROM words
GROUP BY word
ORDER BY nb DESC;
```

### 7.2 Steps to execute

1. Start the virtual machine and access the Hive shell (Beehive) from the terminal:

```bash
hive
```

2. You then get the hive prompt:

```
hive>
```

3. Type the commands of the provided code.

### 7.3 Required services

> [!note] Prerequisites
> The Hive shell needs **MySQL**, **hive-metastore** and **hive-server2** running. Full detail in [[04_Hive_Architecture_and_Data_Model#7. Required Services for Hive|note 04 §7]].

### 7.4 What each line does

- Create an **external table `lines`** with a single column `line`.
- **Load** the content of `shakespeare.txt` from HDFS into the table. After this, check that `/user/hive/warehouse/lines/shakespeare.txt` has been created.
- Create a second table **`words`** to store the result of a query that **splits each line into words** using `explode` and `split`.
- Create a table **`word_counts`** with 2 columns: `word` and `nb` (occurrences), from `count` applied to `words`:
  - **Group by** word.
  - **Sort** by number of occurrences **descending**.

Check the creation of MapReduce jobs for the different `SELECT` queries at `http://localhost:8088`.

A folder `word_counts` is created in `/user/hive/warehouse`, in which files (1 in our case, `000000_0`) contain the occurrence counts.

Display the result:

```bash
hadoop fs -cat /user/hive/warehouse/word_counts/000000_0 | more
```

> [!example]- Worked Example: why `CREATE EXTERNAL TABLE lines`?
> **Problem:** The wordcount script creates `lines` as an **external** table, but `words` and `word_counts` as ordinary tables. Why?
>
> **Solution:** `LOAD DATA INPATH` on a **managed** table would **move** `shakespeare.txt` out of `/user/uti/` into the warehouse and own it. Marking `lines` **external** keeps the original file in place (Hive only records its location), which is safer when the file is shared with the Pig lab. `words` and `word_counts` are *derived* data, so letting Hive own them is fine — and `CREATE TABLE ... AS SELECT` writes their files into `/user/hive/warehouse`.

> [!tip] `explode(split(...))` is Hive's `TOKENIZE + FLATTEN`
> `split(line, ' ')` returns an **array**; `explode(...)` turns that array into **one row per element**. That is exactly Pig's `FLATTEN(TOKENIZE(line))` from [[02_Pig_Data_Model_and_Language_Basics#5. Pig Latin Basics|note 02 §5]] — same idea, different function names.

### 7.5 HiveQL references

For a complete reference, go to the documentation page (link "ici" / "here"; URL not visible in the PDF). There is also a **cheat sheet** ("Open in a new tab" — content not included in the PDF).

---

## 8. Active Recall Self-Quiz

> [!question]- Q1: You `LOAD DATA INPATH '/data/x.csv' INTO TABLE t;` and the file disappears from `/data`. Why, and how do you prevent it?
> **Answer:** `LOAD DATA INPATH` on a managed table **moves** the file into Hive's warehouse. Use **`CREATE EXTERNAL TABLE`** (with a `LOCATION`) so Hive references the file instead of taking ownership — then `LOAD`/`DROP` will not move/delete it.

> [!question]- Q2: Which directives would you write to parse a CSV with `,` fields, an array column separated by `|`, and a map column with `:` between key and value?
> **Answer:**
> ```sql
> ROW FORMAT DELIMITED
>   FIELDS TERMINATED BY ','
>   COLLECTION ITEMS TERMINATED BY '|'
>   MAP KEYS TERMINATED BY ':'
> STORED AS TEXTFILE
> ```

> [!question]- Q3: Name the four integer types with their byte widths, and the three structured types.
> **Answer:** `TINYINT` 1, `SMALLINT` 2, `INT` 4, `BIGINT` 8 bytes. Structured: `ARRAY<type>`, `STRUCT<nom:type, ...>`, `MAP<typecle, typeval>`.

> [!question]- Q4: What happens to the HDFS files when you `DROP` an external table vs. a managed table?
> **Answer:** **External:** only the **metadata** is dropped; the files **remain**. **Managed/internal:** both metadata **and** files are deleted. That is the point of `CREATE EXTERNAL TABLE`.

> [!question]- Q5: Why does the wordcount `CREATE TABLE words AS SELECT explode(split(line, ' ')) ...` produce one row per word?
> **Answer:** `split(line, ' ')` yields an **array of words**; `explode` **unnests the array** into one row per element. It is the Hive equivalent of Pig's `FLATTEN(TOKENIZE(line))`.

> [!question]- Q6: From which Hive version are PK/FK supported, and which constraints came in v3?
> **Answer:** **Primary/foreign keys from v2**; **`unique`, `not null` and `check` since v3**. They are declared, but Hive still does not enforce them like an RDBMS.

> [!question]- Q7: Give the three table styles used in the TP and one distinguishing feature of each.
> **Answer:** `employee` = **delimited CSV** (`FIELDS TERMINATED BY ','`). `department` = **OpenCSVSerde** (handles quoting). `salary` = **external** table with `location`, so data is **not moved**.

> [!question]- Q8: What does `SHOW CREATE TABLE t;` give you that `DESCRIBE t;` does not?
> **Answer:** `DESCRIBE` lists **columns and types**. `SHOW CREATE TABLE` prints the **full DDL** — `ROW FORMAT`, `STORED AS`, `LOCATION`, `TBLPROPERTIES` — i.e. exactly how to recreate it.
