# Hive: Getting Started with the Hadoop Ecosystem

*Source: Hive PDF printout of hhmida.github.io/tp-hadoop/hive.html (author: Hmida Hmida), 8 pages (p. 1–8).*

> **[Diagram / Visual — (p. 1)]:** The Hive logo: a yellow elephant head with a black outline whose body is a bee-striped (yellow and black) sphere, with the word "HIVE" in large black block letters at the lower right. It is purely a decorative logo for the Apache Hive project.

## 1. First Example Wordcount

*(p. 1)*

We reuse the word-count example used in the MapReduce workshop in order to solve it with Hive.

### 1.1 Wordcount in HiveQL

*(p. 1)*

**wordcount in HiveQL**

```sql
CREATE EXTERNAL TABLE lines (line STRING); --

LOAD DATA INPATH '/user/uti/shakespeare.txt' OVERWRITE INTO TABLE lines;
CREATE TABLE words AS SELECT explode(split(line, ' ')) AS word FROM lines;
CREATE TABLE word_counts AS SELECT word, count(1) AS nb FROM words
GROUP BY word
ORDER BY nb DESC;
```

### 1.2 Steps to Execute the HiveQL Code

*(p. 1–2)*

Follow these steps to execute the HiveQL code:

1. Start the virtual machine and access the Hive shell (Beehive) from the terminal:

```bash
hive
```

2. You will then get the hive prompt:

```
hive>
```

3. Now type the commands of the provided code.

### 1.3 Required Services for Hive

*(p. 2)*

> **Important — Required services for Hive:** The Hive shell needs the following services:
>
> 1. MySQL
> 2. hive-metastore
> 3. hive-server2
>
> Use the command `service nom_service start` (i.e., `service <service_name> start`) to start them if needed.

### 1.4 What Each Line of the Code Does

*(p. 2)*

The lines of the code respectively:

- Create an external table `lines` with a single column `line`.
- Load the content of the file `shakespeare.txt` from HDFS into the previous table. After this command, check that the file `/user/hive/warehouse/lines/shakespeare.txt` has been created.
- Create a second table `words` to store the result of a query that splits each line (`line`) of the text in the table `lines` into words, using the functions `explode` and `split`.
- Create a table `word_counts` structured in 2 columns: `word` for the word and `nb` for the number of occurrences, obtained as the result of the `count` function applied to the table `words`.
  - Group by word.
  - Sort by number of occurrences in descending order.

Check the creation of MapReduce jobs for the different SELECT queries at http://localhost:8088

A folder `word_counts` is created in `/user/hive/warehouse`, in which files (1 in our case, `000000_0`) contain the numbers of occurrences associated with the words of the file.

Display the result:

```bash
hadoop fs -cat /user/hive/warehouse/word_counts/000000_0 | more
```

## 2. HiveQL Data Preparation

*(p. 2–3)*

### Prepare the data

In this section, we will use the same data as in the Pig section. If the CSV files have not already been downloaded, proceed with the following steps:

1. Create a folder `demo`: `mkdir ~/demo`
2. Download the CSV files into `/home/uti/demo`: *(the download links are not visible in the PDF printout)*
3. Send the data to HDFS:

```bash
hadoop fs -put /home/uti/demo
```

## 3. DDL Data Definition Language

*(p. 3–4)*

### 3.1 Create a Database

*(p. 3)*

Create a database `demo`:

```sql
CREATE DATABASE demo;
```

### 3.2 Select a Database

*(p. 3)*

```sql
USE demo;
-- The default database is DEFAULT
```

### 3.3 Create the Tables

*(p. 3)*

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

### 3.4 Integrity Constraints

*(p. 3)*

> **Rule — Integrity constraints:** The `primary key` and `foreign key` constraints are only supported from version 2 onwards. The `unique`, `not null` and `check` constraints have been added since version 3.

### 3.5 Add a Column to a Table

*(p. 4)*

```sql
CREATE TABLE test(id int);
ALTER TABLE test ADD COLUMNS (name string, dob date);
```

### 3.6 Drop a Table

*(p. 4)*

```sql
DROP TABLE test;
```

### 3.7 SHOW and DESCRIBE

*(p. 4)*

**Display the available objects**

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

**Display the structure or the properties of an object**

```sql
Describe database <db_name>;
Describe <table>;
Describe <table.column>;
```

## 4. DML Data Manipulation Language

*(p. 4–6)*

### 4.1 Loading Data from CSV Files on HDFS

*(p. 4)*

```sql
LOAD DATA INPATH '/user/uti/demo/employee.csv' INTO TABlE employee;
LOAD DATA INPATH '/user/uti/demo/department.csv' INTO TABlE department;
LOAD DATA INPATH '/user/uti/demo/salary.csv' INTO TABlE salary;
```

> **Note:** Check on HDFS the location, type and format of the data files related to these tables.

### 4.2 Inserting Data

*(p. 4)*

```sql
CREATE TABLE jours(num int, nom string);
INSERT INTO jours VALUES(1, 'Lundi');
INSERT INTO jours VALUES(2, 'Mardi');
INSERT INTO jours VALUES(3, 'Mercredi');
```

> **Note — MapReduce:** The insert command generates a MapReduce job that you can view on YARN.

### 4.3 Updates and Deletions

*(p. 5–6)*

To execute these operations, a few conditions must be met:

1. The table uses the ORC format.
2. The table supports bucketing.
3. ACID transactions are enabled on Hive.

Try to update the table `jours`:

```sql
UPDATE jours set nom = upper(nom) WHERE num = 1;
```

An error is then displayed. To be able to run these queries, we start by enabling transactions in Hive. This is possible with one of two methods:

**Method 1.** Modify the file `hive-site.xml` by adding the following lines and then restart Hive:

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

**Method 2.** From the hive shell:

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

Then create a table that supports transactions:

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

## 5. SELECT

*(p. 6–7)*

### 5.1 Query Format

*(p. 6)*

```sql
SELECT [ALL | DISTINCT] select_expr, select_expr, ...
FROM table_reference
[WHERE where_condition]
[GROUP BY col_list]
[HAVING having_condition]
[ORDER BY col_list]
[LIMIT [offset,] rows]
```

Let us reuse the same examples from the Pig section.

### 5.2 Filtering

*(p. 6)*

Filtering to get the employees (without duplicates) who received a salary between 5000 and 7000:

```sql
SELECT distinct employee_id
FROM salary
WHERE payment >= 5000 AND payment <= 7000;
```

### 5.3 Number of Employees per Department

*(p. 7)*

Number of employees per department, displaying the 3 largest departments:

```sql
SELECT department_id, count(id) AS nb_emp
FROM employee
GROUP BY department_id
ORDER BY nb_emp DESC
LIMIT 3;
```

### 5.4 Join

*(p. 7)*

Join: find the department name of each employee (display the first 4 employees):

```sql
SELECT fname, lname, dept_name
FROM employee JOIN department ON (employee.department_id = department.id) limit 4;
```

### 5.5 Nested Query

*(p. 7)*

Nested query: find the average number of employees per department:

```sql
SELECT AVG(nb_emp)
FROM (SELECT department_id, count(id) AS nb_emp
FROM employee
GROUP BY department_id
) q1;
```

## 6. HiveQL References

*(p. 7)*

For a complete reference of the Pi Latin language [sic, as written in the source], go to the documentation page (link "ici" / "here"; URL not visible in the PDF printout).

Here is also a cheat sheet of the language: *Open in a new tab* (an embedded memo/cheat sheet whose content is not included in the PDF printout).

## 7. Exercises

*(p. 7–8)*

### 7.1 Exercise 1

*(p. 7)*

Redo the exercise of the Pig section using Hive.

### 7.2 Exercise 2

*(p. 7–8)*

The data file used in this exam is `CrimeData_200K.csv`, which contains 200 thousand rows of 5 columns.

A preview of the first 6 lines is given in the figure below:

> **[Diagram / Visual — (p. 7)]:** A text snippet (header line plus data rows) showing the CSV structure. The first line is the header; the following lines are sample records (the printout shows the header and 5 data rows).

```
Dc_Dist,Dispatch_Date_Time,Text_General_Code,Lon,Lat
25,2010-03-03 11:57:00,Fraud,-75.117665,40.019968
15,2008-02-05 15:10:00,All Other Offenses,-75.083062,40.027315
24,2015-03-17 22:17:00,Prostitution and Commercialized Vice,-75.113389,39.996459
12,2010-07-11 23:19:00,All Other Offenses,-75.223246,39.937435
2,2006-12-05 22:59:00,All Other Offenses,-75.102684,40.044051
```

The file contains information about criminal acts described by:

| Column | Description |
|---|---|
| Dc_Dist | District number |
| Dispatch_Date_Time | Date and time the incident was handled (dispatched) |
| Text_General_code | Crime categories |
| Lon | Longitude |
| Lat | Latitude |

The Police Department has hired you to help prepare the data in order to create dashboards.

1. Download the CSV file from the URL: https://tinyurl.com/crimesdataset, then create a database containing a table with Hive and load the data from the previous file into this table.
2. Give the Hive queries to answer the following questions:
   1. How many districts are there?
   2. Give the percentage of crimes per district.
   3. Which are the 3 months with the highest number of recorded incidents? (The function `month` extracts the month from the date.)

## Table of Contents

*An introductory Hive lab covering a MapReduce-backed wordcount, HiveQL DDL/DML (including ACID transactions), SELECT queries, and exercises on a crime dataset.*

- [Hive: Getting Started with the Hadoop Ecosystem](#hive-getting-started-with-the-hadoop-ecosystem)
  - [1. First Example Wordcount](#1-first-example-wordcount)
    - [1.1 Wordcount in HiveQL](#11-wordcount-in-hiveql)
    - [1.2 Steps to Execute the HiveQL Code](#12-steps-to-execute-the-hiveql-code)
    - [1.3 Required Services for Hive](#13-required-services-for-hive)
    - [1.4 What Each Line of the Code Does](#14-what-each-line-of-the-code-does)
  - [2. HiveQL Data Preparation](#2-hiveql-data-preparation)
  - [3. DDL Data Definition Language](#3-ddl-data-definition-language)
    - [3.1 Create a Database](#31-create-a-database)
    - [3.2 Select a Database](#32-select-a-database)
    - [3.3 Create the Tables](#33-create-the-tables)
    - [3.4 Integrity Constraints](#34-integrity-constraints)
    - [3.5 Add a Column to a Table](#35-add-a-column-to-a-table)
    - [3.6 Drop a Table](#36-drop-a-table)
    - [3.7 SHOW and DESCRIBE](#37-show-and-describe)
  - [4. DML Data Manipulation Language](#4-dml-data-manipulation-language)
    - [4.1 Loading Data from CSV Files on HDFS](#41-loading-data-from-csv-files-on-hdfs)
    - [4.2 Inserting Data](#42-inserting-data)
    - [4.3 Updates and Deletions](#43-updates-and-deletions)
  - [5. SELECT](#5-select)
    - [5.1 Query Format](#51-query-format)
    - [5.2 Filtering](#52-filtering)
    - [5.3 Number of Employees per Department](#53-number-of-employees-per-department)
    - [5.4 Join](#54-join)
    - [5.5 Nested Query](#55-nested-query)
  - [6. HiveQL References](#6-hiveql-references)
  - [7. Exercises](#7-exercises)
    - [7.1 Exercise 1](#71-exercise-1)
    - [7.2 Exercise 2](#72-exercise-2)
