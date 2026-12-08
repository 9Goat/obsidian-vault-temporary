---
title: "06 - MongoDB Aggregation Pipeline and Operators"
type: exam-note
course: NoSQL
module: "Module 4 - MongoDB Aggregation"
status: to-study
confidence: low
source: "TP NoSQL MongoDb.md (Part B), course: NoSQL mongodb.md (4.18, 4.21), mongo and hive cramming.md"
source_section: "Aggregation Pipeline, Stages & Expression Operators"
tags:
  - exam-prep
  - nosql
  - mongodb
  - aggregation
---

# 06 - MongoDB Aggregation Pipeline and Operators

This chapter covers MongoDB's **Aggregation Framework** (`db.collection.aggregate()`), pipeline stages (`$match`, `$project`, `$sort`, `$limit`, `$skip`, `$unwind`, `$group`, `$lookup`, `$out`, `$merge`, `$count`, `$addFields`), **SQL `HAVING` equivalents**, and all **Aggregation Expression Operators**.

- [[#1. How the Aggregation Pipeline Works]]
- [[#2. Pipeline Stages Reference]]
- [[#3. Deep Dive: $group, $unwind, $lookup, $out & $merge]]
- [[#4. Aggregation Expression Operators Cheat Sheet]]
- [[#5. Variable-Based Pipeline Composition]]
- [[#6. Worked Examples]]
- [[#7. Active Recall Self-Quiz]]

---

## 1. How the Aggregation Pipeline Works

> [!info] Definition: Aggregation Pipeline
> `db.collection.aggregate([ stage1, stage2, ... ], { options })` processes documents through a **sequence of stages**. Each stage transforms the documents and passes the result to the next stage.
^def-aggregation

```mermaid
flowchart LR
    Docs["Input Collection\n(e.g. orders)"] --> Match["$match\n(Filter documents)"]
    Match --> Unwind["$unwind\n(Flatten array)"]
    Unwind --> Group["$group\n(Group & Accumulate)"]
    Group --> Sort["$sort / $project\n(Shape & Order)"]
    Sort --> Out["Results (or $out / $merge)"]
```

---

## 2. Pipeline Stages Reference

| Stage | Role | Syntax Example |
| :--- | :--- | :--- |
| `$match` | Filter documents (same syntax as `find()` query) | `{ $match: { status: "A" } }` |
| `$project` | Reshape documents (include/exclude/compute fields) | `{ $project: { _id: 0, name: 1, address: 1 } }` |
| `$sort` | Sort documents (`1` asc, `-1` desc) | `{ $sort: { nb: -1 } }` |
| `$limit` | Keep only first $n$ documents | `{ $limit: 5 }` |
| `$skip` | Skip first $n$ documents | `{ $skip: 10 }` |
| `$unwind` | Deconstruct an array field into 1 document per element | `{ $unwind: "$grades" }` |
| `$group` | Group by `_id` expression and compute accumulators | `{ $group: { _id: "$borough", total: { $sum: 1 } } }` |
| `$lookup` | Left outer join with another collection | `{ $lookup: { from: "...", localField: "...", foreignField: "...", as: "..." } }` |
| `$out` | Write pipeline output to a collection (creates/replaces) | `{ $out: "staten" }` or `{ $out: { db: "b", coll: "c" } }` |
| `$merge` | Merge pipeline output into an existing collection | `{ $merge: { into: "q2", on: "_id", whenMatched: "merge", whenNotMatched: "discard" } }` |
| `$count` | Count documents passing through | `{ $count: "total" }` |
| `$addFields` | Add new computed fields while keeping existing ones | `{ $addFields: { total: { $add: ["$a", "$b"] } } }` |
| `$geoNear` | Return documents near a geospatial point | *(Slide 58)* |



## 3. Deep Dive: `$group`, `$unwind`, `$lookup`, `$out` & `$merge`

### 3.1 `$group` and SQL `HAVING` Equivalent

- Inside `$group`, `_id` is the grouping key (use `null` to aggregate the entire collection into 1 result, or `"$field"` / `{ k1: "$f1", k2: "$f2" }` for grouping by one or more fields).
- **Field references** inside pipeline expressions **must** be prefixed with `$` (e.g., `"$amount"`).

> [!warning] Exam Trap / Edge Case: `WHERE` vs. `HAVING` in Aggregation
> - **`$match` BEFORE `$group`** = SQL `WHERE` (filters individual documents before grouping; also improves performance).
> - **`$match` AFTER `$group`** = SQL `HAVING` (filters the grouped results):
> ```javascript
> db.restaurants.aggregate([
>   { $group: { _id: "$cuisine", nb: { $sum: 1 } } },
>   { $match: { nb: { $gt: 1000 } } }
> ]);
> ```

### 3.2 `$unwind` (Flattening Arrays)

If a document has an array `grades` with 4 elements, `{ $unwind: "$grades" }` produces **4 separate documents**, each containing one element of `grades`. Always `$unwind` an array **before** grouping or averaging over its elements.

### 3.3 `$lookup` (Left Outer Join)

```javascript
db.managers.aggregate([
  {
    $lookup: {
      from: "restaurants",        // target collection
      localField: "res_id",       // field in input collection (managers)
      foreignField: "restaurant_id", // field in target collection (restaurants)
      as: "Restaurant"            // output array field
    }
  }
]);
```

> [!warning] Exam Trap / Edge Case: `$lookup` Output Type
> `$lookup` always produces an **array** in the `as` field (even when only 1 document matches!). If you need to filter or project fields from the joined document cleanly, follow `$lookup` with `{ $unwind: "$<as_field>" }`.

### 3.4 `$out` vs. `$merge`

- **`$out`:** Writes to a target collection, **replacing** it completely if it already exists.
- **`$merge`:** Incrementally updates/inserts into an existing collection using `on: "_id"` with `whenMatched` (`"merge"`, etc.) and `whenNotMatched` (`"discard"`, etc.).

---

## 4. Aggregation Expression Operators Cheat Sheet

*(Slide 58)*

### Accumulators (`$group` and `$project` stages)

| Operator | Description |
| :--- | :--- |
| `$sum` | Sum of values in group (`{ $sum: 1 }` counts documents) |
| `$avg` | Average of all values in group |
| `$min` | Lowest value in group |
| `$max` | Highest value in group |
| `$first` | First value in group |
| `$last` | Last value in group |
| `$push` | Array of all values for a grouped field (allows duplicates) |
| `$addToSet` | Array of **unique** values for a grouped field |
| `$stdDevPop` | Population standard deviation |
| `$stdDevSamp` | Sample standard deviation |

### Boolean & Comparison Expression Operators

- **Boolean:** `$and` (true if all true), `$or` (true if any true), `$not` (negation).
- **Comparison:** `$cmp` (integer compare), `$eq`, `$gt`, `$gte`, `$lt`, `$lte`, `$ne`.

---

## 5. Variable-Based Pipeline Composition

In `mongosh`, stages can be stored in JavaScript variables and reused across queries:

```javascript
var filtrage = { $match: { name: /Staten Island/ } };
var decomposerGrades = { $unwind: "$grades" };
var groupage = { $group: { _id: "$_id", "Score moyen": { $avg: "$grades.score" } } };
db.restaurants.aggregate([ filtrage, decomposerGrades, groupage ]);
```

---

## 6. Worked Examples

> [!example]- Worked Example 1: Order Totals by Customer (Slide 55)
> **Problem:** Given `orders` with `{cust_id: "A123", amount: 500, status: "A"}`, `{cust_id: "A123", amount: 250, status: "A"}`, `{cust_id: "B212", amount: 200, status: "A"}`, `{cust_id: "A123", amount: 300, status: "D"}`, compute total `amount` per `cust_id` for active (`status: "A"`) orders.
>
> **Solution:**
> ```javascript
> db.orders.aggregate([
>   { $match: { status: "A" } },
>   { $group: { _id: "$cust_id", total: { $sum: "$amount" } } }
> ]);
> // Results: { _id: "A123", total: 750 }, { _id: "B212", total: 200 }
> ```

> [!example]- Worked Example 2: Multi-Field Grouping & Statistics (Cramming Guide)
> **Problem:** Group restaurants by `(borough, cuisine)` count, and compute `sum`, `avg`, `min`, `max` of `montant` per `client` in `ventes`.
>
> **Solution:**
> ```javascript
> db.restaurants.aggregate([
>   { $group: { _id: { borough: "$borough", cuisine: "$cuisine" }, nb: { $sum: 1 } } }
> ]);
>
> db.ventes.aggregate([
>   {
>     $group: {
>       _id: "$client",
>       total: { $sum: "$montant" },
>       moyenne: { $avg: "$montant" },
>       min: { $min: "$montant" },
>       max: { $max: "$montant" }
>     }
>   }
> ]);
> ```

---

## 7. Active Recall Self-Quiz

> [!question]- Q1: Why must you place `$unwind: "$grades"` before `$group` when calculating a restaurant's average score?
> **Answer:** Because `$avg` in `$group` operates on scalar values across documents, not inside nested arrays of each document. `$unwind` turns each element of `grades` into its own document so `$avg: "$grades.score"` can compute the mean.

> [!question]- Q2: How do you compute the total number of documents in a collection using `$group`?
> **Answer:** Set `_id: null` so all documents fall into a single group, and use `{ $sum: 1 }`:
> `db.restaurants.aggregate([{ $group: { _id: null, Total: { $sum: 1 } } }])`.

> [!question]- Q3: When should you use `$merge` instead of `$out`?
> **Answer:** Use `$out` to create or **completely overwrite** a collection. Use `$merge` when you want to **update/enrich** an existing collection (e.g., adding `address` to `q2` while keeping existing documents and discarding non-matching ones).

> [!question]- Q4: What is the difference between `{ $push: "$cuisine" }` and `{ $addToSet: "$cuisine" }` inside `$group`?
> **Answer:** `$push` collects every value (including duplicates), while `$addToSet` collects only **distinct/unique** values into the resulting array.
