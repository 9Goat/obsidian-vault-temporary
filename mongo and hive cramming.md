# Hive

## Database

```sql
CREATE DATABASE IF NOT EXISTS demo;
SHOW DATABASES;
USE demo; -- default database is called default
DESCRIBE DATABASE demo;
SELECT current_database(); -- shows current db
DROP DATABASE demo;
DROP DATABASE demo CASCADE;
-- fails if the database still has tables
-- drops it with all its tables
```

## tables

### Creating  a table

```sql
CREATE EXTERNAL TABLE salary (
salary_id INT,
employee_id INT,
payment DOUBLE,
payment_date DATE
)
ROW FORMAT DELIMITED FIELDS TERMINATED BY ','
TBLPROPERTIES ('skip.header.line.count'='1') --if the file is csv and we want to skil headers
LOCATION '/user/uti/salary';
```

### writing data into tables

```sql
-- file already on HDFS: the file is MOVED into the table folder (it disappears from the source)
LOAD DATA INPATH '/user/uti/demo/employee.csv' INTO TABLE employee;
-- file on the local Linux disk: the file is COPIED
LOAD DATA LOCAL INPATH '/home/uti/demo/employee.csv' INTO TABLE employee;
-- replace what the table already contains
LOAD DATA INPATH '/user/uti/shakespeare.txt' OVERWRITE INTO TABLE lines;
```

### Insert

```sql
CREATE TABLE jours (num INT, nom STRING);
INSERT INTO jours VALUES (1, 'Lundi');
INSERT INTO jours VALUES (2, 'Mardi'), (3, 'Mercredi');
INSERT INTO TABLE jours_copy SELECT * FROM jours; -- append the
result of a query
INSERT OVERWRITE TABLE jours_copy SELECT * FROM jours; -- replace the
content
```

### Update and  delete

```sql
UPDATE employee_trans SET age = 45 WHERE id = 3;
DELETE FROM employee_trans WHERE id = 4;
SELECT * FROM employee_trans;
```

###  Select

#### Syntax

```sql
SELECT [ALL | DISTINCT] col1, col2, expression AS alias
FROM table
[WHERE condition]
[GROUP BY col_list]
[HAVING condition]
[ORDER BY col_list [ASC | DESC]]
[LIMIT n];
```

#### Example

```sql
SELECT * FROM employee; -- everything
SELECT * FROM employee LIMIT 5; -- first rows
SELECT fname, lname FROM employee; -- some columns
SELECT DISTINCT department_id FROM employee; -- unique values
SELECT * FROM employee WHERE department_id = 3;
SELECT * FROM employee WHERE department_id = 3 AND lname = 'Smith';
SELECT * FROM employee WHERE department_id = 3 OR department_id = 5;
SELECT * FROM employee WHERE department_id IN (3, 5, 7);
SELECT * FROM salary WHERE payment BETWEEN 5000 AND 7000;
SELECT * FROM employee WHERE fname LIKE 'A%'; -- starts with A (_ =
one char)
SELECT * FROM employee WHERE fname RLIKE '^[AB].*'; -- regex
SELECT * FROM employee WHERE lname IS NULL; -- IS NOT NULL for the
opposite
SELECT * FROM employee ORDER BY lname; -- ascending
SELECT * FROM employee ORDER BY lname DESC; -- descending
SELECT * FROM salary ORDER BY payment DESC LIMIT 10; -- top 10
```

### Grouping

```sql
-- number of employees per department
SELECT department_id, COUNT(*) AS nb_emp
FROM employee
GROUP BY department_id;
-- top 3 departments (sort the groups, then LIMIT)
SELECT department_id, COUNT(id) AS nb_emp
FROM employee
GROUP BY department_id
ORDER BY nb_emp DESC
LIMIT 3;
-- HAVING filters groups (WHERE filters rows, before grouping)
Hive & MongoDB Practical Exam Study Guide
Page 7 of 38
SELECT department_id, COUNT(*) AS nb_emp
FROM employee
GROUP BY department_id
HAVING COUNT(*) > 5;
-- total paid per employee
SELECT employee_id, SUM(payment) AS total FROM salary GROUP BY employee_id;
```

### Join

```sql
-- inner join: first 4 employees with their department name
SELECT fname, lname, dept_name
FROM employee JOIN department ON (employee.department_id = department.id)
LIMIT 4;
-- table aliases
SELECT e.fname, d.dept_name
FROM employee e JOIN department d ON e.department_id = d.id;
-- LEFT JOIN keeps unmatched rows on the left: employees that never got a
salary
SELECT e.id, e.fname
FROM employee e LEFT JOIN salary s ON e.id = s.employee_id
WHERE s.salary_id IS NULL;
```

### Nest queries

```sql
-- average number of employees per department
SELECT AVG(nb_emp)
FROM (SELECT department_id, COUNT(id) AS nb_emp
FROM employee
GROUP BY department_id) q1; -- a subquery in FROM MUST have an
alias
-- employees paid more than the average payment
SELECT DISTINCT employee_id FROM salary
WHERE payment > (SELECT AVG(payment) FROM salary);
-- WITH (common table expression)
WITH nb AS (SELECT department_id, COUNT(*) AS n FROM employee GROUP BY
department_id)
SELECT * FROM nb WHERE n > 5;
```

# MongoDB

## Database

```json
show dbs // list databases
db // show the current database
use bibliotheque // select a database (it is created with the first insert)
db.dropDatabase() // drop the CURRENT database (the course page misspells it dropDatabse)
db.help() // list the database operations
db.createCollection('livres') // create a collection
show collections // list collections
db.livres.drop() // drop a collection
```

## Inserting document

```json
db.livres.insertOne({ Titre: 'Mongodb: the definitive guide', Pages: 434 })
db.livres.insertMany([
{ Titre: 'Book A', Prix: 20 },
{ Titre: 'Book B', Prix: 35 }
])
db.livres.insert({ Titre: 'Old style insert' }) // older method, still works in the course
```

## reading data

### Syntax

```json
db.collection.find(query, projection)
```

### Other find functions

```json
db.restaurants.find() // everything (shows 20, type 'it' for more)
db.restaurants.find().pretty() // formatted output
db.restaurants.findOne() // one document
db.restaurants.count() // number of documents (course)
db.restaurants.countDocuments({ borough: 'Brooklyn' }) // count with a filter
```

### Projection

```json
db.restaurants.find({}, { name: 1, cuisine: 1 })
db.restaurants.find({}, { name: 1, 'address.street': 1, _id: 0 })
db.restaurants.find({}, { grades: 0 }) // everything except grades
```

### Filter by exact value

```json
db.restaurants.find({ borough: 'Brooklyn' })
db.restaurants.find({ borough: 'Brooklyn', cuisine: 'Italian' }) // several keys means AND
db.restaurants.find({ name: null }) // null or missing
db.restaurants.find({ 'address.zipcode': '11201' }) // nested field needs quotes
```

###  Regular expressions

```json
db.restaurants.find({ name: /pizza/i }) // contains pizza, any case (i = ignore case)
db.restaurants.find({ name: /^A/ }) // starts with A
db.restaurants.find({ name: /a$/ }) // ends with a
db.restaurants.find({ name: /^.{7}$/ }) // exactly 7 characters
db.restaurants.find({ name: /[0-9]/ }) // contains a digit
db.restaurants.find({ name: /bir/i }) // contains bir or Bir
```

### Filter operators

| Operator | Meaning | Example |
| --- | --- | --- |
| `$gt`, `$gte` | greater than, greater or equal | `{ age: { $gt: 10 } }` |
| `$lt`, `$lte` | less than, less or equal | `{ age: { $lte: 10 } }` |
| `$ne` | not equal | `{ age: { $ne: 10 } }` |
| `$in`, `$nin` | in / not in a list | `{ age: { $in: [10, 20, 30] } }` |
| `$or` | logical or | `{ $or: [ { a: { $gt: 10 } }, { a: { $lt: 5 } } ] }` |
| `$and` | logical and | `{ $and: [ { a: { $gt: 5 } }, { a: { $lt: 10 } } ] }` |
| `$nor` | none of the conditions | `{ $nor: [ { a: 1 }, { b: 2 } ] }` |
| `$not` | negation of an operator | `{ a: { $not: { $gt: 10 } } }` |
| `$exists` | field exists | `{ a: { $exists: true } }` |
| `$size` | array has exactly n elements | `{ tags: { $size: 5 } }` |
| `$elemMatch` | several conditions on the SAME array element | `{ arr: { $elemMatch: { x: { $gt: 5 }, y: 1 } } }` |
Range on one field: { score: { $gte: 10, $lte: 14 } } (both operators in the same
object).

###  Query examples

```json
// at least one score below 10 in Manhattan
db.restaurants.find(
{ borough: 'Manhattan', 'grades.score': { $lt: 10 } },
{ name: 1, 'grades.score': 1, _id: 0 })
// ALL scores below 10 (no element is 10 or more)
db.restaurants.find(
{ borough: 'Manhattan', 'grades.score': { $not: { $gte: 10 } } },
{ name: 1, 'grades.score': 1, _id: 0 })
// a grade C with a score below 40 IN THE SAME element
db.restaurants.find(
{ grades: { $elemMatch: { grade: 'C', score: { $lt: 40 } } } },
{ 'grades.grade': 1, 'grades.score': 1, _id: 0 })
// without $elemMatch the two conditions can match different elements
db.restaurants.find({ 'grades.grade': 'C', 'grades.score': { $lt: 30 } })
// exactly 4 evaluations
db.restaurants.find({ grades: { $size: 4 } })
// element by position: first coordinate (longitude) below -100
db.restaurants.find({ 'address.coord.coordinates.0': { $lt: -100 } })
```

### Sorting

```json
db.restaurants.distinct('borough') // different values
db.restaurants.distinct('grades.score')
db.restaurants.find().sort({ name: 1 }) // 1 ascending, -1 descending
db.restaurants.find().sort({ borough: 1, name: -1 }) // several keys
db.restaurants.find().limit(5)
```

## Updating

```json
db.collection.update(
{ filter },
{ <updateOperator>: { field: value }, ... },
{ multi: true | false, // update all matching documents (default false: only the first)
upsert: true | false } // insert if nothing matches (default false)
)
```

### Update operators

| Operator | Effect | Example |
| --- | --- | --- |
| `$set` | set a field (creates it if missing) | `$set: { a: 2 }` |
| `$unset` | remove a field | `$unset: { a: '' }` |
| `$inc` | add a number (negative to subtract) | `$inc: { a: 5 }` |
| `$mul` | multiply | `$mul: { a: 2 }` |
| `$min`, `$max` | change only if the new value is lower, higher | `$min: { a: 10 }` |
| `$rename` | rename a field | `$rename: { a: 'b' }` |
| `$currentDate` | set the current date | `$currentDate: { d: true }` |
| `$push` | add to an array | `$push: { arr: value }` or `{ $each: [v1, v2], $position: 0 }` |
| `$addToSet` | add to an array if not present | `$addToSet: { arr: value }` |
| `$pop` | remove first (-1) or last (1) element | `$pop: { arr: -1 }` |
| `$pull` | remove elements matching a condition | `$pull: { arr: condition }` |

### Example

```json
// change a field and stamp the date
db.restaurants.update(
{ name: 'The Movable Feast' },
{ $set: { borough: 'Manhattan' }, $currentDate: { lastUpdated: true } })
// remove a field and add 2 to the first score of the grades array
db.restaurants.update(
{ name: 'The Movable Feast' },
{ $unset: { cuisine: '' }, $inc: { 'grades.0.score': 2 } })
// all restaurants that never got grade C get a comment (multi: true!)
db.restaurants.update(
{ 'grades.grade': { $not: { $eq: 'C' } } },
{ $set: { comment: 'acceptable' } },
{ multi: true })

db.restaurants.update(
{ name: 'The Movable Feast' },
{ $set: { cuisine: '<old value>' }, $inc: { 'grades.0.score': -2 } })

db.etudiants.updateMany({}, { $set: { absences: 0 } }) // new field on every document
db.etudiants.updateOne({ nom: 'Ben' }, { $push: { matières: { libellé:
'Anglais', ds: 14, examen: 13 } } })
db.etudiants.updateMany({ groupe: 5 }, { $inc: { absences: 1 } })
db.etudiants.updateOne({ nom: 'Ben' }, { $pull: { matières: { libellé:
'Anglais' } } })
db.etudiants.updateOne({ nom: 'Zed' }, { $set: { groupe: 2 } }, { upsert:
true })
```

## Deleting documents

```json
db.restaurants.deleteOne({ name: 'Foo' }) // first match
only
db.restaurants.deleteMany({ borough: 'Bronx' }) // all matches
db.restaurants.deleteMany({}) // empty the collection
```

## Aggregate

```json
db.collection.aggregate([
{ stage1 },
{ stage2 },
...
])
```

### Operators

| Stage             | Role                                                      | Syntax                                                |
| ----------------- | --------------------------------------------------------- | ----------------------------------------------------- |
| `$match`          | filter (same as the first argument of find)               | `{ $match: { borough: 'Bronx' } }`                    |
| `$project`        | choose or compute fields (same as the projection of find) | `{ $project: { _id: 0, name: 1 } }`                   |
| `$sort`           | sort                                                      | `{ $sort: { nb: -1 } }`                               |
| `$limit`, `$skip` | keep the first n, skip n                                  | `{ $limit: 3 }`                                       |
| `$group`          | group and aggregate                                       | `{ $group: { _id: '$borough', total: { $sum: 1 } } }` |
| `$unwind`         | one document per array element                            | `{ $unwind: '$grades' }`                              |
| `$lookup`         | left outer join with another collection                   | see below                                             |
| `$out`            | save the result in a collection                           | `{ $out: 'staten' }`                                  |
| `$count`          | count the documents                                       | `{ $count: 'total' }`                                 |
| `$addFields`      | add computed fields                                       | `{ $addFields: { total: { $add: ['$a', '$b'] } } }`   |

### Examples

```json
// find version
db.restaurants.find({ name: /Staten Island/ }, { _id: 0, name: 1, address: 1
})
// aggregate version
db.restaurants.aggregate([
{ $match: { name: /Staten Island/ } },
{ $project: { _id: 0, name: 1, address: 1 } },
{ $sort: { name: -1 } }
])

// total number of restaurants
db.restaurants.aggregate([ { $group: { _id: null, Total: { $sum: 1 } } } ])
// number of restaurants per borough, biggest first
db.restaurants.aggregate([
{ $group: { _id: '$borough', Total: { $sum: 1 } } },
{ $sort: { Total: -1 } }
])
// group on two fields
db.restaurants.aggregate([
{ $group: { _id: { borough: '$borough', cuisine: '$cuisine' }, nb: { $sum:
1 } } }
])
// sum, average, min, max of a numeric field
db.ventes.aggregate([
{ $group: { _id: '$client', total: { $sum: '$montant' }, moyenne: { $avg:
'$montant' },
min: { $min: '$montant' }, max: { $max: '$montant' } } }
])
// collect values into an array
db.restaurants.aggregate([
{ $group: { _id: '$borough', cuisines: { $addToSet: '$cuisine' } } }
])

// HAVING equivalent: a match stage AFTER the group stage
db.restaurants.aggregate([
{ $group: { _id: '$cuisine', nb: { $sum: 1 } } },
{ $match: { nb: { $gt: 1000 } } }
])

db.restaurants.aggregate([
{ $match: { name: /Staten Island/ } },
{ $unwind: '$grades' },
{ $group: { _id: '$_id', 'Score moyen': { $avg: '$grades.score' } } }
])

var filtrage = { $match: { name: /Staten Island/ } }
var decomposerGrades = { $unwind: '$grades' }
var groupage = { $group: { _id: '$_id', 'Score moyen': { $avg:
'$grades.score' } } }
db.restaurants.aggregate([ filtrage, decomposerGrades, groupage ])

db.createCollection('managers')
db.managers.insert({ name: 'Alain Delon', age: 50, res_id: '30075445' })
db.managers.aggregate([
{ $lookup: {
from: 'restaurants', // other collection
localField: 'res_id', // field in managers
foreignField: 'restaurant_id', // field in restaurants
as: 'Restaurant' // new array field holding the matches
} }
])

db.restaurants.aggregate([
{ $match: { name: /Staten Island/ } },
{ $project: { _id: 0, name: 1, address: 1 } },
{ $out: 'staten' } // creates (or replaces) the collection staten
])
```

