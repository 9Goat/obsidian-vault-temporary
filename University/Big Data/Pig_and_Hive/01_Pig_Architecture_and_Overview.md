---
title: Pig Architecture and Overview
type: exam-note
course: Pig and Hive
module: 1 - Pig
status: to-study
confidence: low
source: "course: pig and hive.md"
source_section: "Sections 1 and 2.1-2.5"
aliases:
  - Pig Architecture
  - Pig Overview
tags:
  - exam-prep
  - pig-and-hive
  - pig
  - hadoop
---

# Pig Architecture and Overview

Why Pig exists, what it is made of, and how a Pig Latin script travels from a text file to a running MapReduce job. This note is **architecture only** — the engine pipeline, the two modules, the execution modes and the tools. The language you write on top of it is in [[02_Pig_Data_Model_and_Language_Basics|02: Pig Data Model and Language Basics]] and [[03_Pig_Latin_Operators|03: Pig Latin Operators]].

## Contents

- [[#1. Motivation - Limits of Plain MapReduce]]
- [[#2. What Pig Is]]
- [[#3. The Two Pig Modules]]
- [[#4. Pig Compilation Architecture]]
- [[#5. Execution Modes and Tools]]
- [[#6. Active Recall Self-Quiz]]

## 1. Motivation - Limits of Plain MapReduce

MapReduce works, but writing it directly has real friction:

- **MapReduce programs with Java**
  - Large **number of lines of code** for even simple logic.
- **MapReduce programs with Python**
  - Streaming mode: **difficulty in setting up complex programs**.
- **SQL background**
  - SQL is a **widespread standard**.
  - It lets you **leverage existing resources**:
    - Existing **code**.
    - Existing **engineers/developers** who already think in SQL.

> [!info] The gap Pig fills
> Pig gives you a middle ground: useful data processing **without suffering the complexity of Java**, expressed in a scripting language that the engine translates into MapReduce.

---

## 2. What Pig Is

> [!info] Definition: Apache Pig
> Apache Pig is software **originally created by Yahoo! in 2006** that lets you write useful data processing **without suffering the complexity of Java**. Its goal is to make **Hadoop accessible to scientific non-computer-scientists** — physicists, statisticians, mathematicians, etc. It became an **Apache project in 2007** (http://pig.apache.org).
^def-pig

Key facts:

- Pig offers a scripting language called **Pig Latin**, described as a **"Data Flow Language"**.
- Pig **translates Pig Latin scripts into MapReduce jobs**.
- Pig **can be embedded in other languages**.
- Pig uses data from **many sources**, including **structured and unstructured** data.
- Pig **stores results in Hadoop's HDFS** file system.

---

## 3. The Two Pig Modules

> [!abstract] Pig = Pig Latin + Pig Engine
> Pig is made up of **2 modules**:
> - **Pig Latin:** a **high-level procedural language**.
> - **Pig Engine:** automatically **parses, optimizes and executes** Pig Latin scripts as a **series of MapReduce jobs** within a Hadoop cluster.
^def-pig-modules

---

## 4. Pig Compilation Architecture

- 🔍 **Query Parser:** Checks syntax and verifies that relations and fields exist.
- 🛡️ **Semantic Checking:** Verifies types and confirms that operations are logically valid.
- ⚙️ **Logical Optimizer:** Reorders or simplifies operations (e.g., pushing `FILTER` operations earlier to reduce data size).
- 🔄 **Logical-to-Physical Translator:** Converts the abstract logical plan into physical physical operators.
- 🚜 **Physical-to-MapReduce Translator:** Translates the physical plan into actual MapReduce `Map`, `Combine`, and `Reduce` jobs ready to submit to the cluster.

The same pipeline as a flow:

```mermaid
flowchart TD
    A["Pig Latin script"] --> B["1. Query parser"]
    B --> C["2. Semantic checking"]
    C --> D["3. Logical optimizer"]
    D --> E["4. Logical to physical translator"]
    E --> F["5. Physical to MapReduce translator"]
    F -->|"Launch on the Hadoop cluster"| G["Hadoop Cluster"]
```

> [!tip] Memorize the five stages in order
> **Parse → Semantic check → Logical optimize → Logical→Physical → Physical→MapReduce.** The engine never runs Pig Latin directly; it always emits MapReduce jobs. This is exactly why `EXPLAIN` shows you three plans (logical, physical, MapReduce) — see [[03_Pig_Latin_Operators#2.1 Debugging and inspection commands|EXPLAIN]].

---

## 5. Execution Modes and Tools

> [!info] Definition: The two Pig modes
> - **Local mode** — `pig -x local`
>   - **Test mode** on the local machine.
>   - **No Hadoop or HDFS** involved.
> - **MapReduce mode** — `pig -x mapreduce`
>   - Runs **MapReduce jobs in the background**.
>   - Operates on data that **exists in HDFS**.
^def-pig-modes

There are **3 tools** to run Pig:

- **Grunt** (written "Grub" in the source): an **interactive CLI**.
- Running a **`.pig` script** file.
- The **Java API**.

> [!warning] Exam Trap: local vs. mapreduce paths
> In **local mode**, paths are interpreted on the **local file system**, *not* HDFS. In **MapReduce mode**, paths resolve against **HDFS**. Running `pig -x local` on a script that expects an HDFS path is a classic silent failure. (Source: TP Pig §2.2.)
^trap-pig-modes

### 5.1 Running a script file

A script is written with a text editor:

```pig
/* idusers.pig */
A = load 'passwd' using PigStorage(':'); -- load the passwd file
B = foreach A generate $0 as id; -- extract the user IDs
store B into 'id.out'; -- write the results to a file name id.out
```

Then run it:

```bash
pig idusers.pig
```

### 5.2 The interactive Grunt shell

The shell accepts **Pig Latin and HDFS commands**:

```
pig
…connecting to…
grunt> lines = LOAD './shakespeare.txt' AS (line: chararray);
grunt> DESCRIBE lines;
lines: {line: chararray}
```

> [!note] Source note
> Slide 9 (a Java API example) was excluded from the source material by the author, so this note covers modes, Grunt and script files only.

---

## 6. Active Recall Self-Quiz

> [!question]- Q1: Why was Pig created, and for whom?
> **Answer:** Created by **Yahoo! in 2006** (Apache in 2007) to make **Hadoop accessible to scientific non-computer-scientists** (physicists, statisticians, mathematicians). It removes the **complexity of Java** and the setup pain of Python streaming, while letting SQL-literate people reuse their skills.

> [!question]- Q2: Name the five stages of the Pig Engine in order, and say what the last one outputs.
> **Answer:** Query **parser** → **semantic checking** → **logical optimizer** → **logical-to-physical translator** → **physical-to-MapReduce translator**. The last stage outputs **MapReduce jobs**, which are launched on the Hadoop cluster.

> [!question]- Q3: You run a script with `pig -x local` but it fails to find a file that definitely exists in HDFS. Why?
> **Answer:** In **local mode** paths are resolved on the **local file system**, with **no Hadoop/HDFS**. The file only exists in HDFS, so local mode cannot see it. Use `pig -x mapreduce` to operate on HDFS.

> [!question]- Q4: Contrast Pig Latin and the Pig Engine in one sentence each.
> **Answer:** **Pig Latin** is a **high-level procedural / data-flow language** you write. The **Pig Engine** automatically **parses, optimizes and executes** those scripts as a **series of MapReduce jobs** on a Hadoop cluster.

> [!question]- Q5: Which three tools can run Pig, and which one is interactive?
> **Answer:** **Grunt** (interactive CLI), running a **`.pig` script** file, and the **Java API**. Grunt is the interactive one.

> [!question]- Q6: Does Pig store its results in a database? Where?
> **Answer:** No — Pig **stores results in Hadoop's HDFS**, not in a database. It can read **structured and unstructured** data from many sources.
