# NOSQL and MongoDB: Tutorial 3 (TD3) Exercises, Corrections, and MongoDB Lab (TP) Correction

**Source files:**
- `TD3_MongoDB-1-1.pdf` (exercise sheet, 3 pages), referred to below as **TD3**
- `Correction_TD3_NoSQL_MongoDB-1.pdf` (correction, 6 pages), referred to below as **Correction TD3**
- `Correction_TP_MongoDB_1_.txt` (lab correction script, plain text; original name "Correction TP MongoDB(1).txt"), referred to below as **Correction TP**

**Header information (TD3, p. 1 and Correction TD3, p. 1):**

| Field | Value |
|---|---|
| Institution | ISET-Bizerte |
| Department | Technologies de l'Informatique (Information Technology) |
| Subject | Gestion des données massives (Big Data Management) |
| Academic year | 2022 - 2023 |
| Level | DSI3 |
| Instructor | H. HMIDA |
| TD3 title | NOSQL, MongoDB |
| Correction title | Corrigé TD3 : NoSQL et MongoDB (Correction of TD3: NoSQL and MongoDB) |

> **Note on layout:** Each question from the TD3 sheet is paired directly with its answer from the Correction TD3. The Correction TP file contains only code (no question statements); it is transcribed in full in Part B.

---

## Part A. TD3: NOSQL and MongoDB (Exercise Sheet Paired with Correction)

## A.1 Course Questions (TD3 p. 1; Correction TD3 pp. 1-2)

### A.1.1 Question 1: Objective and Characteristics of NoSQL Databases (TD3 p. 1; Correction TD3 p. 1)

**Question:** Recall the objective and the characteristics of NOSQL databases.

**Answer:**

**Objective:** Efficiently manage very large volumes of data (Big Data), often unstructured or semi-structured, while ensuring high availability and horizontal scaling that relational databases struggle to offer.

**Main characteristics:**

- **No fixed schema (Schema-less):** Flexibility in the structure of documents and records.
- **Horizontal scalability (Scale-out):** Easy distribution of data across several servers (clusters) via sharding.
- **High availability and fault tolerance:** Native replication of data across several nodes.
- **BASE model:** Basically Available, Soft state, Eventual consistency (flexibility on immediate consistency in favor of performance).

### A.1.2 Question 2: Families of NoSQL Databases (TD3 p. 1; Correction TD3 pp. 1)

**Question:** What are the families of NOSQL databases? Give one example of each family as well as the recommended type of applications.

**Answer:**

| Family | Principle | Examples | Recommended applications |
|---|---|---|---|
| Key-Value | Very fast storage as (key, value) pairs. | Redis, Riak | Session management, shopping carts, caching. |
| Document-oriented | Data stored as documents (JSON, BSON, XML). | MongoDB, CouchDB | Product catalogs, CMS, user profiles, web applications. |
| Column-oriented | Data grouped by column families rather than by rows. | Cassandra, HBase | Big Data analytics, IoT, time series, logging (logs). |
| Graph-oriented | Storage as nodes and edges (relationships). | Neo4j | Social networks, recommendation engines, fraud detection. |

### A.1.3 Question 3: Principle of the CAP Theorem (TD3 p. 1; Correction TD3 p. 2)

**Question:** State the principle of the CAP theorem.

**Answer:**

> **Definition — CAP Theorem:** Stated by Eric Brewer, the CAP theorem states that a distributed system can only guarantee two of the following three properties simultaneously:
>
> - **C (Consistency):** All nodes see exactly the same data at the same time.
> - **A (Availability):** Every request receives a response (success or failure), even if some nodes are down.
> - **P (Partition Tolerance):** The system continues to operate despite a network cut between the nodes.

> **Remark (Correction TD3, p. 2):** In a distributed environment, since partitioning (P) is unavoidable, one must choose between CP (e.g., MongoDB) and AP (e.g., Cassandra).

### A.1.4 Question 4: Comparison Table of NoSQL vs. Relational Databases (TD3 p. 1; Correction TD3 p. 2)

**Question:** Draw up a comparison table between NOSQL and relational databases.

**Answer:**

| Criteria | Relational databases (SQL) | NoSQL databases |
|---|---|---|
| Data model | Tables with rows and columns | Documents, Key-Value, Columns, Graphs |
| Schema | Rigid and predefined | Dynamic and flexible (Schema-less) |
| Scalability | Vertical (increase the power of one server) | Horizontal (add servers in a cluster) |
| Transactions | Strict ACID properties | BASE properties (eventual consistency) |
| Joins | Native and optimized (`JOIN`) | Avoided (embedding or application-level queries) |

---

## A.2 Exercise 1: Level/Subject Model, Normalized MongoDB Modeling and Queries (TD3 p. 1; Correction TD3 pp. 2-3)

### A.2.1 Exercise 1 Statement and Entity/Association Model (TD3 p. 1)

**Statement:** Consider the following entity/association model:

> **[Diagram / Visual — (TD3 p. 1)]:** An entity/association (Merise-style) diagram with two entities connected through one association.
>
> - Left entity **Niveau** (Level) with attributes: `id_niveau` (underlined, i.e., the identifier), `année` (year), `spécialité` (specialty).
> - Center association **avoir** (to have), shown as a rounded shape, carrying two attributes: `coefficient` and `volume_semaine` (weekly volume).
> - Right entity **Matière** (Subject) with attributes: `code_matière` (underlined, i.e., the identifier), `nom_matière` (subject name), `type`.
> - Cardinalities: **1,n** on the link between Niveau and avoir, and **1,n** on the link between avoir and Matière. Takeaway: a level has one or more subjects and a subject belongs to one or more levels, with the weekly volume and the coefficient defined per (level, subject) pair.

### A.2.2 Exercise 1, Question 1: Normalized MongoDB Modeling (TD3 p. 1; Correction TD3 p. 2)

**Question:** Propose a normalized modeling under MongoDB, specifying the document structures and the collections. What are the advantages and limits of this modeling?

**Answer:** In a normalized approach (by reference), three distinct collections are created to avoid redundancy, corresponding to the two entities (`Niveau`, `Matière`) and to the association carrying properties (`avoir`):

```javascript
// Collection: niveaux
{ "_id": "N1", "année": 3, "spécialité": "DSI" }

// Collection: matières
{ "_id": "DSI31", "nom_matière": "Gestion des données massives", "type": "Cours intégré" }

// Collection: enseignements (association avoir)
{ "_id": ObjectId("..."), "id_niveau": "N1", "code_matière": "DSI31", "coefficient": 2, 
"volume_semaine": 1.5 }
```

- **Advantages:** No data duplication; simple and consistent updates (changing the name of a subject is done in a single place).
- **Limits:** Requires several queries or the costly use of the `$lookup` operator (joins) to reconstruct the complete information.

### A.2.3 Exercise 1, Question 2: MongoDB Queries (TD3 p. 1; Correction TD3 p. 3)

#### A.2.3.1 Exercise 1, Query 2a: Insert Data

**Question:** Insert the following data (code: "DSI31", year: 3, specialty: "DSI", type: "Cours intégré", volume_semaine: 1.5).

**Answer:**

```javascript
db.matières.insertOne({ _id: "DSI31", type: "Cours intégré" });
db.niveaux.insertOne({ _id: "N_DSI3", année: 3, spécialité: "DSI" });
db.enseignements.insertOne({ id_niveau: "N_DSI3", code_matière: "DSI31", volume_semaine: 
1.5 });
```

#### A.2.3.2 Exercise 1, Query 2b: Levels with a Subject of More Than 3 Hours per Week

**Question:** Find the levels (year, specialty) that have at least one subject with a volume greater than 3 hours per week.

**Answer:**

```javascript
db.enseignements.aggregate([
 { $match: { volume_semaine: { $gt: 3 } } },
 { $lookup: { from: "niveaux", localField: "id_niveau", foreignField: "_id", as: 
"niveau_info" } },
 { $unwind: "$niveau_info" },
 { $group: { _id: "$niveau_info._id", année: { $first: "$niveau_info.année" }, spécialité: 
{ $first: "$niveau_info.spécialité" } } },
 { $project: { _id: 0, année: 1, spécialité: 1 } }
]);
```

#### A.2.3.3 Exercise 1, Query 2c: Second-Year Specialties with a Subject Starting with 'A'

**Question:** Find the specialties of 2nd year that have a subject whose name starts with 'A'.

**Answer:**

```javascript
db.enseignements.aggregate([
 { $lookup: { from: "niveaux", localField: "id_niveau", foreignField: "_id", as: "niv" } },
 { $unwind: "$niv" },
 { $match: { "niv.année": 2 } },
 { $lookup: { from: "matières", localField: "code_matière", foreignField: "_id", as: 
"mat" } },
 { $unwind: "$mat" },
 { $match: { "mat.nom_matière": /^A/ } },
 { $group: { _id: "$niv.spécialité" } },
 { $project: { _id: 0, spécialité: "$_id" } }
]);
```

#### A.2.3.4 Exercise 1, Query 2d: Weekly Hour Volume of Each Level

**Question:** Calculate the hour volume of each level.

**Answer:**

```javascript
db.enseignements.aggregate([
 { $group: { _id: "$id_niveau", volume_total: { $sum: "$volume_semaine" } } },
 { $lookup: { from: "niveaux", localField: "_id", foreignField: "_id", as: "niveau" } },
 { $unwind: "$niveau" },
 { $project: { _id: 0, année: "$niveau.année", spécialité: "$niveau.spécialité", 
volume_total: 1 } }
]);
```

---

## A.3 Exercise 2: Student Document, Relational Schema, CRUD and Aggregation Queries (TD3 p. 2; Correction TD3 pp. 3-5)

### A.3.1 Exercise 2 Statement and Sample Student Document (TD3 p. 2)

**Statement:** Consider the following MongoDB document:

```json
{
    "_id": ObjectId("52ed478d266ef548d"),
    "nom": "Ben Mahmoud",
    "prénom": "Anis",
    "niveau": {
        "année" :1,
        "spécialité" : "TI"
    },
    "matières": [
        {"libellé": "Programmation Structurée", "ds": 12.5, "examen": 11.75},
        {"libellé": "Algorithmique I", "ds": 10, "examen": 8}
    ],
    "groupe": 5
}
```

> **[Diagram / Visual — (TD3 p. 2)]:** A code-editor screenshot (14 numbered lines) showing the document above. The `_id` line is underlined by the editor as a warning. Fields: `_id`, `nom` ("Ben Mahmoud"), `prénom` ("Anis"), embedded sub-document `niveau` (`année`: 1, `spécialité`: "TI"), array `matières` of two sub-documents (each with `libellé`, `ds`, `examen`), and `groupe`: 5. Field-name translations: nom = last name, prénom = first name, niveau = level, année = year, spécialité = specialty, matières = subjects, libellé = label/title, ds = continuous-assessment (in-class test) grade, examen = exam grade, groupe = group.

### A.3.2 Exercise 2, Question 1: Equivalent Relational Schema (TD3 p. 2; Correction TD3 p. 3)

**Question:** Find a relational schema that is equivalent to this document.

**Answer:**

```text
Etudiant (#id_etudiant, nom, prénom, groupe, #id_niveau)
Niveau (#id_niveau, année, spécialité)
Matière (#id_matiere, libellé)
Note (#id_etudiant, #id_matiere, ds, examen)
```

### A.3.3 Exercise 2, Question 2: MongoDB Queries (TD3 p. 2; Correction TD3 pp. 4-5)

> **Note:** The correction (p. 4) states that these queries use the collection `etudiants`.

#### A.3.3.1 Exercise 2, Query 2a: Add English Grades

**Question:** Add the grades for the subject Anglais (English) (ds = 14.25 and examen 13) for the student shown in the figure above.

**Answer:**

```javascript
db.etudiants.updateOne(
 { _id: ObjectId("52ed478d266ef548d") },
 { $push: { matières: { libellé: "Anglais", ds: 14.25, examen: 13 } } }
);
```

#### A.3.3.2 Exercise 2, Query 2b: Add an absences Field

**Question:** Add an "absences" field with value 0.

**Answer:**

```javascript
db.etudiants.updateMany({}, { $set: { absences: 0 } });
```

#### A.3.3.3 Exercise 2, Query 2c: Increment Absences for TI1 Students

**Question:** Increment by 1 the absences of the TI1 students.

**Answer:**

```javascript
db.etudiants.updateMany(
 { "niveau.année": 1, "niveau.spécialité": "TI" },
 { $inc: { absences: 1 } }
);
```

#### A.3.3.4 Exercise 2, Query 2d: Delete Students with More Than 4 Absences

**Question:** Delete the students whose absences have exceeded 4.

**Answer:**

```javascript
db.etudiants.deleteMany({ absences: { $gt: 4 } });
```

#### A.3.3.5 Exercise 2, Query 2e: Change the Group of Students Whose Name Starts with "A"

**Question:** Change the group of the students whose name starts with "A" to the value 1.

**Answer:**

```javascript
db.etudiants.updateMany({ nom: /^A/ }, { $set: { groupe: 1 } });
```

#### A.3.3.6 Exercise 2, Query 2f: Students of Group DSI31 Whose Name Starts with 'A'

**Question:** The students (last name and first name) of group DSI31 whose name starts with 'A'.

**Answer:**

```javascript
db.etudiants.find(
 { "niveau.année": 3, "niveau.spécialité": "DSI", groupe: 1, nom: /^A/ },
 { _id: 0, nom: 1, prénom: 1 }
);
```

#### A.3.3.7 Exercise 2, Query 2g: Students with an Exam Grade Below 10

**Question:** The students (last name, first name, subjects) having an exam grade lower than 10.

**Answer:**

```javascript
db.etudiants.find(
 { "matières.examen": { $lt: 10 } },
 { _id: 0, nom: 1, prénom: 1, matières: 1 }
);
```

#### A.3.3.8 Exercise 2, Query 2h: Students with No Grade Below 8

**Question:** The students (last name, first name, subjects) not having any grade < 8.

**Answer:**

```javascript
db.etudiants.find(
 { "matières.ds": { $not: { $lt: 8 } }, "matières.examen": { $not: { $lt: 8 } } },
 { _id: 0, nom: 1, prénom: 1, matières: 1 }
);
```

#### A.3.3.9 Exercise 2, Query 2i: Students with No Grade Between 10 and 14 in "Algorithmique I"

**Question (as written in TD3 p. 2):** The students (last name, first name, subjects) who do not have a grade between 10 and 14 in the subject "Algorithmique I".

**Answer (Correction TD3 p. 5; the correction heading reads "who do not have a grade between 10 and 14"):**

```javascript
db.etudiants.find(
 {
 matières: {
 $not: {
 $elemMatch: {
 libellé: "Algorithmique I",
 $or: [ { ds: { $gte: 10, $lte: 14 } }, { examen: { $gte: 10, $lte: 14 } } ]
 }
 }
 }
 },
 { _id: 0, nom: 1, prénom: 1, matières: 1 }
);
```

#### A.3.3.10 Exercise 2, Query 2j: Number of Students per Group, Sorted Descending

**Question:** Calculate the number of students per group. The result is sorted by decreasing number of students.

**Answer:**

```javascript
db.etudiants.aggregate([
 { $group: { _id: "$groupe", nb_etudiants: { $sum: 1 } } },
 { $sort: { nb_etudiants: -1 } }
]);
```

#### A.3.3.11 Exercise 2, Query 2k: Average Exam Grade of "POO" in SEM21

**Question:** Calculate the average exam grade of the subject "POO" for SEM21.

**Answer:**

```javascript
db.etudiants.aggregate([
 { $match: { "niveau.année": 2, "niveau.spécialité": "SEM", groupe: 1 } },
 { $unwind: "$matières" },
 { $match: { "matières.libellé": "POO" } },
 { $group: { _id: null, moyenne_examen: { $avg: "$matières.examen" } } }
]);
```

---

## A.4 Exercise 3: Sales Application, NoSQL Modeling with JSON Documents (TD3 p. 3; Correction TD3 p. 6)

### A.4.1 Exercise 3 Statement and Relational Schema of the Sales Application (TD3 p. 3)

**Statement:** Below is the relational schema of a sales application:

> **[Diagram / Visual — (TD3 p. 3)]:** A relational schema diagram with five tables linked by foreign-key lines (key icons mark primary keys; "#" marks numeric fields). The tables and their columns are transcribed below. Relationships: `COMMANDES.NUMERO_CLIENT` → `CLIENTS`; `CLIENTS.NUM_REPRESENTANT` → `REPRESENTANTS`; `LIGNES_COMMANDES.NUMERO_COMMANDE` → `COMMANDES`; `LIGNES_COMMANDES.NUMERO_ARTICLE` → `ARTICLES`.

**Table REPRESENTANTS (sales representatives):**

| Column | Type | Key |
|---|---|---|
| NUM_REPRESENTANT | int(3) | Primary key |
| NOM | char(12) | |
| PRENOM | varchar(20) | |
| ADRESSE | char(70) | |
| VILLE | char(16) | |
| ETAT | char(10) | |
| CODE_POSTAL | int(5) | |
| TOTAL_COMMISSION | float | |
| TAUX_COMMISSION | float | |

**Table COMMANDES (orders):**

| Column | Type | Key |
|---|---|---|
| NUMERO_COMMANDE | int(8) | Primary key |
| DATE_COMMANDE | date | |
| NUMERO_CLIENT | int(6) | Foreign key (CLIENTS) |

**Table CLIENTS (customers):**

| Column | Type | Key |
|---|---|---|
| NUMERO_CLIENT | int(6) | Primary key |
| NOM | char(12) | |
| PRENOM | varchar(20) | |
| ADRESSE | char(70) | |
| VILLE | char(16) | |
| ETAT | char(10) | |
| CODE_POSTAL | int(5) | |
| SOLDE | float | |
| LIMITE_CREDIT | float | |
| NUM_REPRESENTANT | int(3) | Foreign key (REPRESENTANTS) |

**Table LIGNES_COMMANDES (order lines):**

| Column | Type | Key |
|---|---|---|
| NUMERO_COMMANDE | int(8) | Primary key (part) / Foreign key (COMMANDES) |
| NUMERO_ARTICLE | char(8) | Primary key (part) / Foreign key (ARTICLES) |
| QUANTITE_COMMANDE | int(15) | |
| PRIX_FACTURE | float | |

**Table ARTICLES (items/products):**

| Column | Type | Key |
|---|---|---|
| NUMERO_ARTICLE | char(8) | Primary key |
| DESCRIPTION | char(60) | |
| STOCK_DISPO | int(3) | |
| CATEGORIE | char(15) | |
| MAGASIN | int(3) | |
| PRIX_UNITAIRE | float | |

**Task:** Propose a modeling, following the NOSQL approach, via JSON documents for the following needs:

1. We want to store the **customer** behavior by collecting information on the customers, information on the products purchased (description) as well as the prices of these products.
2. We want to store the **representative** behavior by collecting information on the representative, on the customers with whom he/she dealt as well as the dates of orders placed by these customers.

### A.4.2 Exercise 3, Need 1: Collection comportement_clients (Customer Behavior) (Correction TD3 p. 6)

```json
{
 "_id": 1001,
 "nom": "Dupont",
 "prenom": "Jean",
 "adresse": "12 Rue de la République",
 "ville": "Bizerte",
 "etat": "TN",
 "code_postal": "7000",
 "solde": 450.5,
 "limite_credit": 2000.0,
 "produits_achetes": [
 {
 "numero_article": "ART00123",
 "description": "Clavier mécanique sans fil",
 "prix_unitaire": 120.0,
 "prix_facture": 115.0
 },
 {
 "numero_article": "ART00456",
 "description": "Écran 24 pouces Full HD",
 "prix_unitaire": 450.0,
 "prix_facture": 450.0
 }
 ]
}
```

*(Value translations: "Clavier mécanique sans fil" = "Wireless mechanical keyboard"; "Écran 24 pouces Full HD" = "24-inch Full HD screen"; "adresse" = address, "ville" = city, "etat" = state, "code_postal" = postal code, "solde" = balance, "limite_credit" = credit limit, "produits_achetes" = purchased products, "prix_unitaire" = unit price, "prix_facture" = invoiced price.)*

### A.4.3 Exercise 3, Need 2: Collection comportement_representants (Representative Behavior) (Correction TD3 p. 6)

```json
{
 "_id": 105,
 "nom": "Trabelsi",
 "prenom": "Sami",
 "adresse": "Avenue Habib Bourguiba",
 "ville": "Tunis",
 "etat": "TN",
 "code_postal": "1000",
 "total_commission": 3250.75,
 "taux_commission": 0.05,
 "clients_traites": [
 {
 "numero_client": 1001,
 "nom": "Dupont",
 "prenom": "Jean",
 "ville": "Bizerte",
 "dates_commandes": [ "2023-02-14", "2023-04-03", "2023-05-19" ]
 },
 {
 "numero_client": 1008,
 "nom": "Mansour",
 "prenom": "Leila",
 "ville": "Sousse",
 "dates_commandes": [ "2023-03-10" ]
 }
 ]
}
```

*(Field translations: "total_commission" = total commission, "taux_commission" = commission rate, "clients_traites" = customers handled, "dates_commandes" = order dates.)*

---

## Part B. MongoDB Lab (TP) Correction Script (Correction TP)

> **Note:** The source file `Correction_TP_MongoDB_1_.txt` contains only the solution code; the original question statements are not included in the file. The two exercises operate on a `restaurants` collection (Exercise 1) and a `tunisie` weather collection (Exercise 2). Code is transcribed verbatim (including typos and the syntactically invalid variant noted below); only the comments are translated into English.

## B.1 Lab Exercise 1: Restaurants Collection Queries (Correction TP)

### B.1.1 Lab Exercise 1, Query 1: Restaurants Whose Name Contains a Digit

```javascript
//Exercice 1 :
// 1
db.res.find({name:/[0-9]/},{name:1});
//or 
db.res.aggregate([{$match:{name:/[0-9]/}},{$project:{name:1}}]);
```

### B.1.2 Lab Exercise 1, Query 2: Restaurants with No Score Above 6

```javascript
// 2
db.restaurants.find({"grades.score":{$not:{$gt:6}}},{"name":1,"restaurant_id":1,"grades.score":1});
```

### B.1.3 Lab Exercise 1, Query 3: Minimum and Maximum Score per Restaurant

```javascript
//3
var eclaterTableau = {$unwind : "$grades"}; 
var groupby = {$group:{_id:"$_id","Score minimal": {$min:"$grades.score"},"Score maximal": {$max:"$grades.score"}}};
var tri = {$sort:{"Score minimal":1,"Score maximal":-1}};
db.restaurants.aggregate([eclaterTableau, groupby, tri]);
```

### B.1.4 Lab Exercise 1, Query 4: Save Filtered Results to Collection q2 with $out

```javascript
//4
var filtre = {$match:{"grades.score":{$not:{$gt:6}}}};
var projection = {$project:{name:1,restaurant_id:1,"grades.score":1}}
db.restaurants.aggregate([filtre,projection ,{$out:"q2"}]);
```

### B.1.5 Lab Exercise 1, Query 5: Add the Address to q2 (Three Approaches)

```javascript
//5
//Delete and then replace with an updated version
var jointure = {$lookup:{from:"restaurants", localField:"restaurant_id",foreignField:"resaurant_id",as:"restaurant"}};
var projection = {$project:{name:1,restaurant_id:1, "grades.score":1, "restaurant.address":1}}; 
db.q2.aggregate([jointure, projection,{$out:"new_q2"}]);
db.q2.drop();
db.new_q2.renameCollection("q2");

// or with cursors and the forEach function
db.restaurants.find().forEach(doc =>{
   db.q2.update({_id:doc._id}, {$set:{"address":doc.address}});
});

db.restaurants.aggregate([
  { $project: { address: 1 } }, // Step 1: keep only _id and address
  {
    $merge: {
      into: "q2",               // Target collection (may be in another database)
      on: "_id",                // Matching field(s) (must have a unique index)
      whenMatched: "merge",     // Action if the document already exists in q2
      whenNotMatched: "discard" // Action if the document does not exist in q2
    }
  }
]);
```

> **Transcriber's note:** The `$lookup` in the first approach contains the field name `resaurant_id` (sic) exactly as in the source file.

## B.2 Lab Exercise 2: Tunisia Weather Collection Queries (Correction TP)

### B.2.1 Lab Exercise 2, Query 1: Places Whose Name Contains "bir" or "Bir"

```javascript
//Exercice 2
// 1/
db.tunisie.find({name:/[bB]ir/},{name:1, _id:0})
```

### B.2.2 Lab Exercise 2, Query 2: Add a zone Field Based on Latitude

```javascript
// 2/
db.tunisie.updateMany({},{$set:{zone:"centre"}})
db.tunisie.updateMany({lat:{$lt:34}},{$set:{zone:"sud"}})
db.tunisie.updateMany({lat:{$gte:36}},{$set:{zone:"nord"}})

//or
db.tunisie.find().forEach(doc=>{
	z = 'centre';
	if (doc.lat>36) z='nord';
	else if (doc.lat<34) z='sud';
	db.tunisie.update({_id:doc._id},{$set:{zone1:z}});
})
```

### B.2.3 Lab Exercise 2, Query 3: Names Containing the Letters t, r and b in Any Order (Three Variants)

```javascript
// 3/
db.tunisie.find({$and:[{name:/t/i},{name:/r/i},{name:/b/i}]},{name:1,_id:0})
// or
db.tunisie.find({$or:[
    {name:/t.*b.*r/i},
    {name:/t.*r.*b/i},
    {name:/b.*r.*t/i},
    {name:/b.*t.*r/i},
    {name:/r.*b.*t/i},
    {name:/r.*t.*b/i}]},
    {name:1,_id:0})
//or
db.tunisie.find({name:/(t.*b.*r)|(t.*r.*b)|(b.*r.*t)|(b.*t.*r)|(r.*b.*t)|(r.*t.*b)/i},{name:1,_id:0})
```

### B.2.4 Lab Exercise 2, Query 4: Daily Wind Speed Above 15

```javascript
// 4/
db.tunisie.find({"daily.wind_speed":{$gt:15}},{"name":1,"daily.wind_speed":1,_id:0})
```

### B.2.5 Lab Exercise 2, Query 5: Places with No Daily Humidity of 47 or More

```javascript
// 5/
db.tunisie.find({"daily.humidity":{$not:{$gte:47}}},{"name":1,_id:0,"daily.humidity":1})
```

### B.2.6 Lab Exercise 2, Query 6: Average Temperature and Maximum Wind for Bizerte

```javascript
// 6/
db.tunisie.aggregate([
    {$match:{name:"Bizerte"}},
    {$unwind:"$daily"},
    {$group:{_id:"$name",temp_moy:{$avg:"$daily.temp.day"}, vent_moy:{$max:"$daily.wind_speed"}}}])
```

### B.2.7 Lab Exercise 2, Query 7: Hottest Daily Temperature

```javascript
// 7/
db.tunisie.aggregate([
    {$unwind:"$daily"},
    {$sort:{"daily.temp.day":-1}},
    {$limit:1},
    {$project:{"name":1,"daily.temp.day":1,"daily.dt":1,_id:0}}])
```

### B.2.8 Lab Exercise 2, Query 8: Bizerte Weather on a Given Day (Three Variants)

```javascript
// 8/
db.tunisie.aggregate([
    {$unwind:"$daily"},
    {$match:{name:"Bizerte","daily.dt":ISODate('2021-12-14T12:00:00.000+00:00')}},
    {$project:{"daily.temp.min":1,"daily.temp.max":1,"daily.wind_speed":1, "daily.weather.description":1, _id:0}}
])
//or
db.tunisie.aggregate([
    {$unwind:"$daily"},
    {$match:{name:"Bizerte","daily.dt":new Date('2021-12-14T12:00:00.000+00:00')}},
    {$project:{"daily.temp.min":1,"daily.temp.max":1,"daily.wind_speed":1, "daily.weather.description":1, _id:0}}
])
//or
db.tunisie.aggregate([
	{$unwind:"$daily"},
	{$match:
{name:"Bizerte"},
		{$and:[
			
			{"daily.dt":{$gte:new Date("2021-12-15")}},
			{"daily.dt":{$lt:new Date("2021-12-16")}}
			]
		}
	},
	{$project:{"daily.temp.min":1, "daily.temp.max":1, "daily.weather.description":1, "daily.dt":1}}
	]);
```

> **Transcriber's note:** The third variant is reproduced verbatim from the source; as written, its `$match` stage has two separate objects (`{name:"Bizerte"}` and `{$and:[...]}`), which is not a valid single-stage document.

---

## Table of Contents

*Exercise sheet TD3 (NOSQL theory questions, MongoDB modeling, CRUD and aggregation queries, and JSON modeling for a sales application) paired with its full correction, followed by the MongoDB lab correction script on restaurants and Tunisian weather data.*

- [NOSQL and MongoDB: Tutorial 3 (TD3) Exercises, Corrections, and MongoDB Lab (TP) Correction](#nosql-and-mongodb-tutorial-3-td3-exercises-corrections-and-mongodb-lab-tp-correction)
  - [Part A. TD3: NOSQL and MongoDB (Exercise Sheet Paired with Correction)](#part-a-td3-nosql-and-mongodb-exercise-sheet-paired-with-correction)
  - [A.1 Course Questions (TD3 p. 1; Correction TD3 pp. 1-2)](#a1-course-questions-td3-p-1-correction-td3-pp-1-2)
    - [A.1.1 Question 1: Objective and Characteristics of NoSQL Databases (TD3 p. 1; Correction TD3 p. 1)](#a11-question-1-objective-and-characteristics-of-nosql-databases-td3-p-1-correction-td3-p-1)
    - [A.1.2 Question 2: Families of NoSQL Databases (TD3 p. 1; Correction TD3 pp. 1)](#a12-question-2-families-of-nosql-databases-td3-p-1-correction-td3-pp-1)
    - [A.1.3 Question 3: Principle of the CAP Theorem (TD3 p. 1; Correction TD3 p. 2)](#a13-question-3-principle-of-the-cap-theorem-td3-p-1-correction-td3-p-2)
    - [A.1.4 Question 4: Comparison Table of NoSQL vs. Relational Databases (TD3 p. 1; Correction TD3 p. 2)](#a14-question-4-comparison-table-of-nosql-vs-relational-databases-td3-p-1-correction-td3-p-2)
  - [A.2 Exercise 1: Level/Subject Model, Normalized MongoDB Modeling and Queries (TD3 p. 1; Correction TD3 pp. 2-3)](#a2-exercise-1-levelsubject-model-normalized-mongodb-modeling-and-queries-td3-p-1-correction-td3-pp-2-3)
    - [A.2.1 Exercise 1 Statement and Entity/Association Model (TD3 p. 1)](#a21-exercise-1-statement-and-entityassociation-model-td3-p-1)
    - [A.2.2 Exercise 1, Question 1: Normalized MongoDB Modeling (TD3 p. 1; Correction TD3 p. 2)](#a22-exercise-1-question-1-normalized-mongodb-modeling-td3-p-1-correction-td3-p-2)
    - [A.2.3 Exercise 1, Question 2: MongoDB Queries (TD3 p. 1; Correction TD3 p. 3)](#a23-exercise-1-question-2-mongodb-queries-td3-p-1-correction-td3-p-3)
  - [A.3 Exercise 2: Student Document, Relational Schema, CRUD and Aggregation Queries (TD3 p. 2; Correction TD3 pp. 3-5)](#a3-exercise-2-student-document-relational-schema-crud-and-aggregation-queries-td3-p-2-correction-td3-pp-3-5)
    - [A.3.1 Exercise 2 Statement and Sample Student Document (TD3 p. 2)](#a31-exercise-2-statement-and-sample-student-document-td3-p-2)
    - [A.3.2 Exercise 2, Question 1: Equivalent Relational Schema (TD3 p. 2; Correction TD3 p. 3)](#a32-exercise-2-question-1-equivalent-relational-schema-td3-p-2-correction-td3-p-3)
    - [A.3.3 Exercise 2, Question 2: MongoDB Queries (TD3 p. 2; Correction TD3 pp. 4-5)](#a33-exercise-2-question-2-mongodb-queries-td3-p-2-correction-td3-pp-4-5)
  - [A.4 Exercise 3: Sales Application, NoSQL Modeling with JSON Documents (TD3 p. 3; Correction TD3 p. 6)](#a4-exercise-3-sales-application-nosql-modeling-with-json-documents-td3-p-3-correction-td3-p-6)
    - [A.4.1 Exercise 3 Statement and Relational Schema of the Sales Application (TD3 p. 3)](#a41-exercise-3-statement-and-relational-schema-of-the-sales-application-td3-p-3)
    - [A.4.2 Exercise 3, Need 1: Collection comportement_clients (Customer Behavior) (Correction TD3 p. 6)](#a42-exercise-3-need-1-collection-comportement_clients-customer-behavior-correction-td3-p-6)
    - [A.4.3 Exercise 3, Need 2: Collection comportement_representants (Representative Behavior) (Correction TD3 p. 6)](#a43-exercise-3-need-2-collection-comportement_representants-representative-behavior-correction-td3-p-6)
  - [Part B. MongoDB Lab (TP) Correction Script (Correction TP)](#part-b-mongodb-lab-tp-correction-script-correction-tp)
  - [B.1 Lab Exercise 1: Restaurants Collection Queries (Correction TP)](#b1-lab-exercise-1-restaurants-collection-queries-correction-tp)
    - [B.1.1 Lab Exercise 1, Query 1: Restaurants Whose Name Contains a Digit](#b11-lab-exercise-1-query-1-restaurants-whose-name-contains-a-digit)
    - [B.1.2 Lab Exercise 1, Query 2: Restaurants with No Score Above 6](#b12-lab-exercise-1-query-2-restaurants-with-no-score-above-6)
    - [B.1.3 Lab Exercise 1, Query 3: Minimum and Maximum Score per Restaurant](#b13-lab-exercise-1-query-3-minimum-and-maximum-score-per-restaurant)
    - [B.1.4 Lab Exercise 1, Query 4: Save Filtered Results to Collection q2 with $out](#b14-lab-exercise-1-query-4-save-filtered-results-to-collection-q2-with-out)
    - [B.1.5 Lab Exercise 1, Query 5: Add the Address to q2 (Three Approaches)](#b15-lab-exercise-1-query-5-add-the-address-to-q2-three-approaches)
  - [B.2 Lab Exercise 2: Tunisia Weather Collection Queries (Correction TP)](#b2-lab-exercise-2-tunisia-weather-collection-queries-correction-tp)
    - [B.2.1 Lab Exercise 2, Query 1: Places Whose Name Contains "bir" or "Bir"](#b21-lab-exercise-2-query-1-places-whose-name-contains-bir-or-bir)
    - [B.2.2 Lab Exercise 2, Query 2: Add a zone Field Based on Latitude](#b22-lab-exercise-2-query-2-add-a-zone-field-based-on-latitude)
    - [B.2.3 Lab Exercise 2, Query 3: Names Containing the Letters t, r and b in Any Order (Three Variants)](#b23-lab-exercise-2-query-3-names-containing-the-letters-t-r-and-b-in-any-order-three-variants)
    - [B.2.4 Lab Exercise 2, Query 4: Daily Wind Speed Above 15](#b24-lab-exercise-2-query-4-daily-wind-speed-above-15)
    - [B.2.5 Lab Exercise 2, Query 5: Places with No Daily Humidity of 47 or More](#b25-lab-exercise-2-query-5-places-with-no-daily-humidity-of-47-or-more)
    - [B.2.6 Lab Exercise 2, Query 6: Average Temperature and Maximum Wind for Bizerte](#b26-lab-exercise-2-query-6-average-temperature-and-maximum-wind-for-bizerte)
    - [B.2.7 Lab Exercise 2, Query 7: Hottest Daily Temperature](#b27-lab-exercise-2-query-7-hottest-daily-temperature)
    - [B.2.8 Lab Exercise 2, Query 8: Bizerte Weather on a Given Day (Three Variants)](#b28-lab-exercise-2-query-8-bizerte-weather-on-a-given-day-three-variants)
