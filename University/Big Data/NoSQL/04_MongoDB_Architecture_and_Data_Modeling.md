---
title: "04 - MongoDB Architecture and Data Modeling"
type: exam-note
course: NoSQL
module: "Module 2 - MongoDB Architecture & Modeling"
status: to-study
confidence: low
source: "course: NoSQL mongodb.md"
source_section: "Section 4.1-4.9 (Slides 37-46) & TD NoSQL mongo.md (Part A.2.1-2, A.3.1-2, A.4)"
tags:
  - exam-prep
  - nosql
  - mongodb
  - data-modeling
  - bson
---

# 04 - MongoDB Architecture and Data Modeling

This chapter covers MongoDB's core architecture, **SQL-to-MongoDB terminology**, **BSON** and `_id` rules, document size limits (**16 MB** and **GridFS**), and the critical modeling trade-off between **References (Normalized)** and **Embedded Data (Denormalized)**—illustrated with all three TD3 modeling exercises.

- [[#1. MongoDB Introduction & Data Structure]]
- [[#2. SQL vs. MongoDB Terminology]]
- [[#3. BSON, _id Rules, Naming Constraints & Limits]]
- [[#4. Data Modeling: References vs. Embedded Data]]
- [[#5. Worked Modeling Examples from TD3]]
- [[#6. Active Recall Self-Quiz]]

---

## 1. MongoDB Introduction & Data Structure

- **Name origin:** From *Humongous* (enormous).
- **Type:** Document-oriented NOSQL DBMS with a flexible and distributable schema.
- **Implementation:** Written in **C++**, distributed under the **AGPL** license, developed in **2007** by MongoDB.
- **Data Structure:**
  - **Flexible schema:** Document structure is not fixed at creation (though documents in the same collection generally share a similar structure / homogeneity).
  - **JSON-like documents** (key/value pairs) organized into **collections** (groups of documents related by common indexes).

---

## 2. SQL vs. MongoDB Terminology

| SQL Terminology | MongoDB Terminology |
| :--- | :--- |
| Database | Database |
| Table | **Collection** |
| Row | **Document** |
| Column | **Field** |
| Index | Index |
| Join | **Embedding** or **Reference** |
| Primary Key (can be composite) | Primary Key (only one, represented by the field **`_id`**) |
^def-sql-mongo-terms

---

## 3. BSON, `_id` Rules, Naming Constraints & Limits

### 3.1 BSON (Binary JSON)

> [!info] Definition: BSON
> **BSON (Binary JSON)** is the serialized binary representation of a JSON document stored on disk.
> - Supports **more data types** than standard JSON (e.g., `ObjectId`, `Date`, `NumberLong`, binary).
> - Values can be any BSON type, including **nested documents**, **arrays**, and **arrays of documents**.
^def-bson

```javascript
var mydoc = {
    _id: ObjectId("5099803df3f4948bd2f98391"),
    name: { first: "Alan", last: "Turing" },
    birth: new Date('Jun 23, 1912'),
    death: new Date('Jun 07, 1954'),
    contribs: [ "Turing machine", "Turing test", "Turingery" ],
    views: NumberLong(1250000)
}
```

### 3.2 The `_id` Field & Naming Rules

- **`_id` field:**
  - The **only mandatory field**, acting as the primary key in a collection.
  - Can be of **any type other than `Array`**.
  - Automatically gets a **unique index** when a collection is created.
  - If omitted on insert, MongoDB generates an **`ObjectId`** (12 bytes, unique, fast to generate).
- **Size & Naming Limits:**
  - **Indexed fields:** Maximum size limit of **1 MB**.
  - **Field names:** Cannot start with `$`, contain `.` (dot), or contain the `null` character.

### 3.3 Document Size Limit, GridFS & Field Order

- **Maximum document size:** **16 MB**.
- **GridFS API:** Used to store files/documents larger than 16 MB by splitting them into **equal-size chunks** stored as separate documents.
- **Field Order:** MongoDB preserves field order as defined at creation, **except**:
  1. `_id` always appears **first**.
  2. Update operations that **rename** a field may change field order.

> [!warning] Exam Trap / Edge Case
> **Wrong intuition:** "Any BSON type can be used for `_id`, including an array of keys for a composite primary key."
> **Correct fact:** `_id` can be any BSON type **except `Array`**. Also, remember the **16 MB** document limit (use GridFS beyond 16 MB) and **1 MB** indexed field limit.

---

## 4. Data Modeling: References vs. Embedded Data

| Approach | Also Called | How It Works | When to Choose |
| :--- | :--- | :--- | :--- |
| **References** | **Normalized Data Model** | Store links (`_id` references) from one document to another; the **application** (or `$lookup`) resolves them. | 1. Embedding would cause **data duplication** without major read-performance gains.<br>2. Complex **many-to-many** relationships.<br>3. **Large hierarchical** datasets.<br>4. Frequent modifications that **grow documents** (avoids disk reallocation in MMAPv1). |
| **Embedded Data** | **Denormalized Data Model** | Nest related sub-documents inside a field or array of the parent document; retrieved/modified in a **single statement**. | 1. **"Contains" / One-to-one** relationships (e.g., person and address).<br>2. **One-to-many** where child documents always appear in the context of the parent (e.g., person and emails).<br>3. When **single-document write atomicity** is needed. |
^def-modeling-choice

```javascript
// Embedded Data Example (Slide 45)
{
  _id: ObjectId("..."),
  username: "123xyz",
  contact: {
    phone: "123-456-7890",
    email: "xyz@example.com"
  },
  access: {
    level: 5,
    group: "dev"
  }
}
```

---

## 5. Worked Modeling Examples from TD3

> [!example]- Worked Example 1: Normalized Modeling of Niveau / Matière (TD3 Ex 1, Q1)
> **Problem:** Given a Merise E/A model with `Niveau(id_niveau, année, spécialité)` — `(1,n)` — `avoir(coefficient, volume_semaine)` — `(1,n)` — `Matière(code_matière, nom_matière, type)`, propose a **normalized** MongoDB model with its advantages and limits.
>
> **Solution:** Create three collections corresponding to the two entities and the associative relationship carrying properties:
> ```javascript
> // Collection: niveaux
> { "_id": "N1", "année": 3, "spécialité": "DSI" }
>
> // Collection: matières
> { "_id": "DSI31", "nom_matière": "Gestion des données massives", "type": "Cours intégré" }
>
> // Collection: enseignements (association avoir)
> { "_id": ObjectId("..."), "id_niveau": "N1", "code_matière": "DSI31", "coefficient": 2, "volume_semaine": 1.5 }
> ```
> - **Advantages:** No data duplication; simple, consistent updates (changing a subject name happens in one place).
> - **Limits:** Requires multiple queries or costly `$lookup` joins to reconstruct complete information.

> [!example]- Worked Example 2: Embedded Student Document -> Relational Schema (TD3 Ex 2, Q1)
> **Problem:** Derive an equivalent relational schema from this MongoDB document:
> ```json
> {
>   "_id": ObjectId("52ed478d266ef548d"),
>   "nom": "Ben Mahmoud",
>   "prénom": "Anis",
>   "niveau": { "année": 1, "spécialité": "TI" },
>   "matières": [
>     { "libellé": "Programmation Structurée", "ds": 12.5, "examen": 11.75 },
>     { "libellé": "Algorithmique I", "ds": 10, "examen": 8 }
>   ],
>   "groupe": 5
> }
> ```
>
> **Solution:**
> ```text
> Etudiant (#id_etudiant, nom, prénom, groupe, #id_niveau)
> Niveau (#id_niveau, année, spécialité)
> Matière (#id_matiere, libellé)
> Note (#id_etudiant, #id_matiere, ds, examen)
> ```

> [!example]- Worked Example 3: Sales Application Query-Driven JSON Modeling (TD3 Ex 3)
> **Problem:** Given 5 relational tables (`REPRESENTANTS`, `CLIENTS`, `COMMANDES`, `LIGNES_COMMANDES`, `ARTICLES`), design two NoSQL JSON collections for:
> 1. **Customer behavior** (`comportement_clients`): customer info + purchased products (description, unit price, invoiced price).
> 2. **Representative behavior** (`comportement_representants`): representative info + handled customers + order dates placed by those customers.
>
> **Solution:**
> ```json
> // Collection: comportement_clients
> {
>   "_id": 1001,
>   "nom": "Dupont",
>   "prenom": "Jean",
>   "adresse": "12 Rue de la République",
>   "ville": "Bizerte",
>   "etat": "TN",
>   "code_postal": "7000",
>   "solde": 450.5,
>   "limite_credit": 2000.0,
>   "produits_achetes": [
>     { "numero_article": "ART00123", "description": "Clavier mécanique sans fil", "prix_unitaire": 120.0, "prix_facture": 115.0 },
>     { "numero_article": "ART00456", "description": "Écran 24 pouces Full HD", "prix_unitaire": 450.0, "prix_facture": 450.0 }
>   ]
> }
> ```
> ```json
> // Collection: comportement_representants
> {
>   "_id": 105,
>   "nom": "Trabelsi",
>   "prenom": "Sami",
>   "adresse": "Avenue Habib Bourguiba",
>   "ville": "Tunis",
>   "etat": "TN",
>   "code_postal": "1000",
>   "total_commission": 3250.75,
>   "taux_commission": 0.05,
>   "clients_traites": [
>     { "numero_client": 1001, "nom": "Dupont", "prenom": "Jean", "ville": "Bizerte", "dates_commandes": [ "2023-02-14", "2023-04-03", "2023-05-19" ] },
>     { "numero_client": 1008, "nom": "Mansour", "prenom": "Leila", "ville": "Sousse", "dates_commandes": [ "2023-03-10" ] }
>   ]
> }
> ```

---

## 6. Active Recall Self-Quiz

> [!question]- Q1: When designing a MongoDB schema for a many-to-many relationship with attributes (like `Niveau` and `Matière` having `coefficient` and `volume_semaine`), how do you model it in a normalized way?
> **Answer:** Create two entity collections (`niveaux`, `matières`) and a third junction collection (`enseignements`) storing references (`id_niveau`, `code_matière`) along with the relationship attributes (`coefficient`, `volume_semaine`).

> [!question]- Q2: What are the three rules about field names and `_id` in MongoDB?
> **Answer:** (1) `_id` is mandatory, uniquely indexed, and cannot be an `Array`; (2) indexed fields are limited to 1 MB; (3) field names cannot start with `$`, contain `.`, or contain `null`.

> [!question]- Q3: How does MongoDB store files larger than 16 MB?
> **Answer:** Via the **GridFS** API, which splits large files into equal-sized chunks and stores each chunk as a separate document.

> [!question]- Q4: Why did TD3 Exercise 3 create two separate denormalized collections (`comportement_clients` and `comportement_representants`) instead of one normalized schema?
> **Answer:** In MongoDB, schema design is **query-driven**: embedding the exact fields needed for each analytical/access pattern lets the application read everything in a single document lookup without multi-table joins.
