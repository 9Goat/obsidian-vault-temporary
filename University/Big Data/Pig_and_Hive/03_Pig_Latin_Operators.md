---
title: Pig Latin Operators
type: exam-note
course: Pig and Hive
module: 1 - Pig
status: to-study
confidence: low
source: "course: pig and hive.md"
source_section: "Sections 2.12-2.21; TP Pig sections 3"
aliases:
  - Pig Latin Operators
  - Pig Operators
tags:
  - exam-prep
  - pig-and-hive
  - pig
  - pig-latin
---

# Pig Latin Operators

The reference you will re-read most: every operator you are expected to write in an exam, from `LOAD` to `JOIN`, with the TP's employee/salary lab as worked practice. Prerequisite reading: [[02_Pig_Data_Model_and_Language_Basics|02: Pig Data Model and Language Basics]]. Debugging commands (`DESCRIBE`, `ILLUSTRATE`, `EXPLAIN`) are summarized in §2.1.

## Contents

- [[#1. LOAD - Reading Files]]
- [[#2. Output and Inspection - STORE, DUMP, SAMPLE, DESCRIBE]]
- [[#3. ORDER, LIMIT, DISTINCT]]
- [[#4. FILTER]]
- [[#5. FOREACH GENERATE]]
- [[#6. GROUP BY]]
- [[#7. Aggregates]]
- [[#8. JOIN and CROSS]]
- [[#9. Built-in Functions]]
- [[#10. Worked Lab Examples - Employee and Salary Data]]
- [[#11. Active Recall Self-Quiz]]

## 1. LOAD - Reading Files

```
LOAD [LOCAL] 'emplacement' [USING PigStorage(<sep>)] [AS <schéma>];
```

*(`emplacement` = location, `sep` = separator, `schéma` = schema)*

- **`LOCAL`**: for a **local path**; otherwise the path is on **HDFS**.
- **`PigStorage`** for the **CSV format**.

### 1.1 Example 1 — tuples

Input `segments.csv`:

```
S1 (3,8,9) (4,5,6)
S2 (1,4,7) (3,7,5)
S3 (2,5,8) (9,5,8)
```

```pig
segments = LOAD 'segments.csv' AS (
    nom:chararray,
    P1:tuple(x1:int, y1:int, z1:int),
    P2:tuple(x2:int, y2:int, z2:int)
);
```

### 1.2 Example 2 — bags

Input:

```
L1 {(3,8,9),(4,5,6)}
L2 {(4,8,1),(6,3,7),(7,4,5),(5,2,9),(2,7,1)}
L3 {(4,3,5),(6,7,1),(3,1,7)}
```

```pig
segments = LOAD 'segments.csv' AS (
    nom:chararray,
    Points:{tuple(x:int, y:int, z:int)}
);
```

### 1.3 Example 3 — maps

Input:

```
1 [nom#asterix,metier#guerrier]
2 [nom#tintin,metier#journaliste]
3 [nom#spirou,metier#groom]
```

```pig
heros = LOAD 'heros.csv' AS (
    id:int,
    infos:map[chararray]
);
```

> [!tip] Reading the three nested-type syntaxes
> - **tuple** type: `tuple(x:int, y:int, z:int)` — named, ordered fields.
> - **bag** type: `{tuple(x:int, y:int, z:int)}` — curly braces = bag of tuples.
> - **map** type: `map[chararray]` — square brackets = value type; keys are always chararray.

---

## 2. Output and Inspection - STORE, DUMP, SAMPLE, DESCRIBE

```pig
STORE relation INTO 'fichier' USING PigStorage('sep');
```

- Saves the relation into the file (`fichier`) as a **CSV file separated by `sep`**, e.g. `1;1`, `1:1`…

```pig
DUMP relation;
```

- **Launches the MapReduce computation** of the relation and displays the results on screen. **It is only at this stage that the relation is computed.**

```pig
SAMPLE relation;
```

- Displays a few **randomly chosen n-tuples**, a sort of **sample** of the relation.

```pig
DESCRIBE relation;
```

- Displays the **schema** — the fields, names and types — of the relation. **Use it whenever there is doubt about the program.**

> [!warning] Exam Trap: DUMP vs. STORE
> Both are **actions** that trigger computation. `DUMP` prints to screen; `STORE` writes to HDFS. `DESCRIBE` and `SAMPLE` do **not** run the full job. If asked "which line computes the result?", the answer is the `DUMP`/`STORE` line — see [[01_Pig_Architecture_and_Overview#^trap-pig-modes|note 01]].

### 2.1 Debugging and inspection commands

```pig
DESCRIBE relation;
ILLUSTRATE relation | -script <nom_script>;
EXPLAIN relation | -script <nom_script> [-out chemin] [-dot|-xml];
```

- **`DESCRIBE`** — prints the **schema** (fields, names, types).
- **`ILLUSTRATE`** — runs the script on a tiny generated sample and shows **one row through every stage**; the fastest way to see whether a `FILTER` or a `JOIN` key actually matches.
- **`EXPLAIN`** — prints the **logical plan**, the **physical plan** and the **MapReduce plan**; `-out <file>` writes it to a file, `-dot` produces a Graphviz graph.
- Grunt shell extras used in the labs: `exec <script.pig>` (run a script in the shell) and `cat <file>` (print a local file).

> [!tip] `EXPLAIN` in one line
> `LOAD` → `LOForEach` (tokenize/flatten) → `LOCogroup` (group) → `LOForEach` (count) → `LOSort` → `LOStore`. An `ORDER ... BY` on top of a `GROUP` compiles to **three** MapReduce jobs: count with combiner, sampling/quantiles, then the global sort.

---

## 3. ORDER, LIMIT, DISTINCT

```pig
ORDER relation BY champ [ASC|DESC], ...;
```

- Sort by **one or more fields**.

```pig
LIMIT relation N;
```

- Keep the **first N tuples**.

```pig
DISTINCT relation;
```

- **Eliminate duplicates**.

**Example — display the 3 most expensive products:**

```pig
produits = LOAD 'produits.csv' USING PigStorage(',') AS (id:int, nom:chararray, prix:double, stock:int);
produitstries = ORDER produits BY prix DESC;
top3 = LIMIT produitstries 3;
-- or by nesting statements
top3 = LIMIT (ORDER (LOAD 'produits.csv' USING PigStorage(',') AS (id:int, nom:chararray, prix:double, stock)) BY prix DESC) 3;
```

> [!tip] Top-N idiom
> `LIMIT (ORDER r BY field DESC) N` is the canonical "top N" in Pig — the same pattern the TD uses for "top 3 departments" and "most frequent cancellation cause" (see [[07_Pig_and_Hive_TD2_and_TP_Exercises|note 07]]).

---

## 4. FILTER

```pig
FILTER relation BY condition;
```

The condition may use:

- **Comparison operators**: `<`, `<=`, `>`, `>=`, `!=`
- **Logical operators**: `AND`, `OR`, `NOT`
- **NULL checks**: `IS NULL`, `IS NOT NULL`

**Example — products whose price is in [100, 200]:**

```pig
produits100_200 = FILTER produits by prix>=100 AND prix<=200;
```

> [!warning] Exam Trap: use `!=` for "not equal"
> Pig Latin has **no `<>`**; use `!=`. And NULL handling is explicit — `x != 3` is **not** true when `x` is NULL; you must test `x IS NOT NULL` separately.

---

## 5. FOREACH GENERATE

```pig
FOREACH relation GENERATE exp [AS champ], ....;
```

Used to perform two things.

**Projection** — keep selected fields:

```pig
FOREACH produit GENERATE nom, prix;
-- keep the fields nom and prix
FOREACH produit GENERATE nom ..;
-- keep the field nom and those that follow it
```

**Computations from a relation:**

```pig
FOREACH relation GENERATE nom, prix*0.8 as prix_promo;
-- compute the price after a 20% discount
```

> [!tip] `..` range projection
> `GENERATE nom ..` means "field `nom` **and all fields after it**". Combined with `$0` positional access, this is the fastest way to keep a trailing slice of a wide relation.

---

## 6. GROUP BY

```pig
GROUP relation BY champ;
```

> [!info] Definition: GROUP BY output shape
> `GROUP BY` groups tuples having the **same value for a field**. It creates a relation of **pairs (2 fields)**:
> - **`group`** — takes the **common value** of the field.
> - **`relation`** — **the same name as the relation**, a **Bag of tuples**.
^def-groupby

**Example:**

```pig
commandes = LOAD 'commandes.csv' USING PigStorage(',') AS
(numCmd:int, numClient:int, montant:double);
cmd_client = GROUP commandes BY numClient;
```

`commandes.csv`:

```
1, 1, 12.50
2, 2, 21.75
3, 3, 56.25
4, 1, 34.00
5, 3, 3.30
```

`cmd_client`:

```
(1, {(4,1,34.0), (1,1,12.5)})
(2, {(2,2,21.75)})
(3, {(3,3,56.25), (5,3,3.30)})
```

> **Diagram Explanation (Slide 22):** `GROUP BY` transforms the 5 flat rows of `commandes.csv` into 3 grouped tuples in `cmd_client` (one per distinct `numClient`). Each output tuple has two elements: **`group`** (the key: `1`, `2`, `3`) and **`commandes`** (the bag containing all matching order tuples).

> [!warning] Exam Trap: the second field is named after the input relation
> After `cmd_client = GROUP commandes BY numClient;`, the bag field is called **`commandes`** (the input relation's name), *not* `cmd_client`. So you write `commandes.montant` inside the aggregate, and `group` for the key — **not** `cmd_client.group`.

---

## 7. Aggregates

> [!abstract] Aggregates apply to the groups created by GROUP BY
> ```pig
> FOREACH relation GENERATE agrégat(bag.champ);
> ```
> Available aggregates: **`SUM`, `AVG`, `MIN`, `MAX`, `COUNT`**.
^def-aggregates

**Example — sum of order amounts per customer:**

```pig
FOREACH cmd_client GENERATE SUM(commandes.montant);
```

**Complex query — number of orders with amount >= 500:**

```pig
commandes = LOAD 'commandes.csv' USING PigStorage(',') AS (numCmd:int, numClient:int, montant:double);
cmd_client = GROUP commandes BY numClient;
nb_big_cmd = FOREACH cmd_client {
    big_cmd = FILTER commandes BY montant>=500.0;
    GENERATE group, COUNT(big_cmd.numCmd) AS nb_cmd;
};
```

> [!tip] Nested blocks inside FOREACH
> Curly braces `{ ... }` inside `FOREACH` let you run **several statements per group** (a `FILTER`, then a `GENERATE`). This is the standard way to do a per-group filtered aggregate — you will reuse it constantly in TD2 ([[07_Pig_and_Hive_TD2_and_TP_Exercises|note 07]]).

---

## 8. JOIN and CROSS

```pig
JOIN relation1 BY champ1 [LEFT | RIGHT], relation2 BY champ2;
```

**Examples:**

- Join between customers and their orders:

```pig
JOIN clients BY numClient, commandes BY numClient;
```

- Join between customers and their orders, **including customers without orders**:

```pig
JOIN clients BY numClient LEFT, commandes BY numClient;
```

**Cartesian product:**

```pig
CROSS relation1, relation2 ...;
```

> [!warning] Exam Trap: JOIN is inner by default
> The summary table says JOIN **"always performs an inner join"**, but the `LEFT` / `RIGHT` keywords give **outer** behaviour. `JOIN clients BY numClient LEFT, commandes BY numClient` keeps clients with **no orders**. A bare `JOIN` drops them. Distinguish inner `JOIN`, `LEFT`, and `CROSS` (full Cartesian product).

---

## 9. Built-in Functions

- **On bags:**
  - `FLATTEN(bag)` — obtain a **flat list** of the elements of the bag.
  - `SIZE(bag)` — size.
  - `DIFF(bag1, bag2)` — elements **not in common**.
- **On strings:** `SPLIT`, `UPPER`, `LOWER`, `SUBSTRING`, `STARTSWITH`, `ENDSWITH`, `TOKENIZE(str)` (splits a string into a **bag of words** — pair it with `FLATTEN`), …
- **Mathematics:** `ABS`, `FLOOR`, `CEIL`, …
- **Dates:** `ADDDURATION`, `DAYSBETWEEN`, …, `GETDAY`, …
- **User Defined Functions (UDFs):** Python, Java, …

---

## 10. Worked Lab Examples - Employee and Salary Data

The TP walks through one dataset with `employee.csv`, `department.csv`, `salary.csv`.

### 10.1 Preparing the data

1. Create a `demo` folder: `mkdir ~/demo`
2. Download the CSV files into `/home/uti/demo` *(the download links are not present in the extracted PDF text)*
3. Send the data to HDFS:

```bash
hadoop fs -put /home/uti/demo
```

### 10.2 Loading without a schema, then limiting

Load a CSV (`,` separator) **without a schema**, then limit to 10 tuples:

```pig
e1 = LOAD '/user/uti/demo/employee.csv' USING PigStorage (',');
e1_sample = limit e1 10;
dump e1_sample;
```

### 10.3 Loading with a schema

```pig
emp = LOAD '/user/uti/demo/employee.csv' USING PigStorage (',')
as (eid:chararray,fname:chararray,lname:chararray,department:chararray);
emp_sample = limit emp 10;
dump emp_sample;
```

### 10.4 Projection

```pig
emp = LOAD '/user/uti/demo/employee.csv' USING PigStorage (',')
as (eid:chararray,fname:chararray,lname:chararray,department:chararray);
emp_proj = FOREACH emp GENERATE $1, lname;
emp_sample = limit emp_proj 10;
dump emp_sample;
```

> [!tip] `$1` and `lname` are the same field
> `$1` is the **second** field by position; `lname` is the same field by name. Mixing both in one `GENERATE` is legal and shows the two access styles side by side.

### 10.5 Filtering — employees paid between 5000 and 7000

Get employees (**without duplicates**) whose salary is between 5000 and 7000:

```pig
sal = LOAD '/user/uti/demo/salary.csv' USING PigStorage (',') as
(salary_id:chararray,employ_id:chararray,payment:double,p_date:datetime);
above_5k_7k = DISTINCT (FILTER sal BY payment >= 5000 AND payment <= 7000);
emp_sample = limit above_5k_7k 10;
dump emp_sample;
```

### 10.6 Number of employees per department, top 3

```pig
emp = LOAD '/user/uti/demo/employee.csv' USING PigStorage (',') as
(eid:chararray,fname:chararray,lname:chararray,department:chararray);
emp_group_dep = group emp by department;
-- or emp_group_dep = group emp by $3;
group_count = FOREACH emp_group_dep GENERATE group AS dep, COUNT(emp.eid) AS nb_emp;
nbemp_dep = ORDER group_count BY nb_emp DESC;
top_dep = limit nbemp_dep 3;
dump top_dep;
```

### 10.7 Join — department name of each employee

```pig
emp = LOAD '/user/uti/demo/employee.csv' USING PigStorage (',') as
(emp_id:chararray,fname:chararray,lname:chararray,dept_id:chararray);
dep = LOAD '/user/uti/demo/department.csv' USING PigStorage (',') as
(dept_id:chararray,dept_name:chararray);
dep_emp = LIMIT (FOREACH (JOIN emp by (dept_id), dep by (dept_id)) GENERATE fname, lname, dept_name) 3;
DUMP dep_emp;
```

> [!example]- Worked Example: why `COUNT(emp.eid)` and not `COUNT(*)`?
> **Problem:** In 16.6, `group_count = FOREACH emp_group_dep GENERATE group AS dep, COUNT(emp.eid) AS nb_emp;` — why reference `emp.eid`?
>
> **Solution:** After `GROUP emp BY department`, each output tuple is `(group, emp)` where `emp` is the **bag of original employee tuples**. `COUNT(emp.eid)` counts **non-null `eid` values** in that bag. If you only wanted tuple count you could use `COUNT(emp)`. Referencing the field makes the intent explicit and matches the TD style (`COUNT(B)` after `GROUP B BY ...`).

---

## 11. Active Recall Self-Quiz

> [!question]- Q1: After `cmd_client = GROUP commandes BY numClient;`, what are the two fields called and what does each hold?
> **Answer:** Field 1 = **`group`** (the shared `numClient` value). Field 2 = **`commandes`** (named after the *input* relation) — a **bag** of the matching original tuples. Aggregates then use `commandes.montant`, etc.

> [!question]- Q2: How do you get the top 3 departments by employee count in one nested line?
> **Answer:** `top = LIMIT (ORDER (FOREACH (GROUP emp BY department) GENERATE group AS dep, COUNT(emp) AS nb) BY nb DESC) 3;` — i.e. `GROUP → FOREACH COUNT → ORDER DESC → LIMIT 3`.

> [!question]- Q3: What is the difference between `JOIN a BY k, b BY k` and `JOIN a BY k LEFT, b BY k`?
> **Answer:** The bare `JOIN` is an **inner join** (only matching keys survive). `LEFT` keeps **all rows from the left relation**, even those with no match (e.g. customers with no orders). `CROSS` is a full Cartesian product.

> [!question]- Q4: Which commands trigger computation, and which only inspect?
> **Answer:** **Actions** that compute: `DUMP`, `STORE`. Inspect-only: `DESCRIBE` (schema), `SAMPLE` (a few random tuples). `ILLUSTRATE` and `EXPLAIN` are debugging commands (see §2.1).

> [!question]- Q5: What does `FLATTEN` do, and why is it needed in `FOREACH lines GENERATE FLATTEN(TOKENIZE(line)) AS word;`?
> **Answer:** `TOKENIZE(line)` returns a **bag of words**. `FLATTEN` **unnests that bag** so each word becomes its own tuple/row. Without it you would have one row per line containing a bag, not one row per word.

> [!question]- Q6: Write a per-group filtered aggregate: number of orders ≥ 500 per customer.
> **Answer:**
> ```pig
> nb_big_cmd = FOREACH cmd_client {
>     big_cmd = FILTER commandes BY montant>=500.0;
>     GENERATE group, COUNT(big_cmd.numCmd) AS nb_cmd;
> };
> ```
> The `{ ... }` block is the only way to run several statements per group.

> [!question]- Q7: Why is `LIMIT (ORDER r BY f DESC) N` the top-N idiom, and what does `..` do in `GENERATE nom ..`?
> **Answer:** `ORDER` sorts the whole relation and `LIMIT` keeps the first N — exactly "top N". `nom ..` means field `nom` **and all fields after it**, a range projection.

> [!question]- Q8: In the TP's salary filter, why `DISTINCT (FILTER sal BY ...)` rather than the reverse?
> **Answer:** `FILTER` reduces rows first, then `DISTINCT` removes duplicates from the smaller set. `DISTINCT` returns a relation, so it can wrap `FILTER` — Pig composes operators by nesting.
