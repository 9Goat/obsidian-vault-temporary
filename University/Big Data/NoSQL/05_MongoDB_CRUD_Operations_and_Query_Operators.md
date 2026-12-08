---
title: "05 - MongoDB CRUD Operations and Query Operators"
type: exam-note
course: NoSQL
module: "Module 3 - MongoDB CRUD & Querying"
status: to-study
confidence: low
source: "TP NoSQL MongoDb.md (Part A), course: NoSQL mongodb.md (4.10-4.17, 4.19-4.20), mongo and hive cramming.md"
source_section: "Basic Operations, CRUD Queries & Operators"
tags:
  - exam-prep
  - nosql
  - mongodb
  - crud
  - operators
---

# 05 - MongoDB CRUD Operations and Query Operators

This chapter covers MongoDB shell database/collection management, data import (Compass & `mongoimport`), **Create / Read / Update / Delete** operations, projections, regular expressions, query & update operator cheat sheets, and single-document write atomicity.

- [[#1. Database & Collection Commands]]
- [[#2. Importing Data (Compass & mongoimport)]]
- [[#3. Create: Inserting Documents]]
- [[#4. Read: find, findOne, Projections & Modifiers]]
- [[#5. Query Operators Cheat Sheet & Exam Traps]]
- [[#6. Update: update, updateOne, updateMany & Update Operators]]
- [[#7. Delete: remove, deleteOne & deleteMany]]
- [[#8. Atomicity & Document Growth]]
- [[#9. Worked Examples]]
- [[#10. Active Recall Self-Quiz]]

---

## 1. Database & Collection Commands

```javascript
// Call formats
db.operation();            // operation on current database
db.collection.operation(); // operation on collection

// Database commands
show dbs                   // list existing databases
db                         // show currently selected database
use bibliotheque           // select (or create on first insert) a database
db.dropDatabase()          // drop the CURRENT database (note: TP source misspells it dropDatabse())
db.help()                  // list database operations

// Collection commands
db.createCollection("livres") // create a collection
show collections              // list collections in current database
db.livres.drop()              // drop a collection
```

---

## 2. Importing Data (Compass & `mongoimport`)

### Method 1: MongoDB Compass (GUI)
1. Download `restaurants.json` and unzip it.
2. Create database `emplacements` and collection `restaurants`.
3. Select `restaurants` $\to$ **Add data** $\to$ **Import file** $\to$ select `restaurants.json`.

### Method 2: `mongoimport` (CLI / Docker)
```bash
docker cp restaurants.json mongodb:/
docker exec -it mongodb bash
# Inside mongosh: create database "emplacements" and collection "restaurants", then quit mongosh
mongoimport -d emplacements -c restaurants /restaurants.json
```

---

## 3. Create: Inserting Documents

Methods: `insert()`, `insertOne()`, `insertMany()`.
- If `_id` is omitted, MongoDB automatically generates a 12-byte `ObjectId`.
- MongoDB performs no rigid schema checks on insert.

```javascript
db.livres.insertOne({
  Titre: "Mongodb: the definitive guide, 2nd edition",
  Catégorie: "Informatique",
  Pages: 434,
  Année: 2013,
  Prix: 42.73,
  Langue: "EN",
  ISBN: 9781449344689,
  Editeur: { Nom: "", Pays: "" },
  Auteurs: [{ Nom: "Chodorow", Prénom: "Kristina" }],
  "Mots clés": ["MongoDB", "NoSQL", "Database"]
});

db.livres.insertMany([
  { Titre: "Book A", Prix: 20 },
  { Titre: "Book B", Prix: 35 }
]);
```

---

## 4. Read: `find`, `findOne`, Projections & Modifiers

```javascript
db.collection.find(query, projection) // returns a cursor (shows 20 docs; type 'it' for more)
db.collection.findOne(query, projection) // returns a single document
```

**Useful cursor & collection methods:**
- `.pretty()` — formatted output
- `.sort({ field: 1 })` — `1` ascending, `-1` descending (multi-key: `.sort({ borough: 1, name: -1 })`)
- `.limit(n)` — restrict returned documents
- `db.collection.count()` / `db.collection.countDocuments(query)` — count documents
- `db.collection.distinct("field")` — unique values of a field (e.g., `db.restaurants.distinct("borough")`)
- `db.collection.findAndModify()` — atomically find and update (Slide 56)

### 4.1 Projections

Second argument of `find()`: `{ field: 1 }` (include) or `{ field: 0 }` (exclude).

> [!warning] Exam Trap / Edge Case: Projection Rules
> 1. `_id` is **included by default**. To hide it, explicitly pass `_id: 0`.
> 2. **You cannot mix inclusions (`1`) and exclusions (`0`)** in the same projection, **except** for excluding `_id` alongside inclusions (e.g., `{ name: 1, _id: 0 }` is valid; `{ name: 1, grades: 0 }` is **invalid**).
> 3. Nested fields and array indices use **quoted dot notation**: `"address.street": 1`, `"address.coord.coordinates.0"`.

**SQL Equivalent (Slide 48):**

```javascript
db.users.find({ age: { $gt: 18 } }, { name: 1, address: 1 }).limit(5)
```

```sql
SELECT _id, name, address
FROM   users
WHERE  age > 18
LIMIT  5;
```

### 4.2 Exact Match & Regular Expressions

```javascript
// Exact values (multiple keys = implicit AND)
db.restaurants.find({ borough: "Brooklyn", cuisine: "Italian" })
db.restaurants.find({ name: null }) // null or missing field

// Regular expressions: /regex/options (i = case-insensitive, m = multiline)
db.restaurants.find({ name: /pizza/i })   // contains "pizza" (any case)
db.restaurants.find({ name: /^A/ })       // starts with 'A'
db.restaurants.find({ name: /a$/ })       // ends with 'a'
db.restaurants.find({ name: /^.{7}$/ })   // exactly 7 characters
db.restaurants.find({ name: /[0-9]/ })    // contains a digit
```

---

## 5. Query Operators Cheat Sheet & Exam Traps

### 5.1 Query Operators (`$`)

| Category | Operator | Meaning / Role | Example |
| :--- | :--- | :--- | :--- |
| **Comparison** | `$gt`, `$gte` | `>`, `>=` | `{ age: { $gt: 18 } }` |
| | `$lt`, `$lte` | `<`, `<=` | `{ score: { $gte: 10, $lte: 14 } }` |
| | `$ne` | `!=` (not equal) | `{ age: { $ne: 10 } }` |
| | `$in`, `$nin` | `IN`, `NOT IN` array | `{ age: { $in: [10, 20, 30] } }` |
| **Logical** | `$or` | Logical OR | `{ $or: [{ a: { $gt: 10 } }, { a: { $lt: 5 } }] }` |
| | `$and` | Logical AND | `{ $and: [{ a: { $gt: 5 } }, { a: { $lt: 10 } }] }` |
| | `$not` | Negation of an operator | `{ "grades.score": { $not: { $gte: 10 } } }` |
| | `$nor` | Logical NOR (none match) | `{ $nor: [{ a: 1 }, { b: 2 }] }` |
| **Element** | `$exists` | Field exists in document | `{ champ: { $exists: true } }` (or `1`) |
| | `$type` | Field matches BSON type | `{ age: { $type: "number" } }` |
| **Evaluation** | `$mod` | Modulo (`[divisor, remainder]`) | `{ qty: { $mod: [4, 0] } }` |
| | `$regex` | Regex match | `{ name: { $regex: /^A/ } }` |
| | `$where` | JavaScript expression | `{ $where: "this.a > this.b" }` |
| **Array** | `$all` | Array contains **all** given elements | `{ tags: { $all: ["ssl", "security"] } }` |
| | `$size` | Array has exact length $n$ | `{ grades: { $size: 4 } }` |
| | `$elemMatch` | **Multiple conditions on the SAME array element** | `{ grades: { $elemMatch: { grade: "C", score: { $lt: 40 } } } }` |
| **Geospatial** | `$geoWithin`, `$geoIntersects`, `$near`, `$nearSphere` | Geometry containment/intersection/proximity | *(Slide 57)* |

### 5.2 Projection Operators (`$`)

| Operator | Description |
| :--- | :--- |
| `$` | Project the **first element** in an array that matches the query condition |
| `$elemMatch` | Project only the **first element** matching the specified `$elemMatch` condition |
| `$slice` | Limit the number of elements projected from an array |

> [!warning] Exam Trap / Edge Case: `$elemMatch` vs. Dot Notation on Arrays
> **Wrong intuition:** `{ "grades.grade": "C", "grades.score": { $lt: 40 } }` finds restaurants with an evaluation that has both grade `"C"` AND score `< 40`.
> **Correct fact:** Dot notation checks conditions **independently across the entire array**—one element can have grade `"C"` (with score 50) and a *different* element can have score `20` (with grade `"A"`), and the document still matches!
> Use **`$elemMatch`** whenever multiple conditions must hold on the **same single array element**:
> ```javascript
> db.restaurants.find({ grades: { $elemMatch: { grade: "C", score: { $lt: 40 } } } })
> ```

> [!warning] Exam Trap / Edge Case: "ALL elements satisfy X" using `$not`
> To find documents where **every** array score is `< 10` (no score $\ge 10$):
> - `{"grades.score": {$lt: 10}}` means **at least one** score is $< 10$.
> - `{"grades.score": {$not: {$gte: 10}}}` means **no** score is $\ge 10$ (i.e., **all** scores $< 10$).

---

## 6. Update: `update`, `updateOne`, `updateMany` & Update Operators

```javascript
db.collection.update(
  { filter },
  { <updateOperator>: { field: value }, ... },
  {
    multi: true | false,  // update all matching docs (default: false -> ONLY FIRST!)
    upsert: true | false  // insert if no document matches (default: false)
  }
);
```

Modern equivalents: `updateOne(filter, update, options)` and `updateMany(filter, update, options)`. (`save()` is a wrapper around insert/update.)

> [!warning] Exam Trap / Edge Case: `update()` Default Behavior
> `db.collection.update()` modifies **only the first matching document** by default (`multi: false`)! To update all matching documents, you **must** pass `{ multi: true }` or use `updateMany()`.

### Update Operators (`$`) Cheat Sheet

| Category | Operator | Description | Example |
| :--- | :--- | :--- | :--- |
| **Fields** | `$set` | Set field value (creates if missing) | `{ $set: { status: "A" } }` |
| | `$unset` | Remove field from document | `{ $unset: { cuisine: "" } }` |
| | `$setOnInsert` | Set value **only** if `upsert` inserts | `{ $setOnInsert: { createdAt: new Date() } }` |
| | `$inc` | Increment (or decrement with negative) | `{ $inc: { "grades.0.score": 2 } }` |
| | `$mul` | Multiply field value | `{ $mul: { price: 1.1 } }` |
| | `$min`, `$max` | Update only if new value is lower / higher | `{ $min: { lowScore: 10 } }` |
| | `$rename` | Rename a field | `{ $rename: { a: "b" } }` |
| | `$currentDate` | Set field to current date | `{ $currentDate: { lastUpdated: true } }` |
| **Arrays** | `$push` | Add item to array | `{ $push: { arr: val } }` |
| | `$addToSet` | Add item to array **only if not already present** | `{ $addToSet: { tags: "nosql" } }` |
| | `$pop` | Remove first (`-1`) or last (`1`) array element | `{ $pop: { arr: -1 } }` |
| | `$pull` | Remove all array elements matching condition | `{ $pull: { arr: { $lt: 5 } } }` |
| | `$pullAll` | Remove multiple specified values from array | `{ $pullAll: { scores: [0, 5] } }` |
| | `$` | Positional operator: update **first** matching element | `{ $set: { "grades.$.grade": "B" } }` |
| **Array Modifiers** | `$each` | Used with `$push` / `$addToSet` to add multiple items | `{ $push: { arr: { $each: [1, 2] } } }` |
| | `$position` | Specify index to insert at with `$push` | `{ $push: { arr: { $each: [1], $position: 0 } } }` |
| | `$slice` | Limit array size after `$push` | `{ $push: { arr: { $each: [1], $slice: -5 } } }` |
| | `$sort` | Reorder documents in array after `$push` | `{ $push: { arr: { $each: [...], $sort: { score: -1 } } } }` |
| **Bitwise / Isolation** | `$bit`, `$isolated` | Bitwise AND/OR updates; operation isolation | *(Slide 57)* |

---

## 7. Delete: `remove`, `deleteOne` & `deleteMany`

```javascript
db.collection.remove({ filter }, { justOne: true | false }); // default justOne: false (deletes ALL matches!)
db.restaurants.deleteOne({ name: "Foo" });                   // deletes first match only
db.restaurants.deleteMany({ borough: "Bronx" });             // deletes all matches
db.restaurants.deleteMany({});                               // empties the collection
```

---

## 8. Atomicity & Document Growth

> [!info] Definition: Single-Document Write Atomicity
> Write operations in MongoDB are **atomic at the level of a single document**.
> - No write operation can atomically affect more than a single document or collection.
> - **Embedded data** makes atomic writes easier (one document = one atomic write).
> - **Normalized data** (references across collections) requires multiple write operations, which are **not** atomic together.
^def-atomicity

- **Document Growth (MMAPv1):** Operations like `$push` or adding fields increase document size. In the MMAPv1 storage engine, exceeding allocated space forces disk reallocation. If documents grow frequently, consider **references** instead of embedding.

---

## 9. Worked Examples

> [!example]- Worked Example 1: Cancel an Update (TP Basic, p. 10)
> **Problem:** Example 2 ran:
> ```javascript
> db.restaurants.update(
>   { "name": "The Movable Feast" },
>   { $unset: { "cuisine": "" }, $inc: { "grades.0.score": 2 } }
> );
> ```
> Give the command that cancels/reverses this operation.
>
> **Solution:**
> ```javascript
> db.restaurants.update(
>   { name: "The Movable Feast" },
>   { $set: { cuisine: "<old value>" }, $inc: { "grades.0.score": -2 } }
> );
> ```
> *(Note: Because `$unset` permanently deleted the `cuisine` value, restoring it requires supplying `<old value>`.)*

> [!example]- Worked Example 2: Book Cover Insert Exercise (TP Basic, p. 3)
> **Problem:** Insert a document into `livres` for the book shown on the cover: *"Practical Data Science with Hadoop and Spark: Designing and Building Effective Analytics at Scale"*, Addison Wesley Data & Analytics Series, by Ofer Mendelevitch, Casey Stella, Douglas Eadline.
>
> **Solution:**
> ```javascript
> db.livres.insertOne({
>   Titre: "Practical Data Science with Hadoop and Spark",
>   SousTitre: "Designing and Building Effective Analytics at Scale",
>   Editeur: { Nom: "Addison Wesley", Serie: "Data & Analytics Series" },
>   Auteurs: [
>     { Nom: "Mendelevitch", Prénom: "Ofer" },
>     { Nom: "Stella", Prénom: "Casey" },
>     { Nom: "Eadline", Prénom: "Douglas" }
>   ]
> });
> ```

---

## 10. Active Recall Self-Quiz

> [!question]- Q1: What is wrong with the projection `{ name: 1, grades: 0, _id: 0 }`?
> **Answer:** It mixes an inclusion (`name: 1`) and an exclusion (`grades: 0`). MongoDB forbids mixing `1` and `0` in a projection except when excluding `_id` (`_id: 0`) alongside inclusions.

> [!question]- Q2: Contrast `db.restaurants.update(filter, update)` vs. `db.restaurants.remove(filter)` in terms of how many documents they affect by default.
> **Answer:** `update()` modifies **only 1 document** by default (`multi: false`), whereas `remove()` deletes **all matching documents** by default (`justOne: false`).

> [!question]- Q3: Why is `db.etudiants.find({ "matières.ds": { $not: { $lt: 8 } }, "matières.examen": { $not: { $lt: 8 } } })` used instead of `$lt: 8` or `$ne`?
> **Answer:** Using `{$not: {$lt: 8}}` ensures that **no** element in `matières` has a `ds` or `examen` below 8 (i.e., **all** grades are $\ge 8$ or missing).

> [!question]- Q4: What is the difference between `$push` and `$addToSet`?
> **Answer:** `$push` always appends the value to the array (allowing duplicates), whereas `$addToSet` adds the value **only if it does not already exist** in the array.
