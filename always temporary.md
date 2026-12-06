Absolutely. We're going to prepare for this practical exam step by step, and I want you to understand how to solve the exercises yourself, not just memorize commands.

I've received your **4 files**, and I've started reviewing their contents.

I will follow one important rule throughout our study:

**Your uploaded materials are our reference.** I will refer to them before preparing each lesson, exercise, or correction. I won't introduce commands, techniques, or concepts from outside your materials. If something isn't covered in your files, I'll tell you rather than invent an answer.

# **Our study roadmap**

We'll study Hive first, finish it completely, then move to MongoDB.

PART 1

**Apache Hive**

1. **Databases, tables and reading data**
    
    CREATE DATABASE, CREATE TABLE, managed vs external, DESCRIBE, SHOW, LOAD DATA.
    
2. **SELECT and displaying data**
    
    SELECT, DISTINCT, LIMIT, selecting columns.
    
3. **Filtering data**
    
    WHERE, AND, OR, IN, BETWEEN, LIKE, RLIKE, IS NULL.
    
4. **Grouping and aggregation**
    
    COUNT, SUM, AVG, MIN, MAX, GROUP BY, HAVING.
    
5. **Sorting and top results**
    
    ORDER BY, DESC, ASC, LIMIT.
    
6. **Joins**
    
    INNER JOIN, LEFT JOIN, RIGHT JOIN, FULL OUTER JOIN.
    
7. **Subqueries and WITH**
    
    Nested SELECT statements and common table expressions.
    
8. **Functions**
    
    String, numerical, date, conditional and array functions.
    
9. **Window functions**
    
    OVER, PARTITION BY, LAG, LEAD, ROW_NUMBER.
    
10. **Partitioning and bucketing**
    
11. **INSERT, UPDATE and DELETE**
    
    Including ACID transactions and their required settings.
    
12. **Practical exam exercises**
    
    Library database, web server logs, WordCount and sessions.
    

PART 2

**MongoDB**

1. Databases, collections and importing data
    
2. Inserting documents
    
3. Reading, filtering and projections
    
4. Comparison and logical operators
    
5. Arrays and nested documents
    
6. Updating documents
    
7. Deleting documents
    
8. Aggregation pipeline
    
9. Unwind, group, lookup and out
    
10. Practical exam exercises
    

FINAL

**Your mock practical exam**

We'll create a complete exam covering both Hive and MongoDB, using the question styles and difficulty of your uploaded practice exams. You'll solve it first, and I'll correct your answers afterward.

# **PART 1 — HIVE**

## **Section 1: Databases, tables and reading data**

Lesson 1

Our first objective is to understand how to prepare data so that Hive can read it.

Before writing SELECT queries, we need to know:

- Where the data is stored.
    
- How to create a database.
    
- How to create tables.
    
- How to load files into tables.
    
- How to inspect the tables.
    

### **1. Creating a database**

The basic syntax:

```
CREATE DATABASE database_name;
```

Example:

```
CREATE DATABASE library;
```

To enter the database:

```
USE library;
```

Other useful commands:

```
SHOW DATABASES;

DESCRIBE DATABASE library;

SELECT current_database();
```

**Remember:** `CREATE DATABASE` creates the database, while `USE` selects it.

### **2. Creating tables**

Your materials distinguish between two important types of tables.

**A. Managed table**

Hive manages both the table metadata and its data.

Example:

```
CREATE TABLE books (
    book_id INT,
    title STRING,
    author STRING,
    category STRING,
    year INT,
    price DOUBLE
)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ',';
```

Let's understand the syntax:

|Element|Meaning|
|---|---|
|`CREATE TABLE`|Creates a table|
|`books`|Table name|
|`book_id INT`|Column and its type|
|`STRING`|Text|
|`INT`|Integer|
|`DOUBLE`|Decimal number|
|`FIELDS TERMINATED BY ','`|Columns are separated by commas|

**B. External table**

The data stays at its specified HDFS location.

Example from your practice materials:

```
CREATE EXTERNAL TABLE loans (
    loan_id INT,
    book_id INT,
    member_id INT,
    loan_date DATE,
    return_date DATE
)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ','
LOCATION '/user/uti/loans';
```

The important difference:

|Managed|External|
|---|---|
|Hive manages data and metadata|Hive manages metadata|
|Data stored in the table location|Data stays at specified location|
|DROP removes data and metadata|DROP removes metadata only|

Exam trap

If the question says:

- Create a managed table → use `CREATE TABLE`.
    
- Create an external table → use `CREATE EXTERNAL TABLE`.
    
- Specify its HDFS location → use `LOCATION`.
    

### **3. CSV files with headers**

Imagine your CSV file looks like this:

```
book_id,title,author,category,year,price
1,Database Systems,John,Science,2015,35.5
2,Python Guide,Ali,IT,2020,25.0
```

Notice the first line contains column names.

If you don't tell Hive to ignore the header, it may read that line as data.

Your materials give us this solution:

```
TBLPROPERTIES ('skip.header.line.count'='1');
```

Complete example:

```
CREATE TABLE books (
    book_id INT,
    title STRING,
    author STRING,
    category STRING,
    year INT,
    price DOUBLE
)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ','
TBLPROPERTIES ('skip.header.line.count'='1');
```

**Memorize this:** When a CSV contains one header line, use `skip.header.line.count = 1`.

### **4. Loading data into tables**

This is particularly important in practical exams.

There are two situations.

**Situation A: File already exists in HDFS**

```
LOAD DATA INPATH
'/user/uti/data/books.csv'
INTO TABLE books;
```

According to your study guide, this moves the file into the table folder.

**Situation B: File exists on the local Linux machine**

```
LOAD DATA LOCAL INPATH
'/home/uti/books.csv'
INTO TABLE books;
```

This copies the file.

**The difference you must remember**

**INPATH**

# **HDFS**

Moves the file

**LOCAL INPATH**

# **Local disk**

Copies the file

### **5. Reading and inspecting your tables**

After loading data, we need to verify that everything worked.

Your materials include:

```
SELECT * FROM books LIMIT 5;
```

Displays the first five rows.

```
DESCRIBE books;
```

Displays the table structure.

```
DESCRIBE FORMATTED books;
```

Displays additional information, including the HDFS location and table type.

```
SHOW TABLES;
```

Displays tables in the current database.

```
SHOW CREATE TABLE books;
```

Displays the SQL statement used to create the table.

## **Section 1 — What you need to memorize**

|Task|Command|
|---|---|
|Create database|`CREATE DATABASE`|
|Select database|`USE`|
|Create managed table|`CREATE TABLE`|
|Create external table|`CREATE EXTERNAL TABLE`|
|Ignore header|`skip.header.line.count`|
|Load HDFS file|`LOAD DATA INPATH`|
|Load local file|`LOAD DATA LOCAL INPATH`|
|Display table structure|`DESCRIBE`|
|Display HDFS location|`DESCRIBE FORMATTED`|
|Display tables|`SHOW TABLES`|

## **Section 1 — Your turn!**

I don't want you to just read everything. We'll practice after each section, and I'll correct your answers before we move forward.

These questions are based on the library exercise in your uploaded practice exam.

**Mini practical exercise**

4 questions

**Question** **1**

Create a database named university and select it.

Show hint

**Question** **2**

Create a managed table students with id INT, name STRING and age INT. The CSV is comma-separated and has one header line.

Show hint

**Question** **3**

The file students.csv is stored on HDFS at /user/uti/data/students.csv. Load it into students.

Show hint

**Question** **4**

Display the structure and HDFS location of students.

Show hint

Submit my answers for correction

**Our rule:** We don't move to Section 2 until you've understood Section 1.

Once we're comfortable with Hive, we'll tackle MongoDB, and then I'll prepare your final combined practical exam.

Let's start! 💪