---
title: "07 - MongoDB TD3 and TP Solved Exercises"
type: exam-note
course: NoSQL
module: "Module 5 - Exam Practice & Lab Solutions"
status: to-study
confidence: low
source: "TD NoSQL mongo.md & TP NoSQL MongoDb.md"
source_section: "TD3 Part A.2.3-A.3.3, Part B; TP Part C"
tags:
  - exam-prep
  - nosql
  - mongodb
  - exercises
  - lab
---

# 07 - MongoDB TD3 and TP Solved Exercises

This chapter is the **exam-practice workbook**: every TD3 and lab (TP) exercise is preserved with its full worked solution hidden behind collapsible callouts. Attempt each problem first, then expand to verify.

- [[#1. TD3 Exercise 1: Level/Subject Normalized Queries]]
- [[#2. TD3 Exercise 2: Student Document CRUD & Aggregation]]
- [[#3. Lab (TP) Exercise 1: Restaurants Collection]]
- [[#4. Lab (TP) Exercise 2: Tunisia Weather Collection]]
- [[#5. Optional Work Themes]]
- [[#6. Active Recall Self-Quiz]]

> [!info] Data sets used
> - **TD3 Ex 1** operates on collections `niveaux`, `matières`, `enseignements`.
> - **TD3 Ex 2** operates on the `etudiants` collection.
> - **TP Ex 1** operates on the `restaurants` collection (and copies into `q2`).
> - **TP Ex 2** operates on the `tunisie` weather collection in database `meteo`.

---

## 1. TD3 Exercise 1: Level/Subject Normalized Queries

Recall the normalized model (see [[04_MongoDB_Architecture_and_Data_Modeling#5. Worked Modeling Examples from TD3]]):
`niveaux(_id, année, spécialité)`, `matières(_id, nom_matière, type)`, `enseignements(_id, id_niveau, code_matière, coefficient, volume_semaine)`.

> [!example]- Worked Example 1.1: Insert Data
> **Problem:** Insert code `"DSI31"` (year 3, specialty `"DSI"`, type `"Cours intégré"`, volume 1.5).
>
> **Solution:**
> ```javascript
> db.matières.insertOne({ _id: "DSI31", type: "Cours intégré" });
> db.niveaux.insertOne({ _id: "N_DSI3", année: 3, spécialité: "DSI" });
> db.enseignements.insertOne({ id_niveau: "N_DSI3", code_matière: "DSI31", volume_semaine: 1.5 });
> ```

> [!example]- Worked Example 1.2: Levels with a Subject Over 3 Hours/Week
> **Problem:** Find levels (year, specialty) having at least one subject with a weekly volume > 3 hours.
>
> **Solution:**
> ```javascript
> db.enseignements.aggregate([
>   { $match: { volume_semaine: { $gt: 3 } } },
>   { $lookup: { from: "niveaux", localField: "id_niveau", foreignField: "_id", as: "niveau_info" } },
>   { $unwind: "$niveau_info" },
>   { $group: { _id: "$niveau_info._id", année: { $first: "$niveau_info.année" }, spécialité: { $first: "$niveau_info.spécialité" } } },
>   { $project: { _id: 0, année: 1, spécialité: 1 } }
> ]);
> ```

> [!example]- Worked Example 1.3: 2nd-Year Specialties with a Subject Starting with 'A'
> **Problem:** Find the specialties of 2nd year having a subject whose name starts with 'A'.
>
> **Solution:**
> ```javascript
> db.enseignements.aggregate([
>   { $lookup: { from: "niveaux", localField: "id_niveau", foreignField: "_id", as: "niv" } },
>   { $unwind: "$niv" },
>   { $match: { "niv.année": 2 } },
>   { $lookup: { from: "matières", localField: "code_matière", foreignField: "_id", as: "mat" } },
>   { $unwind: "$mat" },
>   { $match: { "mat.nom_matière": /^A/ } },
>   { $group: { _id: "$niv.spécialité" } },
>   { $project: { _id: 0, spécialité: "$_id" } }
> ]);
> ```

> [!example]- Worked Example 1.4: Weekly Hour Volume of Each Level
> **Problem:** Calculate the total weekly hour volume of each level.
>
> **Solution:**
> ```javascript
> db.enseignements.aggregate([
>   { $group: { _id: "$id_niveau", volume_total: { $sum: "$volume_semaine" } } },
>   { $lookup: { from: "niveaux", localField: "_id", foreignField: "_id", as: "niveau" } },
>   { $unwind: "$niveau" },
>   { $project: { _id: 0, année: "$niveau.année", spécialité: "$niveau.spécialité", volume_total: 1 } }
> ]);
> ```

---

## 2. TD3 Exercise 2: Student Document CRUD & Aggregation

Sample document:
```json
{
  "_id": ObjectId("52ed478d266ef548d"),
  "nom": "Ben Mahmoud",
  "prénom": "Anis",
  "niveau": { "année": 1, "spécialité": "TI" },
  "matières": [
    { "libellé": "Programmation Structurée", "ds": 12.5, "examen": 11.75 },
    { "libellé": "Algorithmique I", "ds": 10, "examen": 8 }
  ],
  "groupe": 5
}
```

> [!example]- Worked Example 2.1: Add English Grades (2a)
> **Problem:** Add the subject Anglais (ds = 14.25, examen = 13) to the student above.
>
> **Solution:**
> ```javascript
> db.etudiants.updateOne(
>   { _id: ObjectId("52ed478d266ef548d") },
>   { $push: { matières: { libellé: "Anglais", ds: 14.25, examen: 13 } } }
> );
> ```

> [!example]- Worked Example 2.2: Add an `absences` Field (2b)
> **Problem:** Add an `absences` field with value 0.
>
> **Solution:**
> ```javascript
> db.etudiants.updateMany({}, { $set: { absences: 0 } });
> ```

> [!example]- Worked Example 2.3: Increment Absences for TI1 (2c)
> **Problem:** Increment by 1 the absences of TI1 students.
>
> **Solution:**
> ```javascript
> db.etudiants.updateMany(
>   { "niveau.année": 1, "niveau.spécialité": "TI" },
>   { $inc: { absences: 1 } }
> );
> ```

> [!example]- Worked Example 2.4: Delete Students with > 4 Absences (2d)
> **Problem:** Delete students whose absences exceed 4.
>
> **Solution:**
> ```javascript
> db.etudiants.deleteMany({ absences: { $gt: 4 } });
> ```

> [!example]- Worked Example 2.5: Set Group to 1 for Names Starting with "A" (2e)
> **Problem:** Change the group of students whose name starts with "A" to 1.
>
> **Solution:**
> ```javascript
> db.etudiants.updateMany({ nom: /^A/ }, { $set: { groupe: 1 } });
> ```

> [!example]- Worked Example 2.6: DSI3 Students Whose Name Starts with 'A' (2f)
> **Problem:** Students (last name, first name) of group DSI31 whose name starts with 'A'.
>
> **Solution:**
> ```javascript
> db.etudiants.find(
>   { "niveau.année": 3, "niveau.spécialité": "DSI", groupe: 1, nom: /^A/ },
>   { _id: 0, nom: 1, prénom: 1 }
> );
> ```

> [!example]- Worked Example 2.7: Students with an Exam Grade Below 10 (2g)
> **Problem:** Students (last name, first name, subjects) having an exam grade lower than 10.
>
> **Solution:**
> ```javascript
> db.etudiants.find(
>   { "matières.examen": { $lt: 10 } },
>   { _id: 0, nom: 1, prénom: 1, matières: 1 }
> );
> ```

> [!example]- Worked Example 2.8: Students with No Grade Below 8 (2h)
> **Problem:** Students (last name, first name, subjects) not having any grade < 8.
>
> **Solution:**
> ```javascript
> db.etudiants.find(
>   { "matières.ds": { $not: { $lt: 8 } }, "matières.examen": { $not: { $lt: 8 } } },
>   { _id: 0, nom: 1, prénom: 1, matières: 1 }
> );
> ```

> [!example]- Worked Example 2.9: No Grade Between 10 and 14 in "Algorithmique I" (2i)
> **Problem:** Students who do not have a grade between 10 and 14 in the subject "Algorithmique I".
>
> **Solution:** Delegates to `$elemMatch` so the two conditions apply to the same subject element:
> ```javascript
> db.etudiants.find(
>   {
>     matières: {
>       $not: {
>         $elemMatch: {
>           libellé: "Algorithmique I",
>           $or: [ { ds: { $gte: 10, $lte: 14 } }, { examen: { $gte: 10, $lte: 14 } } ]
>         }
>       }
>     }
>   },
>   { _id: 0, nom: 1, prénom: 1, matières: 1 }
> );
> ```

> [!example]- Worked Example 2.10: Number of Students per Group, Sorted Descending (2j)
> **Problem:** Calculate the number of students per group, sorted by decreasing count.
>
> **Solution:**
> ```javascript
> db.etudiants.aggregate([
>   { $group: { _id: "$groupe", nb_etudiants: { $sum: 1 } } },
>   { $sort: { nb_etudiants: -1 } }
> ]);
> ```

> [!example]- Worked Example 2.11: Average Exam Grade of "POO" in SEM21 (2k)
> **Problem:** Calculate the average exam grade of "POO" for SEM21.
>
> **Solution:**
> ```javascript
> db.etudiants.aggregate([
>   { $match: { "niveau.année": 2, "niveau.spécialité": "SEM", groupe: 1 } },
>   { $unwind: "$matières" },
>   { $match: { "matières.libellé": "POO" } },
>   { $group: { _id: null, moyenne_examen: { $avg: "$matières.examen" } } }
> ]);
> ```

---

## 3. Lab (TP) Exercise 1: Restaurants Collection

> [!example]- Worked Example 3.1: Restaurants Whose Name Contains a Digit
> **Problem:** Which restaurants contain digits in their names?
>
> **Solution:**
> ```javascript
> db.res.find({ name: /[0-9]/ }, { name: 1 });
> // or
> db.res.aggregate([{ $match: { name: /[0-9]/ } }, { $project: { name: 1 } }]);
> ```

> [!example]- Worked Example 3.2: Restaurants with No Score Above 6
> **Problem:** Names and `restaurant_id` of restaurants that have not received a score > 6.
>
> **Solution:**
> ```javascript
> db.restaurants.find(
>   { "grades.score": { $not: { $gt: 6 } } },
>   { name: 1, restaurant_id: 1, "grades.score": 1 }
> );
> ```

> [!example]- Worked Example 3.3: Min & Max Score per Restaurant
> **Problem:** For each restaurant, its minimal and maximal score, sorted by increasing minimal score then decreasing maximal score.
>
> **Solution:**
> ```javascript
> var eclaterTableau = { $unwind: "$grades" };
> var groupby = { $group: { _id: "$_id", "Score minimal": { $min: "$grades.score" }, "Score maximal": { $max: "$grades.score" } } };
> var tri = { $sort: { "Score minimal": 1, "Score maximal": -1 } };
> db.restaurants.aggregate([eclaterTableau, groupby, tri]);
> ```

> [!example]- Worked Example 3.4: Save Filtered Results to Collection q2 with $out
> **Problem:** How to save the answer of question 2 in a collection called `q2`.
>
> **Solution:**
> ```javascript
> var filtre = { $match: { "grades.score": { $not: { $gt: 6 } } } };
> var projection = { $project: { name: 1, restaurant_id: 1, "grades.score": 1 } };
> db.restaurants.aggregate([filtre, projection, { $out: "q2" }]);
> ```

> [!example]- Worked Example 3.5: Add the Address to q2 (Three Approaches)
> **Problem:** Add the address to each restaurant of collection `q2`.
>
> **Solution — Approach 1: delete & replace with an updated version via `$lookup`**
> ```javascript
> var jointure = { $lookup: { from: "restaurants", localField: "restaurant_id", foreignField: "resaurant_id", as: "restaurant" } };
> var projection = { $project: { name: 1, restaurant_id: 1, "grades.score": 1, "restaurant.address": 1 } };
> db.q2.aggregate([jointure, projection, { $out: "new_q2" }]);
> db.q2.drop();
> db.new_q2.renameCollection("q2");
> ```
> *(Note: `resaurant_id` is misspelled exactly as in the source file.)*
>
> **Solution — Approach 2: cursors + `forEach`**
> ```javascript
> db.restaurants.find().forEach(doc => {
>   db.q2.update({ _id: doc._id }, { $set: { "address": doc.address } });
> });
> ```
>
> **Solution — Approach 3: `$merge`**
> ```javascript
> db.restaurants.aggregate([
>   { $project: { address: 1 } },
>   {
>     $merge: {
>       into: "q2",
>       on: "_id",
>       whenMatched: "merge",
>       whenNotMatched: "discard"
>     }
>   }
> ]);
> ```

---

## 4. Lab (TP) Exercise 2: Tunisia Weather Collection

> [!example]- Worked Example 4.1: Cities Whose Name Contains "bir" or "Bir"
> **Solution:**
> ```javascript
> db.tunisie.find({ name: /[bB]ir/ }, { name: 1, _id: 0 });
> ```

> [!example]- Worked Example 4.2: Add a `zone` Field Based on Latitude
> **Problem:** `sud` if lat < 34, `centre` if 34 ≤ lat ≤ 36, `nord` if lat > 36.
>
> **Solution — declarative (3 updates)**
> ```javascript
> db.tunisie.updateMany({}, { $set: { zone: "centre" } });
> db.tunisie.updateMany({ lat: { $lt: 34 } }, { $set: { zone: "sud" } });
> db.tunisie.updateMany({ lat: { $gte: 36 } }, { $set: { zone: "nord" } });
> ```
>
> **Solution — imperative (`forEach`)**
> ```javascript
> db.tunisie.find().forEach(doc => {
>   z = 'centre';
>   if (doc.lat > 36) z = 'nord';
>   else if (doc.lat < 34) z = 'sud';
>   db.tunisie.update({ _id: doc._id }, { $set: { zone1: z } });
> });
> ```

> [!example]- Worked Example 4.3: Names with Letters t, r, b in Any Order (Three Variants)
> **Solution — Variant 1: independent regexes**
> ```javascript
> db.tunisie.find({ $and: [{ name: /t/i }, { name: /r/i }, { name: /b/i }] }, { name: 1, _id: 0 });
> ```
> **Solution — Variant 2: explicit permutations**
> ```javascript
> db.tunisie.find({ $or: [
>   { name: /t.*b.*r/i },
>   { name: /t.*r.*b/i },
>   { name: /b.*r.*t/i },
>   { name: /b.*t.*r/i },
>   { name: /r.*b.*t/i },
>   { name: /r.*t.*b/i }
> ] }, { name: 1, _id: 0 });
> ```
> **Solution — Variant 3: single alternation regex**
> ```javascript
> db.tunisie.find({ name: /(t.*b.*r)|(t.*r.*b)|(b.*r.*t)|(b.*t.*r)|(r.*b.*t)|(r.*t.*b)/i }, { name: 1, _id: 0 });
> ```

> [!example]- Worked Example 4.4: Daily Wind Speed Above 15
> **Solution:**
> ```javascript
> db.tunisie.find({ "daily.wind_speed": { $gt: 15 } }, { name: 1, "daily.wind_speed": 1, _id: 0 });
> ```

> [!example]- Worked Example 4.5: Cities with No Daily Humidity ≥ 47
> **Solution:**
> ```javascript
> db.tunisie.find({ "daily.humidity": { $not: { $gte: 47 } } }, { name: 1, _id: 0, "daily.humidity": 1 });
> ```

> [!example]- Worked Example 4.6: Avg Temp & Max Wind for Bizerte
> **Solution:**
> ```javascript
> db.tunisie.aggregate([
>   { $match: { name: "Bizerte" } },
>   { $unwind: "$daily" },
>   { $group: { _id: "$name", temp_moy: { $avg: "$daily.temp.day" }, vent_moy: { $max: "$daily.wind_speed" } } }
> ]);
> ```

> [!example]- Worked Example 4.7: Hottest Daily Temperature
> **Solution:**
> ```javascript
> db.tunisie.aggregate([
>   { $unwind: "$daily" },
>   { $sort: { "daily.temp.day": -1 } },
>   { $limit: 1 },
>   { $project: { name: 1, "daily.temp.day": 1, "daily.dt": 1, _id: 0 } }
> ]);
> ```

> [!example]- Worked Example 4.8: Bizerte Weather on a Given Day (Three Variants)
> **Solution — Variant 1: exact `ISODate` match**
> ```javascript
> db.tunisie.aggregate([
>   { $unwind: "$daily" },
>   { $match: { name: "Bizerte", "daily.dt": ISODate('2021-12-14T12:00:00.000+00:00') } },
>   { $project: { "daily.temp.min": 1, "daily.temp.max": 1, "daily.wind_speed": 1, "daily.weather.description": 1, _id: 0 } }
> ]);
> ```
> **Solution — Variant 2: `new Date` exact match**
> ```javascript
> db.tunisie.aggregate([
>   { $unwind: "$daily" },
>   { $match: { name: "Bizerte", "daily.dt": new Date('2021-12-14T12:00:00.000+00:00') } },
>   { $project: { "daily.temp.min": 1, "daily.temp.max": 1, "daily.wind_speed": 1, "daily.weather.description": 1, _id: 0 } }
> ]);
> ```
> **Solution — Variant 3: date-range filter** *(as written in the source; its `$match` has two separate objects, which is not a valid single-stage document)*
> ```javascript
> db.tunisie.aggregate([
>   { $unwind: "$daily" },
>   { $match: { name: "Bizerte" },
>     $and: [
>       { "daily.dt": { $gte: new Date("2021-12-15") } },
>       { "daily.dt": { $lt: new Date("2021-12-16") } }
>     ]
>   },
>   { $project: { "daily.temp.min": 1, "daily.temp.max": 1, "daily.weather.description": 1, "daily.dt": 1 } }
> ]);
> ```

> [!warning] Exam Trap / Edge Case: Invalid `$match` in Variant 3
> **Wrong intuition:** You can list `{name:"Bizerte"}` and `{$and:[...]}` as two sibling keys in the same `$match` object.
> **Correct fact:** A `$match` stage must contain a single valid query document. The source's third variant is syntactically invalid as written. The corrected form combines them, e.g.:
> ```javascript
> { $match: { name: "Bizerte", $and: [
>   { "daily.dt": { $gte: new Date("2021-12-15") } },
>   { "daily.dt": { $lt: new Date("2021-12-16") } }
> ] } }
> ```

---

## 5. Optional Work Themes

*(TP Exercises p. 3)* Choose one theme and create example queries on the restaurants database:

- **Indexing**
- **Cursor object** (`it`, `forEach`, batch handling)
- **Geospatial queries** (`$near`, `$geoWithin`, `$geoIntersects`)
- **Joins with `$lookup` and multiple conditions**

---

## 6. Active Recall Self-Quiz

> [!question]- Q1: In TD3 Ex 1.2, why is `$unwind: "$niveau_info"` required after the `$lookup`?
> **Answer:** `$lookup` always returns an array in `niveau_info`. `$unwind` converts that single-element array into a flat sub-document so `$niveau_info.année` can be accessed as a scalar in `$group`.

> [!question]- Q2: Why does the `updateMany({}, {$set:{absences:0}})` in Ex 2.2 affect every document?
> **Answer:** An empty filter `{}` matches every document in the collection, and `$set` adds the field to each matched document.

> [!question]- Q3: In TP Ex 1.5 Approach 1, why drop `q2` and rename `new_q2` at the end?
> **Answer:** `$out` cannot write into a collection that the pipeline is simultaneously reading from in a conflicting way; writing to a fresh `new_q2` then swapping avoids the conflict and keeps the `q2` name.

> [!question]- Q4: Why does Variant 1 of Ex 4.3 (`$and` of `/t/`, `/r/`, `/b/`) suffice without enumerating permutations?
> **Answer:** Because `$and` only requires each letter to appear somewhere in the name, in *any* position/order. The permutation variants are an alternative way to express the same requirement.
