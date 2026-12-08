# Pig: Getting Started with the Hadoop Ecosystem

*Source: `hhmida_github_io-Pig_-_Débuter_avec_lécosystème_Hadoop-1.pdf` (12 pages). Original web page: hhmida.github.io/tp-hadoop/pig.html. Author: Hmida Hmida. Original title: "Pig - Débuter avec l'écosystème Hadoop".*

> **[Diagram / Visual — (p. 1)]:** Logo at the top of the page: a cartoon pig with a pink face, wearing blue overalls and purple shoes, standing next to the text "Apache Pig".

---

## 1 Pig: First Example: Wordcount

(p. 1)

We reuse the word-counting example used in the MapReduce workshop to solve it with the Pig Latin language.

### 1.1 Structure of a Pig Script

(p. 1)

A Pig script has 3 phases:

```
1. Loading the data with LOAD
2. A series of transformations
3. Displaying or saving the results
```

### 1.2 Wordcount in the Interactive Grunt Shell

(pp. 1-2)

Launch the virtual machine and access Pig in interactive mode from the terminal:

```bash
pig -x mapreduce
```

You will then be redirected to the grunt shell:

```
grunt>
```

Load the file `shakespeare.txt`:

```pig
lines = LOAD './shakespeare.txt' AS (line: chararray);
```

This loads the content of the file from HDFS, in the form of a bag of chararray, into the variable `lines`.

Split each line into words:

```pig
words = FOREACH lines GENERATE FLATTEN(TOKENIZE(line)) AS word;
```

**`TOKENIZE`**: split the line into a bag of words. **`FLATTEN`**: transform the bag into individual words.

Create a group for each word:

```pig
word_groups = GROUP words BY word;
```

Count the elements of each group:

```pig
word_count = FOREACH word_groups GENERATE COUNT(words) AS count, group;
```

Sort by number of occurrences:

```pig
ordered_word_count = ORDER word_count BY count DESC;
```

Save to HDFS:

```pig
STORE ordered_word_count INTO './word_count_result';
```

### 1.3 Monitoring the MapReduce Job and Viewing the Result

(p. 2)

After this statement is submitted, Pig creates a MapReduce job. Check the progress at http://localhost:8088

> **[Diagram / Visual — (p. 2)]:** A screenshot of a Firefox browser running inside an Oracle VirtualBox virtual machine ("BDTools [En fonction] - Oracle VM VirtualBox"), showing the Hadoop YARN "All Applications" page at `127.0.0.1:8088/cluster`. The top part shows tables of "Cluster Metrics" (apps submitted 1, apps pending 1, apps running 0, apps completed 0, containers running 0, memory used 0 B, memory total 4 GB, memory reserved 0 B, VCores total 8, active nodes 1, among others), "User Metrics for dr.who" (all zeros) and "Scheduler Metrics" (Fair Scheduler, scheduling resource type [MEMORY, CPU], minimum allocation `<memory:512, vCores:1>`). The bottom shows the applications table with one entry: ID `application_1663160924905_0001`, User `uti`, Name `PigLatin:DefaultJobName`, Application Type `MAPREDUCE`, Queue `root.uti`, StartTime `Wed Sep 14 15:49:45 +0200 2022`, State `ACCEPTED`, FinalStatus `UNDEFINED`, and a progress bar. "Showing 1 to 1 of 1 entries". Takeaway: the submitted Pig script appears as a MapReduce application in YARN.

A folder `word_count_result` is created, where files `part-r-????` contain the numbers of occurrences associated with the words of the file.

Display the result:

```bash
hadoop fs -cat word_count_result/part-r-* | more
```

You can also use the HDFS web interface to display the result in the folder `word_count_result`.

---

## 2 Running a Pig Script

(pp. 2-3)

### 2.1 Running wordcount.pig in MapReduce Mode

(pp. 2-3)

To run the previous example, create a file `wordcount.pig` with a text editor (geany) containing the following code:

```pig
lines = LOAD './shakespeare.txt' AS (line: chararray);
words = FOREACH lines GENERATE FLATTEN(TOKENIZE(line)) AS word;
word_groups = GROUP words BY word;
word_count = FOREACH word_groups GENERATE COUNT(words) AS count, group;
ordered_word_count = ORDER word_count BY count DESC;
STORE ordered_word_count INTO './word_count_result';
```

Run the script with the following command:

```bash
pig -x mapreduce wordcount.pig
```

### 2.2 Testing in Local Mode

(p. 3)

> **Local mode:** Before launching a Pig script, it is recommended to test it locally. This is possible with the following command:
>
> ```bash
> pig -x local wordcount.pig
> ```
>
> **Warning:** in this execution mode, paths are interpreted on the local file system and not on HDFS.

---

## 3 Pig Instructions by Example

(pp. 3-4)

### 3.1 Preparing the Data

(p. 3)

1. Create a `demo` folder: `mkdir ~/demo`
2. Download the CSV files into `/home/uti/demo`: *(the download links are not present in the extracted PDF text)*
3. Send the data to HDFS:

```bash
hadoop fs -put /home/uti/demo
```

### 3.2 Loading Without a Schema and Limiting the Tuples

(p. 3)

Load data without a schema from a CSV file with `,` as separator. Then limit the number of tuples to 10.

```pig
e1 = LOAD '/user/uti/demo/employee.csv' USING PigStorage (',');
e1_sample = limit e1 10;
dump e1_sample;
```

### 3.3 Loading With a Schema

(p. 3)

```pig
emp = LOAD '/user/uti/demo/employee.csv' USING PigStorage (',')
as (eid:chararray,fname:chararray,lname:chararray,department:chararray);
emp_sample = limit emp 10;
dump emp_sample;
```

### 3.4 Projection

(p. 3)

```pig
emp = LOAD '/user/uti/demo/employee.csv' USING PigStorage (',')
as (eid:chararray,fname:chararray,lname:chararray,department:chararray);
emp_proj = FOREACH emp GENERATE $1, lname;
emp_sample = limit emp_proj 10;
dump emp_sample;
```

### 3.5 Filtering: Employees Paid Between 5000 and 7000

(p. 4)

Filtering to get the employees (without duplicates) who received a salary between 5000 and 7000:

```pig
sal = LOAD '/user/uti/demo/salary.csv' USING PigStorage (',') as
(salary_id:chararray,employ_id:chararray,payment:double,p_date:datetime);
above_5k_7k = DISTINCT (FILTER sal BY payment >= 5000 AND payment <= 7000);
emp_sample = limit above_5k_7k 10;
dump emp_sample;
```

### 3.6 Number of Employees per Department and Top 3 Departments

(p. 4)

Number of employees per department, displaying the 3 largest departments:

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

### 3.7 Join: Department Name of Each Employee

(p. 4)

Join: find the department name of each employee:

```pig
emp = LOAD '/user/uti/demo/employee.csv' USING PigStorage (',') as
(emp_id:chararray,fname:chararray,lname:chararray,dept_id:chararray);
dep = LOAD '/user/uti/demo/department.csv' USING PigStorage (',') as
(dept_id:chararray,dept_name:chararray);
dep_emp = LIMIT (FOREACH (JOIN emp by (dept_id), dep by (dept_id)) GENERATE fname, lname, dept_name) 3;
DUMP dep_emp;
```

---

## 4 Testing and Performance

(pp. 4-11)

### 4.1 The DESCRIBE Command

(p. 4)

It displays the schema of a relation.

Example:

```
grunt> lines = LOAD './shakespeare.txt' AS (line: chararray);
grunt> words = FOREACH lines GENERATE FLATTEN(TOKENIZE(line)) AS word;
grunt> word_groups = GROUP words BY word;
grunt> word_count = FOREACH word_groups GENERATE COUNT(words) AS count, group;
grunt> DESCRIBE lines;
lines: {line: chararray}
grunt> DECRIBE word_groups;
word_groups: {group: chararray,words: {word: chararray}}
grunt> DESCRIBEvword_count;
word_count: {count: long,group: chararray}
```

*(sic: the source contains the typos `DECRIBE` and `DESCRIBEvword_count`; the correct commands are `DESCRIBE word_groups;` and `DESCRIBE word_count;`.)*

### 4.2 The ILLUSTRATE Command

(pp. 5-6)

This Pig command shows the different transformations performed on the data.

```pig
ILLUSTRATE relation|-script <nom_script>
```

*(`nom_script` = script name.)*

Example: (source http://pig.apache.org)

```
grunt> cat visits.txt
Amy yahoo.com 19990421
Fred harvard.edu 19991104
Amy cnn.com 20070218
Frank nba.com 20070305
Fred berkeley.edu 20071204
Fred stanford.edu 20071206
grunt> cat visits.pig
visits = LOAD 'visits.txt' AS (user, url, timestamp);
recent_visits = FILTER visits BY timestamp >= '20071201';
historical_visits = FILTER visits BY timestamp <= '20000101';
DUMP recent_visits;
DUMP historical_visits;
STORE recent_visits INTO 'recent';
STORE historical_visits INTO 'historical';
grunt> exec visits.pig
(Fred,berkeley.edu,20071204)
(Fred,stanford.edu,20071206)
(Amy,yahoo.com,19990421)
(Fred,harvard.edu,19991104)
grunt> illustrate -script visits.pig
```

Output of `illustrate -script visits.pig`:

```
------------------------------------------------------------------------
| visits | user: bytearray | url: bytearray | timestamp: bytearray |
------------------------------------------------------------------------
| | Amy | yahoo.com | 19990421 |
| | Fred | stanford.edu | 20071206 |
------------------------------------------------------------------------

-------------------------------------------------------------------------------
| recent_visits | user: bytearray | url: bytearray | timestamp: bytearray |
-------------------------------------------------------------------------------
| | Fred | stanford.edu | 20071206 |
-------------------------------------------------------------------------------

-----------------------------------------------------------------------------------
| Store : recent_visits | user: bytearray | url: bytearray | timestamp: bytearray |
-----------------------------------------------------------------------------------
| | Fred | stanford.edu | 20071206 |
-----------------------------------------------------------------------------------

-----------------------------------------------------------------------------------
| historical_visits | user: bytearray | url: bytearray | timestamp: bytearray |
-----------------------------------------------------------------------------------
| | Amy | yahoo.com | 19990421 |
-----------------------------------------------------------------------------------

-----------------------------------------------------------------------------------
| Store : historical_visits | user: bytearray | url: bytearray | timestamp: bytearray |
-----------------------------------------------------------------------------------
| | Amy | yahoo.com | 19990421 |
-----------------------------------------------------------------------------------
```

*(Long separator and row lines wrapped across two lines in the PDF; they are reassembled here.)*

### 4.3 The EXPLAIN Command

(pp. 6-10)

Displays the logical and physical execution plans and the MapReduce phases.

```pig
EXPLAIN relation|-script <nom_script> [-out chemin] [-dot|-xml]
```

*(`chemin` = path.)*

Example:

```
grunt> EXPLAIN -script wordcount.pig -out explain_wordcount.txt
```

The resulting file `explain_wordcount.txt` contains:

#### 4.3.1 EXPLAIN Output: New Logical Plan

(pp. 6-7)

```
#-----------------------------------------------
# New Logical Plan:
#-----------------------------------------------
ordered_word_count: (Name: LOStore Schema: count#112:long,group#109:chararray)
|
|---ordered_word_count: (Name: LOSort Schema: count#112:long,group#109:chararray)
|   |
|   count:(Name: Project Type: long Uid: 112 Input: 0 Column: 0)
|
|---word_count: (Name: LOForEach Schema: count#112:long,group#109:chararray)
    |   |
    |   (Name: LOGenerate[false,false] Schema: count#112:long,group#109:chararray)ColumnPrune:OutputUids=[112, 109]ColumnPrune:InputUids=[109, 110]
    |   |   |
    |   |   (Name: UserFunc(org.apache.pig.builtin.COUNT) Type: long Uid: 112)
    |   |   |
    |   |   |---words:(Name: Project Type: bag Uid: 110 Input: 0 Column: (*))
    |   |   |
    |   |   group:(Name: Project Type: chararray Uid: 109 Input: 1 Column: (*))
    |   |
    |   |---words: (Name: LOInnerLoad[1] Schema: word#109:chararray)
    |   |
    |   |---(Name: LOInnerLoad[0] Schema: group#109:chararray)
    |
    |---word_groups: (Name: LOCogroup Schema: group#109:chararray,words#110:bag{#114:tuple(word#109:chararray)})
        |   |
        |   word:(Name: Project Type: chararray Uid: 109 Input: 0 Column: 0)
        |
        |---words: (Name: LOForEach Schema: word#118:chararray)
            |   |
            |   (Name: LOGenerate[true] Schema: word#118:chararray)
            |   |   |
            |   |   (Name: UserFunc(org.apache.pig.builtin.TOKENIZE) Type: bag Uid: 116)
            |   |   |
            |   |   |---(Name: Cast Type: chararray Uid: 98)
            |   |       |
            |   |       |---line:(Name: Project Type: bytearray Uid: 98 Input: 0 Column: (*))
            |   |
            |   |---(Name: LOInnerLoad[0] Schema: line#98:bytearray)
            |
            |---lines: (Name: LOLoad Schema: line#98:bytearray)RequiredFields:null
```

> **Note on layout:** The PDF text extraction flattened the leading indentation of the plan's tree lines. The tree nesting above is reconstructed from the order of the lines. The node names, schemas, Uids and text are verbatim.

#### 4.3.2 EXPLAIN Output: Physical Plan

(pp. 7-8)

```
#-----------------------------------------------
# Physical Plan:
#-----------------------------------------------
ordered_word_count: Store(hdfs://master.cluster.virt:8020/user/uti/word_count_result:org.apache.pig.builtin.PigStorage) - scope-18
|
|---ordered_word_count: POSort[bag]() - scope-17
    |   |
    |   Project[long][0] - scope-16
    |
    |---word_count: New For Each(false,false)[bag] - scope-15
        |   |
        |   POUserFunc(org.apache.pig.builtin.COUNT)[long] - scope-11
        |   |
        |   |---Project[bag][1] - scope-10
        |   |
        |   Project[chararray][0] - scope-13
        |
        |---word_groups: Package(Packager)[tuple]{chararray} - scope-7
            |
            |---word_groups: Global Rearrange[tuple] - scope-6
                |
                |---word_groups: Local Rearrange[tuple]{chararray}(false) - scope-8
                    |   |
                    |   Project[chararray][0] - scope-9
                    |
                    |---words: New For Each(true)[bag] - scope-5
                        |   |
                        |   POUserFunc(org.apache.pig.builtin.TOKENIZE)[bag] - scope-3
                        |   |
                        |   |---Cast[chararray] - scope-2
                        |       |
                        |       |---Project[bytearray][0] - scope-1
                        |
                        |---lines: Load(hdfs://master.cluster.virt:8020/user/uti/shakespeare.txt:org.apache.pig.builtin.PigStorage) - scope-0
```

#### 4.3.3 EXPLAIN Output: MapReduce Plan

(pp. 8-10)

```
#--------------------------------------------------
# Map Reduce Plan
#--------------------------------------------------
MapReduce node scope-19
Map Plan
word_groups: Local Rearrange[tuple]{chararray}(false) - scope-53
|   |
|   Project[chararray][0] - scope-55
|
|---word_count: New For Each(false,false)[bag] - scope-42
    |   |
    |   Project[chararray][0] - scope-43
    |   |
    |   POUserFunc(org.apache.pig.builtin.COUNT$Initial)[tuple] - scope-44
    |   |
    |   |---Project[bag][1] - scope-45
    |
    |---Pre Combiner Local Rearrange[tuple]{Unknown} - scope-56
        |
        |---words: New For Each(true)[bag] - scope-5
            |   |
            |   POUserFunc(org.apache.pig.builtin.TOKENIZE)[bag] - scope-3
            |   |
            |   |---Cast[chararray] - scope-2
            |       |
            |       |---Project[bytearray][0] - scope-1
            |
            |---lines: Load(hdfs://master.cluster.virt:8020/user/uti/shakespeare.txt:org.apache.pig.builtin.PigStorage) - scope-0--------
Combine Plan
word_groups: Local Rearrange[tuple]{chararray}(false) - scope-57
|   |
|   Project[chararray][0] - scope-59
|
|---word_count: New For Each(false,false)[bag] - scope-46
    |   |
    |   Project[chararray][0] - scope-47
    |   |
    |   POUserFunc(org.apache.pig.builtin.COUNT$Intermediate)[tuple] - scope-48
    |   |
    |   |---Project[bag][1] - scope-49
    |
    |---word_groups: Package(CombinerPackager)[tuple]{chararray} - scope-52--------
Reduce Plan
Store(hdfs://master.cluster.virt:8020/tmp/temp-483208883/tmp-1292167423:org.apache.pig.impl.io.InterStorage) - scope-20
|
|---word_count: New For Each(false,false)[bag] - scope-15
    |   |
    |   POUserFunc(org.apache.pig.builtin.COUNT$Final)[long] - scope-11
    |   |
    |   |---Project[bag][1] - scope-50
    |   |
    |   Project[chararray][0] - scope-13
    |
    |---word_groups: Package(CombinerPackager)[tuple]{chararray} - scope-7--------
Global sort: false
----------------
MapReduce node scope-22
Map Plan
ordered_word_count: Local Rearrange[tuple]{tuple}(false) - scope-26
|   |
|   Constant(all) - scope-25
|
|---New For Each(false)[tuple] - scope-24
    |   |
    |   Project[long][0] - scope-23
    |
    |---Load(hdfs://master.cluster.virt:8020/tmp/temp-483208883/tmp-1292167423:org.apache.pig.impl.builtin.RandomSampleLoader('org.apache.pig.impl.io.InterStorage','100')) - scope-21--------
Reduce Plan
Store(hdfs://master.cluster.virt:8020/tmp/temp-483208883/tmp569443691:org.apache.pig.impl.io.InterStorage) - scope-35
|
|---New For Each(false)[tuple] - scope-34
    |   |
    |   POUserFunc(org.apache.pig.impl.builtin.FindQuantiles)[tuple] - scope-33
    |   |
    |   |---Project[tuple][*] - scope-32
    |
    |---New For Each(false,false)[tuple] - scope-31
        |   |
        |   Constant(-1) - scope-30
        |   |
        |   Project[bag][1] - scope-28
        |
        |---Package(Packager)[tuple]{chararray} - scope-27--------
Global sort: false
Secondary sort: true
----------------
MapReduce node scope-37
Map Plan
ordered_word_count: Local Rearrange[tuple]{long}(false) - scope-38
|   |
|   Project[long][0] - scope-16
|
|---Load(hdfs://master.cluster.virt:8020/tmp/temp-483208883/tmp-1292167423:org.apache.pig.impl.io.InterStorage) - scope-36--------
Reduce Plan
ordered_word_count: Store(hdfs://master.cluster.virt:8020/user/uti/word_count_result:org.apache.pig.builtin.PigStorage) - scope-18
|
|---New For Each(true)[tuple] - scope-41
    |   |
    |   Project[bag][1] - scope-40
    |
    |---Package(LitePackager)[tuple]{long} - scope-39--------
Global sort: true
Quantile file: hdfs://master.cluster.virt:8020/tmp/temp-483208883/tmp569443691
----------------
```

> **Note on layout:** As for the logical plan, the leading indentation of the tree lines is reconstructed from line order, and PDF line wraps inside long paths (e.g., `org.apache.pig.builtin.PigStorage`, `tmp-1292167423`) are rejoined. All identifiers and scope numbers are verbatim.

### 4.4 Generating an Execution Graph

(pp. 10-11)

To get an execution graph:

```
grunt> EXPLAIN -script wordcount.pig -out explain_wordcount.dot -dot
```

Then convert the `.dot` file to PNG:

```bash
apt install graphviz -y
dot -Tpng -out explain_wordcount.png explain_wordcount.dot
```

Which gives:

> **[Diagram / Visual — (p. 11)]:** A tall vertical flow graph (Graphviz output of the logical plan of the wordcount script), read from top to bottom, with arrows between stages: (1) a grey box "LOLoad"; (2) a large box "LOForEach" containing "LOInnerLoad" followed by an inner box "LOGenerate" that contains the chain "Project0:(*)" → "Cast" → "UserFunc"; (3) a box "LOCogroup" containing an inner box with "Project0:0"; (4) a second large box "LOForEach" containing two "LOInnerLoad" boxes feeding an inner box "LOGenerate", which contains "Project0:(*)" → "UserFunc" and a separate "Project1:(*)"; (5) a box "LOSort" containing "Project0:0"; (6) a grey box "LOStore". Takeaway: the wordcount script's logical plan is Load → ForEach (tokenize/flatten) → Group (cogroup) → ForEach (count) → Sort → Store.

---

## 5 Pig Latin References

(p. 11)

For a complete reference of the Pig Latin language, go to the documentation page ("ici" = here, a link in the original page).

Here is also a cheat sheet of the language: "Open in a new tab" *(a link to an embedded memo; its content is not present in the PDF)*.

---

## 6 Exercise: Credit Loan Dataset

(p. 12)

### 6.1 Exercise Datasets

(p. 12)

Dataset fields:

| Field | Description |
|---|---|
| `person_age` | age of the customer |
| `person_income` | annual income of the customer |
| `person_home_ownership` | home ownership: OWN, RENT, MORTGAGE |
| `person_emp_length` | duration in months of the credit *(as written in the source)* |
| `loan_intent` | purpose of the credit (MEDICAL, EDUCATION, PERSONAL, ...) |
| `loan_grade` | A, B, C, D |
| `loan_amnt` | amount of the credit |
| `loan_int_rate` | interest rate |
| `loan_status` | status of the credit (1: not repaid, 0: repaid) |
| `loan_percent_income` | percentage of the credit amount relative to income |
| `cb_person_default_on_file` | Y/N |
| `cb_person_cred_hist_length` | history (number of credits) |

### 6.2 Exercise: Work to Do

(p. 12)

Answer the following questions with Pig.

1. Compute the total amount and the average duration of the unpaid (not repaid) loans.
2. Compute the percentage of repaid and not repaid loans.
3. What is the distribution of the different home ownership statuses?
4. Which are the 3 most requested loan purposes?
5. Compute the percentage of repaid and not repaid loans by purpose, then by grade.

---

## Table of Contents

*A hands-on Pig lab that walks through a wordcount example, running Pig scripts, common Pig Latin operations on employee data, the DESCRIBE/ILLUSTRATE/EXPLAIN debugging tools, and a loan-dataset exercise.*

- [Pig: Getting Started with the Hadoop Ecosystem](#pig-getting-started-with-the-hadoop-ecosystem)
  - [1 Pig: First Example: Wordcount](#1-pig-first-example-wordcount)
    - [1.1 Structure of a Pig Script](#11-structure-of-a-pig-script)
    - [1.2 Wordcount in the Interactive Grunt Shell](#12-wordcount-in-the-interactive-grunt-shell)
    - [1.3 Monitoring the MapReduce Job and Viewing the Result](#13-monitoring-the-mapreduce-job-and-viewing-the-result)
  - [2 Running a Pig Script](#2-running-a-pig-script)
    - [2.1 Running wordcount.pig in MapReduce Mode](#21-running-wordcountpig-in-mapreduce-mode)
    - [2.2 Testing in Local Mode](#22-testing-in-local-mode)
  - [3 Pig Instructions by Example](#3-pig-instructions-by-example)
    - [3.1 Preparing the Data](#31-preparing-the-data)
    - [3.2 Loading Without a Schema and Limiting the Tuples](#32-loading-without-a-schema-and-limiting-the-tuples)
    - [3.3 Loading With a Schema](#33-loading-with-a-schema)
    - [3.4 Projection](#34-projection)
    - [3.5 Filtering: Employees Paid Between 5000 and 7000](#35-filtering-employees-paid-between-5000-and-7000)
    - [3.6 Number of Employees per Department and Top 3 Departments](#36-number-of-employees-per-department-and-top-3-departments)
    - [3.7 Join: Department Name of Each Employee](#37-join-department-name-of-each-employee)
  - [4 Testing and Performance](#4-testing-and-performance)
    - [4.1 The DESCRIBE Command](#41-the-describe-command)
    - [4.2 The ILLUSTRATE Command](#42-the-illustrate-command)
    - [4.3 The EXPLAIN Command](#43-the-explain-command)
      - [4.3.1 EXPLAIN Output: New Logical Plan](#431-explain-output-new-logical-plan)
      - [4.3.2 EXPLAIN Output: Physical Plan](#432-explain-output-physical-plan)
      - [4.3.3 EXPLAIN Output: MapReduce Plan](#433-explain-output-mapreduce-plan)
    - [4.4 Generating an Execution Graph](#44-generating-an-execution-graph)
  - [5 Pig Latin References](#5-pig-latin-references)
  - [6 Exercise: Credit Loan Dataset](#6-exercise-credit-loan-dataset)
    - [6.1 Exercise Datasets](#61-exercise-datasets)
    - [6.2 Exercise: Work to Do](#62-exercise-work-to-do)
