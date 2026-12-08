# Querying Data with Pig and Hive

*Source: `Interrogation_Hadoop-1.pdf` (lecture slides, 42 pages; Slides 9 and 39–42 intentionally excluded: Java API example, Hive JDBC examples, Hive Python example).*

**Title slide (p. 1):** Fudan University, Shanghai (上海复旦大学). "Querying Data with Pig and Hive" ("Interrogation des données avec Pig et Hive"). Author: Hmida HMIDA. Date: 18 October 2022.

---

## 1 Motivation: Limits of Plain MapReduce Programs

(Slide 2)

- MapReduce programs
  - With Java
    - Number of lines of code
  - With Python
    - Streaming: difficulty in setting up complex programs
- SQL background
  - Widespread standard
  - Leverage existing resources
    - Code
    - Engineers/developers

---

## 2 Part 1: Pig

(Slide 3: section divider, "Pig", section number 1)

### 2.1 Pig Overview

(Slide 4)

- Apache Pig is software originally created by Yahoo!, in 2006.
  - It allows useful data processing to be written without suffering the complexity of Java.
  - The goal is to make Hadoop accessible to scientific non-computer-scientists: physicists, statisticians, mathematicians…
  - Apache project in 2007: http://pig.apache.org
- Pig offers a scripting language called "Pig Latin".
  - This language is described as a "Data Flow Language".
- Pig translates Pig Latin scripts into MapReduce jobs.
- Can be embedded in other languages.

### 2.2 Pig Overview (Continued): Data Sources and Modules

(Slide 5, titled "Présentation (2)")

- Pig uses data from many sources, including structured and unstructured data.
- Pig stores results in Hadoop's HDFS file system.
- Pig is made up of 2 modules:
  - **Pig Latin:** a high-level procedural language.
  - **Pig Engine:** automatically parses, optimizes and executes Pig Latin scripts as a series of MapReduce jobs within a Hadoop cluster.

### 2.3 Pig Architecture

(Slide 6)

> **[Diagram / Visual — (Slide 6)]:** A flow diagram split by a vertical dashed line into two zones: "Pig Latin script" (left) and "Pig Engine" (right). A box "Pig Latin script" on the left has a dark-red arrow crossing the dashed line into the first Pig Engine box. The Pig Engine boxes are stacked vertically, each connected to the next by a downward dark-red arrow, in this order: (1) "Query parser", (2) "Semantic checking" (written "Smantic checking" in the source), (3) "Logical optimizer", (4) "Logical to physical translator", (5) "Physical to MapReduce translator". From the last box an arrow labeled "Launch on the hadoop cluster" crosses a horizontal dashed line into the "Hadoop Cluster" zone at the bottom, represented by the Hadoop elephant logo (a small Pig mascot appears at the lower right). Takeaway: a Pig Latin script is parsed, checked, optimized, translated into a physical plan and then into MapReduce jobs, which are launched on the Hadoop cluster.

### 2.4 Running Pig Scripts: Modes and Tools

(Slide 7, titled "Exécution de scripts Pig")

- 2 modes
  - Local mode: `pig -x local`
    - Test mode on the local machine
    - No Hadoop or HDFS
  - MapReduce mode: `pig -x mapreduce`
    - MapReduce jobs in the background
    - Operates on data that exists in HDFS.
- 3 tools
  - Grunt (written "Grub" in the source): an interactive CLI
  - Running a `.pig` script
  - Java API

### 2.5 Running Pig Scripts: Script Files and Interactive Shell

(Slide 8, titled "Exécution de scripts Pig (2)")

- Running a script file
  - With a text editor:

```pig
/* idusers.pig */
A = load 'passwd' using PigStorage(':'); -- load the passwd file
B = foreach A generate $0 as id; -- extract the user IDs
store B into 'id.out'; -- write the results to a file name id.out
```

  - Run the script:

```bash
pig idusers.pig
```

- Interactive shell (Pig Latin and HDFS commands)

```
pig
…connecting to…
grunt> lines = LOAD './shakespeare.txt' AS (line: chararray);
grunt> DESCRIBE lines;
lines: {line: chararray}
```

*(Slide 9, "Exécution de scripts Pig (3)": Java API example. Excluded.)*

### 2.6 Pig Data Model: Scalar Data Types

(Slide 10, titled "Modèle de données Pig")

Scalar data types:

| Simple type | Description |
|---|---|
| `Int` | Represents integers. It is represented by the interface `java.lang.Integer`. It is encoded on 4 bits, signed. *(sic: the source says "4 bits"; Int is normally 4 bytes.)* |
| `Long` | Represents integers of type long. It is represented by the interface `java.lang.Long`. It is encoded on 8 signed bits. |
| `Float` | Denotes real-number data. It is represented by the interface `java.lang.Float`. It is encoded on 5 bits. *(as written in the source)* |
| `Double` | Denotes real-number data (double precision). It is represented by the interface `java.lang.Double`. It is encoded on 8 bits. |
| `Chararray` | The latter represents strings or a character array. It is represented by the interface `java.lang.String`. Constant strings can be expressed with single quotes. Control characters must be preceded by "`\`". |
| `Bytearray` | Represents a byte array. It is represented by a Java class called `DataByteArray`, which in turn encapsulates a byte array (`byte[]`). |

### 2.7 Pig Data Model: Complex Data Types

(Slide 11, titled "Modèle de données Pig (2)")

Complex data types:

| Complex type | Description |
|---|---|
| `Map [key1#val1,…..key2#val2]` | A map, composed of a key and a value. |
| `Tuple (field1,…..,fieldn)` | An ordered collection. |
| `Bag {tuple1, … , tuplen}` | An unordered collection of tuples, i.e., the notion of position is not supported. |

### 2.8 Pig Data Model: Relations

(Slide 12, titled "Modèle de données Pig (3)")

- Relation
  - A relation is a bag of tuples.
  - Relations in Pig do not require every tuple to contain the same number of fields, nor that fields in the same position (column) have the same type.

> **[Diagram / Visual — (Slide 12)]:** A left-to-right hierarchy: a box "Relation" with an arrow to a box "Bag"; from "Bag", three arrows fan out to three boxes "Tuple 1", "Tuple 2", "Tuple 3"; from "Tuple 2", three arrows fan out to three boxes "Champs 1", "Champs 2", "Champs 3" (Fields 1, 2, 3). A small Pig mascot appears at the lower right. Takeaway: a relation is a bag, a bag contains tuples, and a tuple contains fields.

### 2.9 Pig Data Model: Relation Schema and Field Access

(Slide 13, titled "Modèle de données Pig (4)")

- Relation schema
  - The list of fields of a relation is called a schema. It is an n-tuple. It is written (name1:type1, name2:type2, ...)
  - For example, a relation containing employees will have the following schema:

```pig
(id:long, nom:chararray, prenom:chararray, photo:bytearray, ancienneté:int, salaire:float)
```

- Accessing the fields of a relation:
  - Either by their plain name
  - Or by their position: `$0` designates the first field, `$1` the second, and so on.
  - When the relation is ambiguous: `relation.champ` (`champ` = field)
  - When a field is a tuple, its elements are named `relation.champ.element`.
    - For example `segments.P1.z1`
    - For a field of type map, its elements are named `relation.champ#element`. For example `heros.infos#metier`
    - There is no syntax for accessing fields of type bag.

### 2.10 Pig Latin Basics

(Slide 14, titled "Pig Latin (1)")

- Comments are placed between `/*...*/` or from `--` to the end of the line.
- A Pig Latin program is a succession of statements. All must be terminated by a `;`
- No variables, nor functions/procedures.
- The result of each Pig statement is a relation.
  - `sortie = INSTRUCTION entree PARAMETRES ...;` (`sortie` = output, `entree` = input, `PARAMETRES` = parameters)
- A program:
  - Loading with `LOAD`
  - A succession of relation transformations
  - Retrieving the result with `DUMP` or `STORE`

### 2.11 Pig Latin Operators Summary

(Slide 15, titled "Pig Latin (2)": Instructions)

| Operator | Description | Example |
|---|---|---|
| `LOAD` | The LOAD operator is used to load data from the file system or HDFS storage into a Pig relation. | `A = LOAD 'student' AS (name:chararray, age:int);` |
| `FOREACH` | The FOREACH operator generates data transformations based on columns of data. | `B= FOREACH A GENERATE name;` |
| `FILTER` | This operator selects tuples from a relation based on a condition. | `C = FILTER A by age>20;` |
| `JOIN` | The JOIN operator always performs an inner join. | `D = JOIN A by name , B by name;` |
| `ORDER BY` | The ORDERBY operator is used to sort a relation based on one or more fields. | `E = ORDER A by age;` |
| `STORE` | The Store operator is used to save results to the file system. | `X = STORE D into 'output'` |

### 2.12 Loading Files with LOAD

(Slide 16, titled "Chargement de fichiers")

```pig
LOAD [LOCAL] 'emplacement' [USING PigStorage(<sep>)] [AS <schéma>];
```

*(`emplacement` = location, `sep` = separator, `schéma` = schema)*

- `LOCAL`: for a local path; otherwise the path is on HDFS
- `PigStorage` for the CSV format

**Example 1 (tuples)**

Input data (`segments.csv`):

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

### 2.13 Loading Files: Bags and Maps

(Slide 17, titled "Chargement de fichiers (2)")

**Example 2 (bags)**

Input data:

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

**Example 3 (maps)**

Input data:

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

### 2.14 Storing and Displaying Results

(Slide 18, titled "Enregistrement ou affichage")

```pig
STORE relation INTO 'fichier' USING PigStorage('sep');
```

- Saves the relation into the file (`fichier`), as a CSV file separated by `sep`, e.g.: `1;1`, `1:1`…

```pig
DUMP relation;
```

- Launches the MapReduce computation of the relation and displays the results on screen. It is only at this stage that the relation is computed.

```pig
SAMPLE relation;
```

- Displays a few randomly chosen n-tuples, a sort of sample of the relation.

```pig
DESCRIBE relation;
```

- Displays the schema, i.e., the fields, names and types, of the relation. Use it whenever there is doubt about the program.

### 2.15 ORDER, LIMIT and DISTINCT

(Slide 19)

```pig
ORDER relation BY champ [ASC|DESC], ...;
```

- Sort by one or more fields.

```pig
LIMIT relation N;
```

- Keep the first N tuples.

```pig
DISTINCT relation;
```

- Eliminate duplicates.

Example: display the 3 most expensive products

```pig
produits = LOAD 'produits.csv' USING PigStorage(',') AS (id:int, nom:chararray, prix:double, stock:int);
produitstries = ORDER produits BY prix DESC;
top3 = LIMIT produitstries 3;
-- or by nesting statements
top3 = LIMIT (ORDER (LOAD 'produits.csv' USING PigStorage(',') AS (id:int, nom:chararray, prix:double, stock:int)) BY prix DESC) 3;
```

### 2.16 FILTER

(Slide 20)

```pig
FILTER relation BY condition;
```

- The condition:
  - Comparison operators: `<`, `<=`, `>`, `>=`, `!=`
  - Logical operators: `AND`, `OR`, `NOT`
  - Checking NULL: `IS NULL`, `IS NOT NULL`
- Example: products whose price is in [100,200]

```pig
produits100_200 = FILTER produits by prix>=100 AND prix<=200;
```

### 2.17 FOREACH GENERATE

(Slide 21)

```pig
FOREACH relation GENERATE exp [AS champ], ....;
```

Statement used to perform:

- Projection

```pig
FOREACH produit GENERATE nom, prix;
-- keep the fields nom and prix
FOREACH produit GENERATE nom ..;
-- keep the field nom and those that follow it
```

- Computations from a relation

```pig
FOREACH relation GENERATE nom, prix*0.8 as prix_promo;
-- compute the price after a 20% discount
```

### 2.18 GROUP BY

(Slide 22)

```pig
GROUP relation BY champ;
```

- Groups the tuples having the same value for a field
- Creates a relation of pairs: 2 fields
  - `group`: takes the common value of the field
  - `relation`: the same name as the relation, a Bag of tuples

Example:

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

> **[Diagram / Visual — (Slide 22)]:** Two boxes shown side by side at the bottom of the slide. The left box, labeled "commandes.csv", holds the five CSV rows above. The right box, labeled "cmd_client", holds the three grouped tuples above. Above the right box, a green bracket labeled "group" marks the first element of each tuple (the client number, 1, 2, 3), and an orange bracket labeled "commandes" in red marks the second element (the bag of order tuples). Takeaway: GROUP BY produces one tuple per distinct `numClient`, made of the group key and a bag of the matching original tuples.

### 2.19 Aggregates

(Slide 23, titled "Agrégats")

- They apply to the groups created by GROUP BY

```pig
FOREACH relation GENERATE agrégat(bag.champ);
```

- Example:
  - Sum of order amounts per customer

```pig
FOREACH cmd_client GENERATE SUM(commandes.montant);
```

- Aggregates:
  - `SUM`, `AVG`, `MIN`, `MAX`, `COUNT`
- Example of a complex query: number of orders with amount >= 500

```pig
commandes = LOAD 'commandes.csv' USING PigStorage(',') AS (numCmd:int, numClient:int, montant:double);
cmd_client = GROUP commandes BY numClient;
nb_big_cmd = FOREACH cmd_client {
    big_cmd = FILTER commandes BY montant>=500.0;
    GENERATE group, COUNT(big_cmd.numCmd) AS nb_cmd;
};
```

### 2.20 Joins and Cartesian Product

(Slide 24, titled "Jointures")

```pig
JOIN relation1 BY champ1 [LEFT | RIGHT], relation2 BY champ2;
```

Example:

- Join between customers and their orders

```pig
JOIN clients BY numClient, commandes BY numClient;
```

- Join between customers and their orders, including customers without orders

```pig
JOIN clients BY numClient LEFT, commandes BY numClient;
```

Cartesian product

```pig
CROSS relation1, relation2 ...;
```

### 2.21 Other Built-in Functions

(Slide 25, titled "Autres fonctions")

- On bags:
  - `FLATTEN(bag)`: obtain a flat list of the elements of the bag
  - `SIZE(bag)`: size
  - `DIFF(bag1, bag2)`: elements not in common
- Strings:
  - `SPLIT`, `UPPER`, `LOWER`, `SUBSTRING`, `STARTSWITH`, `ENDSWITH`, …
- Mathematics:
  - `ABS`, `FLOOR`, `CEIL`, …
- Dates:
  - `ADDDURATION`, `DAYSBETWEEN`, …, `GETDAY`, …
- User Defined Functions: Python, Java, …

---

## 3 Part 2: Hive

(Slide 26: section divider, "Hive", section number 2)

### 3.1 Hive Overview

(Slide 27, titled "Présentation")

- Hadoop
  - Ideal for storing and processing massive amounts of data.
  - Data extraction is complex and costly.
- Solution: Apache Hive.
- Apache Hive is a Data Warehouse software originally created by Facebook.
- Perform "SQL-like" queries to efficiently extract data from Apache Hadoop.
- Hive is neither a database nor a classic data warehouse:
  - It is a system that maintains metadata describing the data stored in HDFS.
  - It uses a relational database called the metastore (Derby by default) to ensure persistence of the metadata.
  - Translates queries into MapReduce jobs (or also Tez, Spark).

### 3.2 Hive Characteristics

(Slide 28, titled "Caractéristiques")

- Hive is a data warehouse engine:
  - First, the user must create the tables, then load the data in order to submit queries on top of the tables.
- Hive performs query optimization, which refers to an efficient way of executing queries in terms of performance, such as file formatting, partitioning, bucketing (share the blog links).
- HiveQL is an advantage for the user because of the complexity of MapReduce.
- Hive is close to the world of relational databases.
- Hive queries can be executed using the hive command-line interface, hive query language scripts (`.hql`) and using a Java API.
- Hive supports different file formats such as TEXTFILE, SEQUENCE FILE, ORC and RCFILE (Record Columnar File).

### 3.3 How Hive Works

(Slide 29, titled "Fonctionnement de Hive")

> **[Diagram / Visual — (Slide 29)]:** On the left, a dark-blue box labeled "Hadoop" contains six lines of raw data: "User1, age1,k addr1", "User2, age1,k addr1", "User3, age1,k addr1", "User4, age1,k addr1", "User5, age1,k addr1", "User6, age1,k addr1". A right-pointing arrow labeled "2. Load" leads from this box to the right side. On the right, at the top, the caption "1. Table Hive Personne" sits above a table header with three columns: "nom", "age", "addr". Beneath the header are the same six data lines, now shown as the content of the Hive table. An upward arrow at the bottom, labeled "3. Request HiveQl", points at the table. Takeaway: (1) a Hive table with a schema is defined, (2) data stored in Hadoop is loaded into it, (3) HiveQL requests are then run against the table.

### 3.4 Hive Architecture

(Slide 30, titled "Architecture")

- Hive has interfaces for programming languages:
  - ThriftServer: Remote Procedure Call
  - JDBC

> **[Diagram / Visual — (Slide 30)]:** A two-zone architecture diagram: a "HIVE" zone (left) and a "HADOOP" zone (right, containing a "Map Reduce" sub-zone and an HDFS sub-zone).
>
> *Hive zone components:* "UI" (orange box), "Driver" (green), "Compiler" (blue), "Metastore" (blue), "Execution Engine" (blue).
>
> *Hadoop zone components:* "JOB Tracker" (green); "Task Trackers (Map)" containing "Map Operator Tree" and "Serde Deseriacize" (sic); "Task Trackers (Reduce)" containing "Reduce Operator Tree" and "Serde Seriacize" (sic); "Name Node"; "Data Node" (HDFS).
>
> *Numbered flow (arrows):*
> 1. UI → Driver: "1) execute query"
> 2. Driver → Compiler: "2) getPlan"
> 3. Compiler → Metastore: "3) getMetadata"
> 4. Metastore → Compiler: "4) sendMetadata"
> 5. Compiler → Driver: "5) sendPlan"
> 6. Driver → Execution Engine: "6) executePlan"
>    - "6.1) metadataOps for DDls" between the Execution Engine and the Metastore
>    - "6.1) executeJob": Execution Engine → JOB Tracker
>    - "6.2) JobDone": JOB Tracker → Execution Engine
>    - "6.3) DFS operations": between the Execution Engine and the Name Node
>    - JOB Tracker dispatches "MapReduce Tasks" to the Task Trackers (Map) and Task Trackers (Reduce); the task trackers "Reads/Writes to HDFS" via the Name Node and Data Node.
> 7. Driver → UI: "7) fetchResults"
> 8. Execution Engine → Driver: "8) sendResults"
> 9. Data Node → Execution Engine: "9) fetchesults" (sic, "fetchResults")
>
> Takeaway: the UI submits a query to the Driver; the Compiler uses Metastore metadata to build a plan; the Execution Engine runs it as MapReduce jobs on Hadoop (JobTracker/TaskTrackers, HDFS NameNode/DataNodes); results flow back to the UI via the Driver.

### 3.5 Hive Data Model

(Slide 31, titled "Modèle de données")

Data in Hive is organized into:

- Databases: top-level namespace for tables, views, …
- Tables: homogeneous data with a schema
- Partitions: organization of table storage according to a partitioning key
- Buckets or clusters: 2nd level of partitioning according to a hash different from the partitioning key

### 3.6 Table Schema and DDL

(Slide 32, titled "Schéma d'une table")

- The Data Definition Language
  - Very close to SQL
  - No integrity constraints
  - Details about the source file
- Example: table creation

```sql
CREATE TABLE produit (
    idProduit INT,
    nom STRING,
    prix FLOAT,
    qualite INT
)
ROW FORMAT DELIMITED FIELDS TERMINATED BY '\t';
```

### 3.7 Hive Data Types

(Slide 33, titled "Types de données")

Hive defines the following types:

- `BIGINT` (8 bytes), `INT` (4), `SMALLINT` (2), `TINYINT` (1 byte)
- `FLOAT` and `DOUBLE`
- `BOOLEAN` with value `TRUE` or `FALSE`
- `STRING`, the encoding can be specified (UTF8 or other), `VARCHAR` and `CHAR`
- `TIMESTAMP` expressed as number of seconds.nanoseconds since 01/01/1970 UTC
- structured data as with Pig:
  - `ARRAY<type>` indicates a list of the given type
  - `STRUCT<nom1:type1, nom2:type2...>` for a structure grouping several values
  - `MAP<typecle, typeval>` for a sequence of key,value pairs (`typecle` = key type, `typeval` = value type)

### 3.8 File Format Directives

(Slide 34, titled "Format des fichiers")

Creating a table is done as follows:

```sql
CREATE TABLE nom (schéma) ROW FORMAT DELIMITED description du format
```

*(`nom` = name, `schéma` = schema, `description du format` = format description)*

The directives located after the schema indicate how the data is stored in the CSV file. These are:

- `FIELDS TERMINATED BY ';'`: there is a `;` to separate the fields *(the slide's code shows `','`; the text says `;`)*
- `COLLECTION ITEMS TERMINATED BY ','`: there is a `,` between the elements of an ARRAY
- `MAP KEYS TERMINATED BY ':'`: there is a `:` between the keys and the values of a MAP
- `LINES TERMINATED BY '\n'`: there is a `\n` at the end of a line
- `STORED AS TEXTFILE`: it is a CSV.

### 3.9 Loading Data into Hive

(Slide 35, titled "Chargement de données")

- Load a CSV file from HDFS into a table

```sql
LOAD DATA INPATH '/user/ventes/produits.csv' OVERWRITE INTO TABLE produit;
```

- Hive moves the source file into its own folders
  - Use `CREATE EXTERNAL TABLE` to prevent the move
- Load a local file

```sql
LOAD DATA LOCAL INPATH 'clients.csv' OVERWRITE INTO TABLE client;
```

### 3.10 HiveQL Queries: DML and SELECT

(Slide 36, titled "Requêtes HiveQL")

- DML (written "LMD" in the source, the French acronym)

```sql
INSERT INTO produit VALUES (10, 'Papier A4', 20.5, 50);
UPDATE produit set prix = prix*0.8;
DELETE FROM produit WHERE id=10;
```

- SELECT

```sql
SELECT [ALL | DISTINCT] select_expr, select_expr, ...
FROM table_reference
[WHERE where_condition]
[GROUP BY col_list]
[HAVING having_condition]
[ORDER BY col_list]
[LIMIT [offset,] rows]
```

### 3.11 Saving Results and Other Commands

(Slide 37, titled "Autres requêtes")

- Save the results

```sql
INSERT OVERWRITE LOCAL DIRECTORY '/tmp/prod/cher' SELECT idProduit, nom, prix, stock
FROM produit
WHERE prix > 100.0;
```

- Other commands
  - DDL
    - `CREATE DATABASE/SCHEMA, TABLE, VIEW, FUNCTION, INDEX`
    - `DROP DATABASE/SCHEMA, TABLE, VIEW, INDEX`
    - `TRUNCATE TABLE`
    - `ALTER DATABASE/SCHEMA, TABLE, VIEW`
    - `SHOW DATABASES/SCHEMAS, TABLES, TBLPROPERTIES, VIEWS, PARTITIONS, FUNCTIONS, INDEX[ES], COLUMNS, CREATE TABLE`
    - `DESCRIBE DATABASE/SCHEMA, table_name, view_name, materialized_view_name`
  - DML
    - `LOAD`
    - `INSERT INTO`
    - `UPDATE`
    - `DELETE`
    - `MERGE`
  - `EXPLAIN`

### 3.12 Hive CLI and Beeline Commands

(Slide 38, titled "Hive CLI/beeline")

| Command | Description |
|---|---|
| `Quit \| exit` | Use quit or exit to leave the interactive shell. |
| `Reset` | Resets the configuration to the default values (as of Hive 0.10: see HIVE-3202). |
| `set <key>=<value>` | Sets the value of a particular configuration variable (key).<br>Note: If you misspell the variable name, the CLI will not show an error. |
| `set` | Prints a list of configuration variables that are overridden by the user or Hive. |
| `set -v` | Prints all Hadoop and Hive configuration variables. |
| `add FILE[S] <filepath> <filepath>*`<br>`add JAR[S] <filepath> <filepath>*`<br>`add ARCHIVE[S] <filepath> <filepath>*` | Adds one or more files, jars, or archives to the list of resources in the distributed cache. |
| `list FILE[S] [<filepath>*]`<br>`list JAR[S] [<filepath>*]`<br>`list ARCHIVE[S] [<filepath>*]` | Lists or Checks whether the given resources are already added to the distributed cache or not. |
| `delete FILE[S] <filepath>*`<br>`delete JAR[S] <filepath>*`<br>`delete ARCHIVE[S] <filepath>*` | Removes the resource(s) from the distributed cache. |
| `! <command>` | Executes a shell command from the Hive shell. |
| `dfs <dfs command>` | Executes a dfs command from the Hive shell. |
| `<query string>` | Executes a Hive query and prints results to standard output. |
| `source <filepath>` | Executes a script file inside the CLI. |

*(Slides 39–41, "Exemple JDBC" parts 1–3: Java JDBC client example. Excluded. Slide 42, "Exemple Python": Python Thrift client example. Excluded.)*
