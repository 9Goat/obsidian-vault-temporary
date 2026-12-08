---
title: Pig Data Model and Language Basics
type: exam-note
course: Pig and Hive
module: 1 - Pig
status: to-study
confidence: low
source: "course: pig and hive.md"
source_section: "Sections 2.6-2.11"
aliases:
  - Pig Data Model
  - Pig Types
tags:
  - exam-prep
  - pig-and-hive
  - pig
  - pig-latin
---

# Pig Data Model and Language Basics

What a Pig relation actually *is* — types, bags, tuples, schemas — and the rules of the language before you touch an operator. If you cannot say why a bag has no position and why `#` differs from `.`, this is the note to fix first. Operators themselves live in [[03_Pig_Latin_Operators|03: Pig Latin Operators]].

## Contents

- [[#1. Scalar Data Types]]
- [[#2. Complex Data Types]]
- [[#3. Relations and Schemas]]
- [[#4. Field Access]]
- [[#5. Pig Latin Basics]]
- [[#6. Operator Reference Table]]
- [[#7. Active Recall Self-Quiz]]

## 1. Scalar Data Types

> [!info] Definition: Pig scalar types
> Pig has six simple types. Constant strings use **single quotes**; **control characters must be preceded by `\`**.
^def-pig-scalar

| Simple type | Description |
|---|---|
| `Int` | Represents integers. Represented by the interface `java.lang.Integer`. Encoded on **4 bits**, signed. *(sic: the source says "4 bits"; an `Int` is normally 4 bytes.)* |
| `Long` | Represents integers of type long. Represented by `java.lang.Long`. Encoded on **8 signed bits**. |
| `Float` | Denotes real-number data. Represented by `java.lang.Float`. Encoded on **5 bits**. *(as written in the source)* |
| `Double` | Denotes real-number data (double precision). Represented by `java.lang.Double`. Encoded on **8 bits**. |
| `Chararray` | Represents strings or a character array. Represented by `java.lang.String`. Constant strings can be expressed with single quotes. Control characters must be preceded by `\`. |
| `Bytearray` | Represents a byte array. Represented by a Java class `DataByteArray`, which encapsulates a byte array (`byte[]`). |

> [!warning] Exam Trap: the bit widths are wrong in the source
> The slide says `Int` = 4 bits, `Long` = 8 bits, `Float` = 5 bits, `Double` = 8 bits. Real Java widths are **32 / 64 / 32 / 64 bits**. Learn the **mapping to Java interfaces** (`Integer`, `Long`, `Float`, `Double`, `String`, `DataByteArray`) — that part is correct — and flag the widths as a typo if asked to correct the slide.

---

## 2. Complex Data Types

> [!info] Definition: Pig complex types
> - **`Map`** — `Map [key1#val1,…..key2#val2]`: a map composed of a **key and a value**.
> - **`Tuple`** — `Tuple (field1,…..,fieldn)`: an **ordered** collection.
> - **`Bag`** — `Bag {tuple1, … , tuplen}`: an **unordered** collection of tuples, i.e., **the notion of position is not supported**.
^def-pig-complex

> [!warning] Exam Trap: ordered vs. unordered
> A **tuple** is ordered (you can index its fields); a **bag** is unordered and **you cannot address its elements by position**. This single fact explains why there is no syntax for accessing fields of a bag.

---

## 3. Relations and Schemas

> [!info] Definition: Relation
> A **relation** is a **bag of tuples**. Relations in Pig **do not require** every tuple to contain the same number of fields, **nor** that fields in the same position (column) have the same type.
^def-relation

> **Diagram Explanation (Slide 12):** Pig's data model is nested: a **Relation** is an outer **Bag** containing multiple **Tuples** (rows), and each **Tuple** is an ordered sequence of **Fields** (`Champs`).

```mermaid
flowchart LR
    R["Relation"] --> B["Bag"]
    B --> T1["Tuple 1"]
    B --> T2["Tuple 2"]
    B --> T3["Tuple 3"]
    T2 --> F1["Champs 1"]
    T2 --> F2["Champs 2"]
    T2 --> F3["Champs 3"]
```

> [!info] Definition: Relation schema
> The list of fields of a relation is called a **schema**. It is an **n-tuple**, written `(name1:type1, name2:type2, ...)`.
^def-schema

Example — a relation of employees has the schema:

```pig
(id:long, nom:chararray, prenom:chararray, photo:bytearray, ancienneté:int, salaire:float)
```

> [!warning] Exam Trap: Pig is schema-on-read, not a table
> Unlike an RDBMS, a Pig **relation has no enforced schema**: tuples can have different arities and different types in the same column. The `AS (...)` clause is just a *declaration* used to name/type fields for convenience.

---

## 4. Field Access

Accessing the fields of a relation:

- **By plain name**.
- **By position**: `$0` designates the **first** field, `$1` the **second**, and so on.
- **When the relation is ambiguous**: `relation.champ` (`champ` = field).
- **When a field is a tuple**: elements are named `relation.champ.element`.
  - Example: `segments.P1.z1`
- **When a field is a map**: elements are named `relation.champ#element`.
  - Example: `heros.infos#metier`
- **There is no syntax for accessing fields of type bag.**

> [!warning] Exam Trap: the three access operators
> `.` navigates into a **tuple** (`segments.P1.z1`), `#` indexes into a **map** (`heros.infos#metier`), `::` disambiguates fields after a **JOIN** (`airports::country`). Mixing them up is the single most common Pig syntax error in TDs.

---

## 5. Pig Latin Basics

- **Comments** are placed between `/*...*/` or from `--` to the end of the line.
- A Pig Latin program is a **succession of statements**. All must be **terminated by `;`**.
- **No variables, nor functions/procedures** (in the user sense).
- The result of **each Pig statement is a relation**.

> [!info] Definition: Statement anatomy
> `sortie = INSTRUCTION entree PARAMETRES ...;` (`sortie` = output, `entree` = input, `PARAMETRES` = parameters). In other words: `output = OPERATOR input ARGS;`
^def-pig-statement

> [!info] Definition: The 3 phases of every Pig script
> A program always has three phases:
> 1. **Loading** with `LOAD`.
> 2. A **succession of relation transformations**.
> 3. **Retrieving the result** with `DUMP` or `STORE`.
^def-pig-script-phases

---

## 6. Operator Reference Table

| Operator | Description | Example |
|---|---|---|
| `LOAD` | Loads data from the file system or HDFS storage into a Pig relation. | `A = LOAD 'student' AS (name:chararray, age:int);` |
| `FOREACH` | Generates data transformations based on columns of data. | `B = FOREACH A GENERATE name;` |
| `FILTER` | Selects tuples from a relation based on a condition. | `C = FILTER A by age>20;` |
| `JOIN` | Always performs an **inner join**. | `D = JOIN A by name , B by name;` |
| `ORDER BY` | Sorts a relation based on one or more fields. | `E = ORDER A by age;` |
| `STORE` | Saves results to the file system. | `X = STORE D into 'output'` |

> [!note] `ORDER` vs. `ORDER BY`
> The reference table's left column says `ORDER BY`, but real Pig Latin uses **`ORDER ... BY`** (`E = ORDER A BY age;`). Write `ORDER A BY age;`, not `ORDER BY A age`.

---

## 7. Active Recall Self-Quiz

> [!question]- Q1: A relation is a bag of tuples. What does that imply about accessing its columns by position, and why?
> **Answer:** You **can** index tuple fields by position (`$0`, `$1`) because tuples are ordered. But a **bag is unordered**, so there is **no syntax to access bag elements by position** — you must `FLATTEN` a bag to turn it into rows first.

> [!question]- Q2: Given `segments.P1.z1` and `heros.infos#metier`, what type is each field, and which operator accesses which?
> **Answer:** `segments.P1` is a **tuple**, so `.z1` navigates into it (dot = tuple). `heros.infos` is a **map**, so `#metier` indexes the map by key (hash = map).

> [!question]- Q3: Map each Pig scalar type to its Java interface.
> **Answer:** `Int` → `java.lang.Integer`, `Long` → `java.lang.Long`, `Float` → `java.lang.Float`, `Double` → `java.lang.Double`, `Chararray` → `java.lang.String`, `Bytearray` → `DataByteArray` (wrapping `byte[]`).

> [!question]- Q4: Is a Pig relation schema-enforced like an RDBMS table?
> **Answer:** **No.** A relation is a bag of tuples and tuples may differ in arity and in the type of the same column. The `AS (...)` clause is only a **declaration** for naming and typing fields.

> [!question]- Q5: What is the exact anatomy of a Pig Latin statement, and how must it end?
> **Answer:** `sortie = INSTRUCTION entree PARAMETRES ...;` — i.e. `output = OPERATOR input ARGS;` — and **every statement must end with `;`**. There are no user variables, functions or procedures.

> [!question]- Q6: Which access operator disambiguates fields after a JOIN, and why is it needed?
> **Answer:** **`::`** (e.g. `airports::country`). After a join both relations are in scope, so a bare field name is ambiguous.
