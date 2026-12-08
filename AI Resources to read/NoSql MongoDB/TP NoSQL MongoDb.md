# NoSQL Databases with MongoDB: Lab Course (hhmida.github.io) — Basic Operations, Advanced Operations, and Exercises

**Author shown on every page:** Hmida Hmida

**Source files:**
- `hhmida_github_io-Basic_operations.pdf` (10 pages), page title "Basic operations", URL `hhmida.github.io/tp-nosql-mongodb/crud.html`, referred to below as **Basic**
- `hhmida_github_io-Opérations_avancées.pdf` (4 pages), page title "Opérations avancées" (Advanced operations), URL `hhmida.github.io/tp-nosql-mongodb/advanced.html`, referred to below as **Advanced**
- `hhmida_github_io-Bases_de_données_NoSQL_avec_MongoDB.pdf` (3 pages), page title "Bases de données NoSQL avec MongoDB" (NoSQL databases with MongoDB), URL `hhmida.github.io/tp-nosql-mongodb/exercice.html`, referred to below as **Exercises**

> **Note on ordering:** The three files are arranged in the logical course order: basic operations (Part A), advanced operations (Part B), then the lab exercises (Part C). Code is kept verbatim, including typos present in the source (for example `dropDatabse`); code comments and all prose are translated into English. Some passages are already in English in the source (Update Example 3 and its exercise).

---

## Part A. Basic Operations (CRUD)

> **[Diagram / Visual — (Basic p. 1)]:** A banner graphic with four line icons labeled CREATE (a pencil on a sheet), READ (an open book), UPDATE (a circular arrow), and DELETE (a circled X), above the large letters "C R U D". Takeaway: the four basic data operations.

### A.1 Format of MongoDB Commands (Basic p. 1)

**Call formats**

```javascript
//Call an operation on the current database
db.operation();

//Call an operation on the collection
db.collection.operation();
```

### A.2 Listing Databases (Basic p. 1)

**show**

See the existing databases:

```javascript
show dbs
```

To see the selected database:

```javascript
db
```

### A.3 Selecting or Creating a Database (Basic p. 1)

This is the database that will be active and is represented by the prefix `db`. All operations executed afterwards are executed on this database.

**use**

```javascript
use nom_base
```

*(`nom_base` = "database name".)*

**Example**

Create a database `bibliotheque` (library):

```javascript
use bibliotheque
```

### A.4 Dropping the Current Database and Listing Database Operations (Basic p. 2)

**dropDatabse** *(spelling as in the source)*

```javascript
db.dropDatabse();
```

Display the list of operations on a database:

```javascript
db.help();
```

### A.5 Collections of the Current Database (Basic p. 2)

**Creating a collection**

```javascript
db.createCollection("nom")
```

**Example:** Create a collection `livres` (books):

```javascript
db.createCollection("livres");
```

**List the collections**

```javascript
show collections
```

**Drop a collection**

```javascript
db.nom_collection.drop();
```

### A.6 Inserting Documents (Basic pp. 2-3)

A document is inserted into a collection. It is possible to use the methods `insert()`, `insertOne()` or `insertMany()`.

**Example**

```javascript
db.livres.insert({
"Titre":"Mongodb: the definitive guide, 2nd edition",
"Catégorie":"Informatique",
"Pages":434,
"Année":2013,
"Prix":42.73,
"Résumé":"This updated second edition provides guidance for database developers,
advanced configuration for system administrators, and an overview of the concepts
and use cases for other people on your project.",
"Langue":"EN",
"ISBN":9781449344689,
"Editeur":{"Nom":"","Pays":""},
"Auteurs":[{"Nom":"Chodorow","Prénom":"Kristina"}],
"Mots clés":["MongoDB","NoSQL","Database"]
});
```

*(Field translations: Titre = title, Catégorie = category (value "Informatique" = "Computer science"), Pages, Année = year, Prix = price, Résumé = summary, Langue = language, Editeur = publisher (Nom = name, Pays = country), Auteurs = authors (Nom = last name, Prénom = first name), Mots clés = keywords.)*

**Exercise**

Add the book having this cover:

> **[Diagram / Visual — (Basic p. 3)]:** A book cover image. Top right: "Addison Wesley Data & Analytics Series" with a red triangle logo. Center title: "PRACTICAL DATA SCIENCE with Hadoop and Spark" over a background of overlapping colorful triangles (orange, green, blue, pink, yellow, purple) on a dark triangular shape. Subtitle: "Designing and Building Effective Analytics at Scale". Authors at the bottom: "OFER MENDELEVITCH, CASEY STELLA, DOUGLAS EADLINE". Takeaway: the student must insert a document for this book, using the book's information as in the preceding example.

> **Note:**
> - MongoDB associates a unique identifier called `_id` with each document, and assigns it a value if it is not explicitly given.
> - MongoDB performs no structure checks or other constraints on the data. These checks will be carried out. *(Sentence as written in the source; the agent performing the checks is not stated.)*

### A.7 Importing Data (Basic p. 4)

#### A.7.1 Importing with Compass

To populate the database with existing data in a supported format (JSON, CSV, TSV), use Compass.

1. Download `restaurants.json` and unzip its content.
2. Create a database "emplacements".
3. Create a collection "restaurants".
4. Select the collection "restaurants" and click the "Add data" button, then "Import file".
5. Select the file `restaurants.json` and import.

#### A.7.2 Importing with mongoimport

1. Download `restaurants.json` and unzip its content.
2. Copy the file `restaurants.json` to the container: `docker cp restaurants.json mongodb:/`
3. Connect to the container: `docker exec -it mongodb bash`
4. Launch `mongosh` and create: a. A database "emplacements". b. A collection "restaurants". *(The source numbers both sub-items "a.".)*
5. Quit `mongosh` and import the file `restaurants.json` with the command:

```bash
mongoimport -d emplacements -c restaurants /restaurants.json
```

### A.8 Querying with the find Method (Basic pp. 4-8)

The `find()` method is what performs querying in MongoDB.

The queries will be run on the restaurants database imported previously:

```javascript
use emplacements
```

#### A.8.1 Format of the find Method and Projection (Basic pp. 4-5)

`find` has 2 optional parameters, also expressed in JSON format. The first represents the filtering query (the `WHERE` clause in SQL). The second parameter expresses the projection operation.

```javascript
db.collection.find(query, projection);
```

**Projection**

```javascript
{clé:<0,1>}
```

*(`clé` = "key", i.e., the field name.)*

`0`: exclusion, `1`: inclusion

> **Details:**
> - The identifier `_id` is implicitly included in the result. To exclude it, add `_id:0`.
> - It is not possible to mix inclusions and exclusions, except for the `_id` field.
> - To access a field of an embedded document, use `.`: `champ1.champ2`.

**Examples**

Display the names of the restaurants and their specialties (cuisine).

```javascript
db.restaurants.find({},{name:1, cuisine:1});
```

Display all the names of the restaurants and the street, and not the `_id`.

```javascript
db.restaurants.find({},{name:1, "address.street":1, _id:0});
```

#### A.8.2 Collection Contents and count (Basic p. 5)

`find()` displays the content of the collection while `count()` returns the number of documents in the collection.

**Example**

```javascript
db.restaurants.find()
db.restaurants.count()
```

#### A.8.3 Selection by Exact Value (Basic p. 5)

The equality condition is expressed as `champ:valeur` (`field:value`).

**Examples**

Find the restaurants of the borough Brooklyn.

```javascript
db.restaurants.find( { "borough" : "Brooklyn" } );
```

Find the restaurants of the borough Brooklyn offering Italian cuisine.

```javascript
db.restaurants.find( { "borough" : "Brooklyn", "cuisine":"Italian" } )
```

Find the restaurants without a name ().

```javascript
db.restaurants.find( { "name" : null } );
```

*(The source shows empty parentheses "()" after "name"; transcribed as written.)*

#### A.8.4 Selection with Regular Expressions (Basic pp. 5-6)

With text-type fields, MongoDB accepts regular expressions in the format `"champ":/regex/options`.

| Option | Description |
|---|---|
| `i` | case-insensitive. |
| `m` | Multiline. |

**Examples**

Find the restaurants whose name contains Pizza, ignoring case.

```javascript
db.restaurants.find( { "name" : /pizza/i});
```

Find the restaurants whose name starts with 'A'.

```javascript
db.restaurants.find( { "name" : /^A/});
```

Find the restaurants whose name is made up of 7 characters.

```javascript
db.restaurants.find( { "name" : /^.{7}$/});
```

#### A.8.5 Filtering with Operators (Basic pp. 6-7)

To build the selection criteria, several operators can be used in the query according to the format: `{champ1:{<opérateur>:<valeur1>, ...}` *(brace balance as in the source)*

**The operators**

| Operator | Role | Example |
|---|---|---|
| `$gt`, `$gte` | >, >= | `"champ":{"$gt":10}` |
| `$lt`, `$lte` | <, <= | `"champ":{"$lt":10}` |
| `$ne` | != | `"champ":{"$ne":10}` |
| `$in`, `$nin` | IN, NOT IN | `"champ":{"$in":[10,20,30]}` |
| `$or` | logical OR | `"$or":[{"champ":{"$gt":10}},{"champ":{"$lt":5}}]` |
| `$and` | logical AND | `"$and":[{"champ":{"$gt":10}},{"champ":{"$lt":5}}]` |
| `$not` | negation | `"champ":{"$not":{"$gt":10}}` |
| `$exists` | Existence of the key in the document | `"champ":{"$exists":1}` |
| `$size` | size of an array field | `"champTableau":{"$size":5}` |
| `$elemMatch` | joint verification of several conditions on one element of the array | `"champTableau":{$elemMatch:{"champInterne":{$gt:5}}}` |

#### A.8.6 Filtering Examples with Operators (Basic pp. 7-8)

**Example 1**

Find the names and scores of the Manhattan restaurants that received at least one score lower than 10.

```javascript
db.restaurants.find( {
borough:"Manhattan",
"grades.score":{"$lt":10}
},
{name:1,"grades.score":1, _id:0});
```

**Example 2**

Find the names and scores of the Manhattan restaurants with scores all lower than 10.

```javascript
db.restaurants.find( {
borough:"Manhattan",
"grades.score":{$not:{"$gte":10}}
},
{name:1,"grades.score":1, _id:0});
```

**Example 3**

Find the restaurants that have an evaluation with a grade 'C' with a score lower than 40.

```javascript
db.restaurants.find({
"grades" :{
$elemMatch :{
"grade" : "C",
"score" : {$lt :40}
}
}
},
{"grades.grade":1,"grades.score":1, _id:0});
```

> **Details:** `$elemMatch` makes it possible to check the conditions on the same element of the array. Without this operator, one obtains evaluations with scores different from 30 or grades different from C. Check the results of the query without `$elemMatch`:
>
> ```javascript
> db.restaurants.find({
> "grades.grade" : "C",
> "grades.score" : {$lt : 30}
> },
> {"grades.grade":1, "grades.score":1});
> ```
>
> *(The source states "40" in the Example 3 query but "30" in this explanation and query; transcribed as written.)*

**Example 4**

Find the restaurants that have exactly 4 evaluations.

```javascript
db.restaurants.find({
"grades" :{$size:4}
});
```

**Example 5**

Find the restaurants that have a longitude (the first value of coordinates) < -100.

```javascript
db.restaurants.find({
"address.coord.coordinates.0" :{$lt:-100}
});
```

#### A.8.7 Distinct Values with distinct (Basic p. 8)

To determine the distinct values of a field.

**Examples**

Find the different boroughs.

```javascript
db.restaurants.distinct("borough");
```

Find the range of the scores.

```javascript
db.restaurants.distinct("grades.score");
```

### A.9 Updating Documents (Basic pp. 8-10)

#### A.9.1 Syntax of update (Basic p. 8)

```javascript
db.collection.update(
{filtre},
{
<opérateurUpdate>:{<champ1>:<valeur1>,....},
<opérateurUpdate>:{<champ1>:<valeur1>,....},
....
},
{
"multi":true|false, //update of several documents - default false
"upsert":true|false //insertion if no document matches - default false
}
);
```

*(`filtre` = filter; `opérateurUpdate` = update operator; `champ` = field; `valeur` = value. In the source the word "false" of the `upsert` comment wraps onto the next line.)*

#### A.9.2 Update Operators (Basic pp. 8-9)

| Operator | Description | Example |
|---|---|---|
| `$currentDate` | Set a field to the current date | `$currentDate:{"champ":true}` |
| `$inc`, `$mul` | Increment, resp. multiply, the value of a field by a value | `$inc:{"champ":5}` |
| `$min`, `$max` | Modifies the field if the new value is lower, resp. higher, than the current value. | `$min:{"champ":10}` |
| `$rename` | Rename a field. | `$rename:{"champ":"nouveauChamp"}` |
| `$set` | Assigns a value to the specified field and adds it if it does not exist. | `$set:{"champ":2}` |
| `$unset` | Removes the field from the document. | `$unset:{"champ":""}` |
| `$pop` | Removes the first or last element of an array field. | `$pop:{"champTableau":-1}` (-1: first, 1: last) |
| `$pull` | Removes the elements that satisfy the condition. | `$pull:{"champTableau":condition}` |
| `$push` | Adds one or more elements to the array at a position. | `$push:{"champTableau":{$each:[valeur1, valeur2,...], $position: positionInsertion}}` |

#### A.9.3 Update Examples (Basic pp. 9-10)

**Example 1**

Change the field `borough` to 'Manhattan' and assign the current date to the field `lastupdate` of the restaurant called "The Movable Feast".

```javascript
db.restaurants.update(
{"name":"The Movable Feast"},
{
$set:{"borough":"Manhattan"},
$currentDate:{"lastUpdated":true}
}
);
```

**Example 2**

Remove the field `cuisine` and add 2 points to the first score of the restaurant "The Movable Feast".

```javascript
db.restaurants.update(
{"name":"The Movable Feast"},
{
$unset:{"cuisine":""},
$inc:{"grades.0.score":2},
}
);
```

**Example 3** *(English in the source)*

Add a comment with acceptable value for restaurants that have not received the 'C' rating.

```javascript
db.restaurants.update (
{"grades.grade" : {$not : {$eq : "C"}}},
{$set : {"comment" : "acceptable"}},
{"multi" : true}
);
```

**Exercise** *(English in the source)*

Give the command that cancels the one in example 2.

### A.10 Removing Documents with remove (Basic p. 10)

```javascript
db.collection.remove(
{filtre},
{justOne:true|false} //Optional, default false
);
```

**Example** *(English in the source)*

Remove all restaurants whose name begins with M.

```javascript
db.restaurants.remove({name:/^M.*/});
```

---

## Part B. Advanced Operations: Aggregations

> **[Diagram / Visual — (Advanced p. 1)]:** A teal line icon of a magnifying glass containing a small flow diagram: a filled box at the top with arrows leading to two lower boxes (one empty, one with a check mark) connected left to right by an arrow, with a circular arrow along the left of the lens. Takeaway: a decorative illustration of a processing pipeline.

### B.1 The aggregate Function (Advanced p. 1)

MongoDB provides the `aggregate` function, which makes it possible to create a pipeline (sequence) of operations or *stages*. It has 2 parameters: an array of operations and an optional JSON for execution options.

**aggregate**

```javascript
> db.collection.aggregate([
  {operation1:{}},
  {operation2:{}}, ...
],
{
  option1:value,
  option2:value, ...
}
);
```

### B.2 Aggregation Operators Stages (Advanced pp. 1-4)

#### B.2.1 Simple Operators (Advanced pp. 1-2)

- `{$match: {<query>}}`: A filtering operation exactly like the first parameter of the `find` query.
- `{$project: {champ1:1|0, ...}}`: This is the second parameter of `find`. It gives the output format of the documents (projection). It can also be used to change the original format.
- `{$sort: {champ1:1|-1,....}}`: Sort the final result on the values of a chosen key.

#### B.2.2 Examples 1: match, project and sort (Advanced p. 2)

**Example 1**

Display the name and the address of the restaurants whose name includes "Staten Island".

```javascript
//with find
> db.restaurants.find({name:/Staten Island/},
{_id:0, name:1, address:1}
);

//with aggregate
> db.restaurants.aggregate([
{$match:{name:/Staten Island/}},
{$project: {_id:0, name:1, address:1}}
]);
```

Sort the result in descending order of the name.

```javascript
> db.restaurants.aggregate([
{$match:{name:/Staten Island/}},
{$project: {_id:0, name:1, address:1}},
{$sort:{name:-1}}
]);
```

Sort the result in descending order of the name. *(This sentence appears a second time in the source after the code block; transcribed as written.)*

#### B.2.3 Grouping and Aggregates (Advanced pp. 2-3)

- `{$group: {_id: <expression>, <champAgrégé1>: { <accumulator1> : <expression1> },...}}`: This is the aggregation operation. It makes it possible to group the documents by value, and apply aggregate functions. The output is a new collection with the results of the aggregation. `_id` is the grouping field (precede the name of the value field with `$`). `accumulateur1` is an aggregation function: `$min`, `$max`, `$sum`, `$avg`.
- `{$unwind : <$champTableau>}`: Creates n documents from an array. It can be considered as a join between the current document of the collection and the array field. The field name is preceded by `$`.

**Example 2**

Calculate the total number of restaurants.

```javascript
> db.restaurants.aggregate([
{
$group:{_id:null, Total:{$sum:1}}
}
]);
```

Calculate the total number of restaurants per borough.

```javascript
> db.restaurants.aggregate([
{
$group:{_id:"$borough", Total:{$sum:1}}
}
]);
```

Calculate the average score of the restaurants whose name contains "Staten Island". Since the score is in the `grades` array, this array must be transformed with `$unwind`. Each stage of the pipeline can be saved in a variable to be used in several queries.

```javascript
> var filtrage = {$match:{name:/Staten Island/}};
> var decomposerGrades = {$unwind : "$grades"};
> var groupage = {$group:{_id:"$_id","Score moyen": {$avg:"$grades.score"}}};
> db.restaurants.aggregate([ filtrage, decomposerGrades, groupage]);
```

*(Variable names: filtrage = filtering, decomposerGrades = decompose grades, groupage = grouping; "Score moyen" = "Average score".)*

#### B.2.4 Joins with lookup (Advanced p. 3)

We present here the simplest syntax for an equi-join.

- `{$lookup: {from: <collection2>, localField: <champInterne>,foreignField: <chamCollection2>, as: <nouveauChampTableau>}}`: This operator performs a join (left outer join) with another collection of the database. *(`champInterne` = internal field; `nouveauChampTableau` = new array field.)*

**Example 3**

Consider a collection of the restaurant managers into which a document is inserted:

```javascript
> db.createCollection("managers");
> db.managers.insert({name:"Alain Delon",age:50,res_id:"30075445"});
```

Perform the join between `managers` and `restaurants`:

```javascript
> db.managers.aggregate([
{
$lookup:{
from:"restaurants",
localField:"res_id",
foreignField:"restaurant_id",
as:"Restaurant"
}
}
]);
```

#### B.2.5 Output with out (Advanced pp. 3-4)

- `{$out: <collection> | {db:<base>, coll:<collection}}`: This operator specifies the database and the collection where the result will be inserted.

**Example 4**

To save the result of the first query of Example 1.

```javascript
> db.restaurants.aggregate([
{$match{name:/Staten Island/},
{$project: {_id:0, name:1, address:1}},
{$out:"staten"}
]);
```

> **Transcriber's note:** The `$match` stage in this source code is written `{$match{name:/Staten Island/},` (missing colon and braces), exactly as in the source.

---

## Part C. Lab Exercises: Restaurants and Weather Database

### C.1 Exercise 1: Restaurants Questions (Exercises p. 1)

Answer the following questions:

1. Which restaurants contain digits in their names?
2. What are the names and identifiers (`restaurant_id`) of the restaurants that have not received a score > 6?
3. Find, for each restaurant, its minimal and maximal score, sorted by increasing minimal score and then decreasing maximal score.
4. How to save the answer of question 2 in a collection called "q2".
5. Add the address to each restaurant of this collection.

### C.2 Exercise 2: Weather Database and Queries (Exercises pp. 1-3)

**Setup (p. 1):**

- Create a database named "meteo" *(source wording: "Créer une bases de données portant le nom "meteo"")*.

**Import (p. 2):** Import, with Compass, the file `weather_tunisie.json` into a collection called "tunisie". (Click the link to download the file.) The structure of the documents is as follows:

```json
{
"_id":{"$oid":"61b665de7e8b7517e3d478bd"},
"lat":33.5444, //latitude
"lon":9.9716, //longitude
"daily":[ //the 8-day forecasts starting from today, each
contains the following information:
{
"dt":{"$date":"2021-12-12T12:00:00.000Z"}, //date of the forecast
"sunrise":{"$date":"2021-12-12T07:15:08.000Z"}, //sunrise
"sunset":{"$date":"2021-12-12T17:12:48.000Z"}, //sunset
"moonrise":{"$date":"2021-12-12T13:33:00.000Z"}, //moonrise
"moonset":{"$date":"2021-12-12T00:57:00.000Z"}, //moonset
"moon_phase":0.29, //moon phase
"temp":{ //temperature
"day":10.81, // of the day
"min":6.19, // minimum
"max":12.11, // maximum
"night":10.43, // during the night
"eve":9.85, // in the evening
"morn":6.56 // in the morning
},
"feels_like":{ // perceived temperature
"day":9.15, // of the day
"night":8.94, // during the night
"eve":9.43, // in the evening
"morn":3.67 // in the morning
},
"pressure":1023, // atmospheric pressure
"humidity":46, //humidity in percent
"wind_speed":7.89, //wind speed
"wind_deg":324, //wind direction in degrees
"weather":[ // the weather
{"id":802,"main":"Clouds","description":"partiellement
nuageux","icon":"03d"}],
"clouds":34 // clouds
},
… // rest of the forecasts of the following days
],
"name":"Matmata" // name of the city
}
```

*(The weather `description` value "partiellement nuageux" means "partly cloudy". The document is shown as in the source, including its line wraps and the `…` placeholder for the remaining forecasts.)*

**Queries to perform (pp. 2-3):**

1. Display the names of the cities whose name contains "bir" or "Bir".
2. Add a field called `zone` that will have one of the following values according to its latitude:
   - `sud` (south) if latitude < 34
   - `centre` (center) if latitude between 34 and 36
   - `nord` (north) if latitude > 36
3. Display the names of the cities containing the letters t, b, r.
4. Display the names of the cities that have at least one forecast with a wind speed greater than 15.
5. Display the names of the cities and their humidity levels that have all humidity forecasts lower than 47.
6. Calculate the average temperature (`temp.day`) and the average wind speed of the city of Bizerte.
7. What is the hottest day (`temp.day`) and in which city.
8. Display the minimal and maximal temperatures, the wind speed and the description of the weather for the city of Bizerte on 15/12/2021.

### C.3 Optional Work (Exercises p. 3)

Choose one of the themes and create example queries on the restaurants database or another database of your choice.

- Indexing
- Cursor object
- Geospatial queries
- Joins with `$lookup` and multiple conditions.

---

## Table of Contents

*A French-language MongoDB lab course covering basic CRUD operations and data import, advanced aggregation pipelines ($match, $project, $sort, $group, $unwind, $lookup, $out), and graded exercises on a restaurants collection and a Tunisian weather database.*

- [NoSQL Databases with MongoDB: Lab Course (hhmida.github.io) — Basic Operations, Advanced Operations, and Exercises](#nosql-databases-with-mongodb-lab-course-hhmidagithubio--basic-operations-advanced-operations-and-exercises)
  - [Part A. Basic Operations (CRUD)](#part-a-basic-operations-crud)
    - [A.1 Format of MongoDB Commands (Basic p. 1)](#a1-format-of-mongodb-commands-basic-p-1)
    - [A.2 Listing Databases (Basic p. 1)](#a2-listing-databases-basic-p-1)
    - [A.3 Selecting or Creating a Database (Basic p. 1)](#a3-selecting-or-creating-a-database-basic-p-1)
    - [A.4 Dropping the Current Database and Listing Database Operations (Basic p. 2)](#a4-dropping-the-current-database-and-listing-database-operations-basic-p-2)
    - [A.5 Collections of the Current Database (Basic p. 2)](#a5-collections-of-the-current-database-basic-p-2)
    - [A.6 Inserting Documents (Basic pp. 2-3)](#a6-inserting-documents-basic-pp-2-3)
    - [A.7 Importing Data (Basic p. 4)](#a7-importing-data-basic-p-4)
    - [A.8 Querying with the find Method (Basic pp. 4-8)](#a8-querying-with-the-find-method-basic-pp-4-8)
    - [A.9 Updating Documents (Basic pp. 8-10)](#a9-updating-documents-basic-pp-8-10)
    - [A.10 Removing Documents with remove (Basic p. 10)](#a10-removing-documents-with-remove-basic-p-10)
  - [Part B. Advanced Operations: Aggregations](#part-b-advanced-operations-aggregations)
    - [B.1 The aggregate Function (Advanced p. 1)](#b1-the-aggregate-function-advanced-p-1)
    - [B.2 Aggregation Operators Stages (Advanced pp. 1-4)](#b2-aggregation-operators-stages-advanced-pp-1-4)
  - [Part C. Lab Exercises: Restaurants and Weather Database](#part-c-lab-exercises-restaurants-and-weather-database)
    - [C.1 Exercise 1: Restaurants Questions (Exercises p. 1)](#c1-exercise-1-restaurants-questions-exercises-p-1)
    - [C.2 Exercise 2: Weather Database and Queries (Exercises pp. 1-3)](#c2-exercise-2-weather-database-and-queries-exercises-pp-1-3)
    - [C.3 Optional Work (Exercises p. 3)](#c3-optional-work-exercises-p-3)
