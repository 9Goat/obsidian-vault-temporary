---
title: Pig and Hive TD2 and TP Exercises
type: exam-note
course: Pig and Hive
module: 3 - Exam Practice
status: to-study
confidence: low
source: TD2_Pig_Hive_raw.md
source_section: "TD2 Exercises 1-4 and corrections; TP Pig section 6; TP Hive section 7"
aliases:
  - TD2 Pig Hive
  - Pig Hive Exercises
tags:
  - exam-prep
  - pig-and-hive
  - exercises
  - lab
---

# Pig and Hive TD2 and TP Exercises

The exam-practice workbook. Every TD2 exercise is preserved with its **full corrected solution hidden in a collapsible callout** — attempt it first, then expand to check. Covers Twitter follower analysis (Pig), US air traffic (Pig **and** Hive, same 7 questions), Outbrain weblogs (HiveQL), plus the TP homework datasets (credit loans in Pig, crime data in Hive).

**Source header (TD2 p.1):** ISET-Bizerte • Department of Information Technology • Subject: Big Data Management (*Gestion des données massives*) • Academic year 2022–2023 • Level DSI3 • Instructor H. HMIDA • Title: *Querying Hadoop with Pig and Hive*.

## Contents

- [[#1. Exercise 1 - Twitter Followers (Pig)]]
- [[#2. Exercises 2 and 3 - US Air Traffic (Pig and Hive)]]
- [[#3. Exercise 4 - Outbrain Weblogs (HiveQL)]]
- [[#4. TP Homework - Credit Loans (Pig)]]
- [[#5. TP Homework - Crime Data (Hive)]]
- [[#6. Cross-Cutting Patterns to Memorize]]
- [[#7. Active Recall Self-Quiz]]

> [!tip] How to use this note
> Read the **problem**, write your answer in the editor, then open the `[!success]-` callout to compare. The "Cross-Cutting Patterns" section at the end distills the recurring idioms (group-count-order-limit, self-join, union-all counting, `NOT EXISTS` sessionization) so you can recognize them in a new exam.

---

## 1. Exercise 1 - Twitter Followers (Pig)

### 1.1 Context and file format

*(TD2 p.1)*

A text file `tw.txt` taken from Twitter databases, whose format is:

```
USER_ID \t FOLLOWER_ID \n
```

where `USER_ID` and `FOLLOWER_ID` are Twitter user identifiers.

Example extract:

```
12 13
12 14
12 15
16 17
```

Users 13, 14 and 15 are followers of user 12. User 17 is a follower of 16.

### 1.2 Question 1 - Followers analysis

*(Question: TD2 p.1. Solution: Correction p.1)*

> [!question] Question 1
> Write a Pig script that:
> - **a.** Loads the content of the file.
> - **b.** Selects the rows without missing values.
> - **c.** Counts the number of followers per user, sorted in descending order.
> - **d.** Cleans the result by eliminating outliers, with a minimum threshold of **3 followers**.
> - **e.** Counts the number of users that a user follows.
> - **f.** Displays the two results.

> [!success]- Solution — Q1 (Pig)
> ```pig
> -- a. Load the content of the file
> A = LOAD 'tw.txt' USING PigStorage('\t') AS (user_id:chararray, follower_id:chararray);
>
> -- b. Select the rows without missing values
> B = FILTER A BY user_id IS NOT NULL AND follower_id IS NOT NULL;
>
> -- c. Count the number of followers per user, sorted in descending order
> C1 = GROUP B BY user_id;
> C2 = FOREACH C1 GENERATE group AS user_id, COUNT(B) AS nb_followers;
> C3 = ORDER C2 BY nb_followers DESC;
>
> -- d. Eliminate outliers (minimum threshold of 3 followers)
> D = FILTER C3 BY nb_followers >= 3;
>
> -- e. Count the number of users that a user follows
> E1 = GROUP B BY follower_id;
> E2 = FOREACH E1 GENERATE group AS user_id, COUNT(B) AS nb_following;
>
> -- f. Display the two results
> DUMP D;
> DUMP E2;
> ```

> [!warning] Exam Trap: two different group keys
> Part **c** groups by **`user_id`** (who is followed) and part **e** groups by **`follower_id`** (who follows). Same relation `B`, **different key**, so two separate `GROUP` statements. Swapping them gives you "number of people I follow" when the question asked "number of followers".

> [!tip] Why `COUNT(B)` and not `COUNT(*)`
> After `GROUP B BY user_id`, the bag field is named **`B`** (the input relation). `COUNT(B)` counts tuples in the bag. `COUNT(*)` is not Pig Latin syntax.

### 1.3 Question 2 - Two-level relations, no duplicates, no loops

*(Question: TD2 p.1. Solution: Correction pp.1-2)*

> [!question] Question 2
> Determine the **2-level relations** between users. For example, if 14 is a follower of 12 and 18 is a follower of 14, then there is a 2-level relation between 12 and 14. *(sic: as written in the source; the relation described is actually between **12 and 18**.)* Write the Pig code, giving a result **without duplicates and without loops** (b follows a **and** a follows b).

> [!success]- Solution — Q2 (Pig, self-join)
> ```pig
> -- Rename fields to perform a clean self-join
> B1 = FOREACH B GENERATE user_id AS u1, follower_id AS u2;
> B2 = FOREACH B GENERATE user_id AS u2_bis, follower_id AS u3;
>
> -- Join: the follower from level 1 becomes the followed user at level 2
> J = JOIN B1 BY u2, B2 BY u2_bis;
>
> -- Extract the direct relation level 1 -> level 3
> R2_raw = FOREACH J GENERATE u1, u3;
>
> -- Filter out loops (Example: a follows b, and b follows a -> u1 == u3)
> R2_no_loop = FILTER R2_raw BY u1 != u3;
>
> -- Remove duplicates
> R2_final = DISTINCT R2_no_loop;
> ```

> [!warning] Source error to flag
> The question text says "there is a 2-level relation between **12 and 14**" — but 14 follows 12 and 18 follows 14, so the 2-level pair is **(12, 18)**. The solution code is consistent with (12, 18). Note this in an exam if you reproduce the statement.

> [!tip] The self-join pattern
> **Rename both copies** of the relation with distinct field names → `JOIN` on the middle node → project the two ends → `FILTER` out self-loops (`u1 != u3`) → `DISTINCT`. This "rename-join-project-filter-distinct" chain is the generic graph-traversal recipe in Pig.

---

## 2. Exercises 2 and 3 - US Air Traffic (Pig and Hive)

**Exercise 2** = solve in **Pig**. **Exercise 3** = "solve the previous exercise with **Hive**". Same 7 questions, two languages.

### 2.1 The data files

*(TD2 pp.1-2)*

US domestic air traffic data (https://community.amstat.org/jointscsg-section/dataexpo/dataexpo2009), provided as 2 CSV files.

**`airports.csv`** — list of airports:

| Field | Description |
|---|---|
| `iata` | IATA airport code |
| `airport` | Airport name |
| `city` | Airport city |
| `state` | USA state |
| `country` | Airport country |
| `lat` | Latitude |
| `long` | Longitude |

**`2008.csv`** — details of the 2008 flights (the source shows two side-by-side column pairs; listed here in reading order, left pair first, then right pair):

| Field | Description |
|---|---|
| `Year` | 1987-2008 |
| `Month` | 1-12 |
| `DayofMonth` | 1-31 |
| `DayOfWeek` | 1 (Monday) - 7 (Sunday) |
| `DepTime` | actual departure time (local, hhmm) |
| `CRSDepTime` | scheduled departure time (local, hhmm) |
| `ArrTime` | actual arrival time (local, hhmm) |
| `CRSArrTime` | scheduled arrival time (local, hhmm) |
| `UniqueCarrier` | unique carrier code |
| `FlightNum` | flight number |
| `TailNum` | plane tail number |
| `ActualElapsedTime` | in minutes |
| `CRSElapsedTime` | in minutes |
| `AirTime` | in minutes |
| `ArrDelay` | arrival delay, in minutes |
| `DepDelay` | departure delay, in minutes |
| `Origin` | origin IATA airport code |
| `Dest` | destination IATA airport code |
| `Distance` | in miles |
| `TaxiIn` | taxi in time, in minutes |
| `TaxiOut` | taxi out time in minutes |
| `Cancelled` | was the flight cancelled? |
| `CancellationCode` | reason for cancellation (A = carrier, B = weather, C = NAS, D = security) |
| `Diverted` | 1 = yes, 0 = no |
| `CarrierDelay` | in minutes |
| `WeatherDelay` | in minutes |
| `NASDelay` | in minutes |
| `SecurityDelay` | in minutes |
| `LateAircraftDelay` | in minutes |

After loading the files into HDFS, answer the following questions with **a Pig Latin script for each question**.

### 2.2 Table creation and loading (Hive version)

*(Correction p.2)*

> [!note] About the setup
> The correction file gives these table definitions (Hive version) as the setup for the Hive solutions. For the **Pig** solutions, the relations `vols` and `airports` are used directly — **no separate Pig `LOAD` statements are given** in the correction. Note `vols` = flights, and the `airports` field `lon` here corresponds to `long` in the exercise sheet.

> [!success]- Solution — Hive table setup
> ```sql
> CREATE TABLE airports (
>   iata STRING, airport STRING, city STRING, state STRING, country STRING, lat DOUBLE, lon DOUBLE
> ) ROW FORMAT DELIMITED FIELDS TERMINATED BY ',';
>
> CREATE TABLE vols (
>   Year INT, Month INT, DayofMonth INT, DayOfWeek INT, DepTime INT, CRSDepTime INT,
>   ArrTime INT, CRSArrTime INT, UniqueCarrier STRING, FlightNum INT, TailNum STRING,
>   ActualElapsedTime INT, CRSElapsedTime INT, AirTime INT, ArrDelay INT, DepDelay INT,
>   Origin STRING, Dest STRING, Distance INT, TaxiIn INT, TaxiOut INT, Cancelled INT,
>   CancellationCode STRING, Diverted INT, CarrierDelay INT, WeatherDelay INT,
>   NASDelay INT, SecurityDelay INT, LateAircraftDelay INT
> ) ROW FORMAT DELIMITED FIELDS TERMINATED BY ',';
> ```

> [!warning] Exam Trap: `CancellationCode` must be STRING
> A = carrier, B = weather, C = NAS, D = security. Declaring it `INT` silently turns every code into NULL. Same for `TailNum` (alphanumeric) and `UniqueCarrier` (e.g. `UA`).

### 2.3 Question 1 - Routes with flight time over 7 hours

*(Question: TD2 p.2. Solutions: Correction pp.2-3)*

> [!question] Question 1
> Which routes (source-destination) have flight times of more than **7 hours (420 minutes)**?

> [!success]- Solution — Q1
> **Pig:**
> ```pig
> vols_7h = FILTER vols BY AirTime > 420;
> lignes_7h = FOREACH vols_7h GENERATE Origin, Dest;
> DUMP (DISTINCT lignes_7h);
> ```
> **Hive:**
> ```sql
> SELECT DISTINCT Origin, Dest FROM vols WHERE AirTime > 420;
> ```

### 2.4 Question 2 - Destination countries of weather-delayed flights

*(Question: TD2 p.2. Solutions: Correction p.3)*

> [!question] Question 2
> Which are the destination **countries** of flights delayed for **weather** reasons?

> [!success]- Solution — Q2
> **Pig:**
> ```pig
> vols_meteo = FILTER vols BY WeatherDelay > 0;
> vols_dest = JOIN vols_meteo BY Dest, airports BY iata;
> pays_dest = FOREACH vols_dest GENERATE airports::country;
> DUMP (DISTINCT pays_dest);
> ```
> **Hive:**
> ```sql
> SELECT DISTINCT a.country FROM vols v JOIN airports a ON v.Dest = a.iata WHERE v.WeatherDelay > 0;
> ```

> [!warning] Exam Trap: `airports::country`, not `country`
> After a join, both relations are in scope and fields can collide. Pig's disambiguation operator is **`::`** (`airports::country`). In Hive you use a **table alias** (`a.country`). Using `.` in Pig here resolves against the wrong relation or fails.

### 2.5 Question 3 - Most frequent cancellation cause

*(Question: TD2 p.2. Solutions: Correction p.3)*

> [!question] Question 3
> What is the **cause of cancellation** of the **largest number** of flights?

> [!success]- Solution — Q3
> **Pig:**
> ```pig
> vols_annules = FILTER vols BY Cancelled == 1;
> grp_cause = GROUP vols_annules BY CancellationCode;
> cnt_cause = FOREACH grp_cause GENERATE group AS cause, COUNT(vols_annules) AS nb;
> top_cause = LIMIT (ORDER cnt_cause BY nb DESC) 1;
> DUMP top_cause;
> ```
> **Hive:**
> ```sql
> SELECT CancellationCode, COUNT(*) as nb FROM vols WHERE Cancelled = 1 GROUP BY CancellationCode ORDER BY nb DESC LIMIT 1;
> ```

### 2.6 Question 4 - Top 20 airports + daily/monthly in/out counts

*(Question: TD2 p.2. Solutions: Correction pp.3-4)*

> [!question] Question 4
> The **Top 20 airports** by total number of flights. For each airport code, compute the **incoming and outgoing flights per day and per month**.

> [!success]- Solution — Q4
> **Pig:** *No Pig solution for this question is provided in the correction file.*
>
> **Hive — global Top 20:**
> ```sql
> SELECT airport, COUNT(*) as total FROM (
>   SELECT Origin AS airport FROM vols
>   UNION ALL
>   SELECT Dest AS airport FROM vols
> ) t GROUP BY airport ORDER BY total DESC LIMIT 20;
> ```
> **Hive — daily and monthly statistics:**
> ```sql
> SELECT airport, Year, Month, DayofMonth, SUM(entrant) as nb_entrant, SUM(sortant) as nb_sortant
> FROM (
>   SELECT Dest as airport, Year, Month, DayofMonth, 1 as entrant, 0 as sortant FROM vols
>   UNION ALL
>   SELECT Origin as airport, Year, Month, DayofMonth, 0 as entrant, 1 as sortant FROM vols
> ) t GROUP BY airport, Year, Month, DayofMonth;
> ```
> In the code, `entrant` = incoming and `sortant` = outgoing.

> [!tip] The "double the rows" idiom
> A flight is **one row** but contributes to **two airports** (origin and destination). The trick: `UNION ALL` two projected copies with **flag columns** (`entrant`/`sortant` as 1/0), then `SUM` the flags. This is the standard SQL way to count in-degree and out-degree from an edge list.

### 2.7 Question 5 - Proportion of delayed flights

*(Question: TD2 p.2. Solutions: Correction p.4)*

> [!question] Question 5
> Compute the **proportion** of delayed flights (a flight is delayed if the delay is **> 15 min**).

> [!success]- Solution — Q5
> **Pig:** *No Pig solution for this question is provided in the correction file.*
>
> **Hive:**
> ```sql
> SELECT SUM(IF(ArrDelay > 15 OR DepDelay > 15, 1, 0)) / COUNT(*) as proportion_retard FROM vols;
> ```

> [!warning] Exam Trap: integer division
> `SUM(IF(...)) / COUNT(*)` divides two integers in many SQL engines and can truncate to 0. The correction writes it as-is; to be safe, cast (`CAST(... AS DOUBLE)`) or multiply by `1.0`. Flag this if asked to "improve" the query.

### 2.8 Question 6 - Percentage of delayed flights per carrier

*(Question: TD2 p.2. Solutions: Correction p.4)*

> [!question] Question 6
> Compute the **percentage** of delayed flights **per carrier** (company).

> [!success]- Solution — Q6
> **Pig:** *No Pig solution for this question is provided in the correction file.*
>
> **Hive:**
> ```sql
> SELECT UniqueCarrier, (SUM(IF(ArrDelay > 15 OR DepDelay > 15, 1, 0)) / COUNT(*)) * 100 as pct_retard FROM vols GROUP BY UniqueCarrier;
> ```

> [!tip] Q5 vs. Q6
> Identical expression; Q6 simply **adds `GROUP BY UniqueCarrier`** and multiplies by 100. Recognize that "overall proportion" and "percentage per group" differ only by the grouping clause.

### 2.9 Question 7 - Most heavily used routes

*(Question: TD2 p.2. Solutions: Correction p.4)*

> [!question] Question 7
> Which are the **most heavily used routes**?

> [!success]- Solution — Q7
> **Pig:** *No Pig solution for this question is provided in the correction file.*
>
> **Hive:**
> ```sql
> SELECT Origin, Dest, COUNT(*) as nb_vols FROM vols GROUP BY Origin, Dest ORDER BY nb_vols DESC;
> ```

---

## 3. Exercise 4 - Outbrain Weblogs (HiveQL)

### 3.1 Context, file structure and sample data

*(TD2 p.3)*

Outbrain published on Kaggle (https://www.kaggle.com/c/outbrain-click-prediction/data) web logs with page views and clicks on recommendations.

`page_views.csv` structure:

| Field | Description |
|---|---|
| `uuid` | user identifier |
| `document_id` | document identifier (web page) |
| `timestamp` | (ms since 1970-01-01 - 1465876799998) |
| `platform` | (desktop = 1, mobile = 2, tablet = 3) |
| `geo_location` | (country>state>DMA) |
| `traffic_source` | (internal = 1, search = 2, social = 3) |

Preview of a few rows:

| uuid | document_id | timestamp | platform | geo_location | traffic_source |
|---|---|---|---|---|---|
| 1fd5f051fba643 | 120 | 31905835 | 1 | RS | 2 |
| 8557aa9004be3b | 120 | 32053104 | 1 | VN>44 | 2 |
| c351b277a358f0 | 120 | 54013023 | 1 | KR>12 | 1 |
| 9cb0ccd8458371 | 120 | 65817371 | 1 | US>CA>807 | 2 |
| 2aa611f32875c7 | 120 | 71495491 | 1 | CA>ON | 2 |
| f55a6eaf2b34ab | 120 | 73309199 | 1 | BR>27 | 2 |
| cc01b582c8cbff | 120 | 50033577 | 1 | CA>BC | 2 |
| 6c802978b8dd4d | 120 | 66590306 | 1 | CA>ON | 2 |
| f4e423314303ff | 120 | 48314254 | 1 | US>LA>622 | 1 |
| 3937372ca2709b | 120 | 24360074 | 1 | NO | 2 |
| 31f8d101c6a851 | 120 | 13847456 | 1 | PH>D9 | 2 |
| 67606983fe1acf | 984 | 82129416 | 2 | US>OK>671 | 2 |
| 3f9d5b09ac4a0a | 984 | 82583638 | 2 | US | 2 |
| 3dd8a359aa8699 | 984 | 59439284 | 2 | US>MD>511 | 2 |
| 483cf1feb3e47c | 984 | 17944009 | 2 | US>MI>505 | 1 |
| f7baf0caf201ca | 984 | 37096677 | 2 | CA>AB | 2 |
| 7a408fe90c02b3 | 984 | 30457643 | 1 | PH | 1 |
| 9ee2877617838a | 984 | 86093121 | 3 | US>MN>613 | 2 |

Give the HiveQL queries answering questions 1-7.

### 3.2 Question 1 - Create the `page_views` table

*(Question: TD2 p.3. Solution: Correction p.4)*

> [!question] Question 1
> Create a `page_views` table matching the CSV, knowing that `skip.header.line.count` must be **1** to ignore the header row.

> [!success]- Solution — Q1
> ```sql
> CREATE TABLE page_views (
>   uuid STRING, document_id INT, timestamp BIGINT, platform INT, geo_location STRING, traffic_source INT
> )
> ROW FORMAT DELIMITED FIELDS TERMINATED BY ','
> STORED AS TEXTFILE
> TBLPROPERTIES ("skip.header.line.count"="1");
> ```

> [!warning] Exam Trap: `timestamp` must be BIGINT
> The timestamps are ~10⁷–10⁸ ms — fine for `INT`, but conceptually they are **millisecond epochs** and the safe type is **`BIGINT`**. `uuid` is a **hex string** → `STRING`, never INT.

### 3.3 Question 2 - Load the data

*(Question: TD2 p.3. Solution: Correction p.5)*

> [!question] Question 2
> Load the data from the CSV file.

> [!success]- Solution — Q2
> ```sql
> LOAD DATA LOCAL INPATH 'page_views.csv' INTO TABLE page_views;
> ```
> `LOCAL` because the file is on the local disk; no `OVERWRITE`, so it **appends**.

### 3.4 Question 3 - Users connected at the same moment

*(Question: TD2 p.3. Solution: Correction p.5)*

> [!question] Question 3
> Are there users who connected at the **same moment**?

> [!success]- Solution — Q3
> ```sql
> SELECT timestamp, COUNT(DISTINCT uuid) as nb_users
> FROM page_views
> GROUP BY timestamp
> HAVING nb_users > 1;
> ```

> [!tip] `COUNT(DISTINCT ...)` is the whole trick
> The same user can appear twice at one timestamp (two page views); only **distinct** users prove a "simultaneous" connection. Without `DISTINCT`, a single user browsing twice would produce a false positive.

### 3.5 Question 4 - Timestamps with at least 3 distinct users

*(Question: TD2 p.3. Solution: Correction p.5)*

> [!question] Question 4
> Which timestamps have **at least 3** connections from **different** users?

> [!success]- Solution — Q4
> ```sql
> SELECT timestamp
> FROM page_views
> GROUP BY timestamp
> HAVING COUNT(DISTINCT uuid) >= 3;
> ```

### 3.6 Question 5 - Connections and percentage per traffic source

*(Question: TD2 p.3. Solution: Correction p.5)*

> [!question] Question 5
> Compute the number of connections **from each source**, and the **percentage**. You may use `IF(condition, value_if_true, value_if_false)`.

> [!success]- Solution — Q5
> ```sql
> SELECT traffic_source, COUNT(*) as nb_connections,
>   (COUNT(*) / total.cnt) * 100 as pourcentage
> FROM page_views
> CROSS JOIN (SELECT COUNT(*) as cnt FROM page_views) total
> GROUP BY traffic_source, total.cnt;
> ```

> [!warning] Exam Trap: `GROUP BY traffic_source, total.cnt`
> The constant `total.cnt` must be **in the GROUP BY** because it appears in the `SELECT` expression. Also, `COUNT(*) / total.cnt` is integer division — multiply by `100.0` to avoid truncation.

### 3.7 Question 6 - Users connected from all sources

*(Question: TD2 p.3. Solution: Correction p.5)*

> [!question] Question 6
> Which users connected from **all** the sources?

> [!success]- Solution — Q6
> ```sql
> SELECT uuid
> FROM page_views
> GROUP BY uuid
> HAVING COUNT(DISTINCT traffic_source) = 3;
> ```
> `= 3` because there are exactly **three** sources (internal=1, search=2, social=3). "All sources" = distinct-source count equals the total number of sources.

### 3.8 Question 7 - Sessions per platform (30-minute sessions)

*(Question: TD2 p.3. Solutions: Correction pp.5-6)*

> [!question] Question 7
> A **session** is a user's activity over **at most 30 minutes**. Compute the number of sessions per platform. Correction threshold: **30 min = 1 800 000 ms**.

> [!question] Question 7a
> Determine, for each user, the different **session start timestamps** and the platform used (no timestamp lower with a gap ≤ 30 minutes), in a temporary table `sessions`.

> [!success]- Solution — Q7a (session starts via `NOT EXISTS`)
> ```sql
> CREATE TEMPORARY TABLE sessions AS
> SELECT p1.uuid, p1.timestamp, p1.platform
> FROM page_views p1
> WHERE NOT EXISTS (
>   SELECT 1 FROM page_views p2
>   WHERE p2.uuid = p1.uuid
>   AND p2.timestamp < p1.timestamp
>   AND (p1.timestamp - p2.timestamp) <= 1800000
> );
> ```

> [!success]- Solution — Q7b (count per platform)
> ```sql
> SELECT platform, COUNT(*) as nb_sessions
> FROM sessions
> GROUP BY platform;
> ```

> [!tip] Reading the `NOT EXISTS`
> A row is a **session start** iff there is **no earlier** row by the same user within 30 minutes (1 800 000 ms). Equivalently: keep `p1` when nothing exists in `[p1-30min, p1)`. The correlated subquery turns "gap > 30 min from the previous view" into a set-membership test — no window functions needed.

> [!warning] Exam Trap: 30 min in milliseconds
> The `timestamp` column is in **milliseconds**, so 30 min = 30 × 60 × 1000 = **1 800 000**, not 1800. Writing `<= 30` would make almost every event a new session.

---

## 4. TP Homework - Credit Loans (Pig)

*(TP Pig §6, p.12)*

### 4.1 Dataset fields

| Field | Description |
|---|---|
| `person_age` | age of the customer |
| `person_income` | annual income of the customer |
| `person_home_ownership` | home ownership: OWN, RENT, MORTGAGE |
| `person_emp_length` | duration in months of the credit *(as written in the source)* |
| `loan_intent` | purpose of the credit (MEDICAL, EDUCATION, PERSONAL, ...) |
| `loan_grade` | A, B, C, D |
| `loan_amnt` | amount of the credit |
| `loan_int_rate` | interest rate |
| `loan_status` | status of the credit (1: not repaid, 0: repaid) |
| `loan_percent_income` | percentage of the credit amount relative to income |
| `cb_person_default_on_file` | Y/N |
| `cb_person_cred_hist_length` | history (number of credits) |

### 4.2 Work to do

Answer with **Pig**:

1. Compute the **total amount** and the **average duration** of the **unpaid** (not repaid) loans.
2. Compute the **percentage** of repaid and not repaid loans.
3. What is the **distribution** of the different **home ownership** statuses?
4. Which are the **3 most requested loan purposes**?
5. Compute the **percentage of repaid / not repaid loans by purpose, then by grade**.

> [!example]- Worked Example — Q1 and Q2 (unpaid totals + status percentages)
> **Problem:** (1) total amount and average duration of unpaid loans; (2) percentage repaid vs. not repaid.
>
> **Solution (Pig):**
> ```pig
> loans = LOAD 'credit.csv' USING PigStorage(',') AS (
>   person_age:int, person_income:double, person_home_ownership:chararray,
>   person_emp_length:double, loan_intent:chararray, loan_grade:chararray,
>   loan_amnt:double, loan_int_rate:double, loan_status:int,
>   loan_percent_income:double, cb_person_default_on_file:chararray,
>   cb_person_cred_hist_length:int);
>
> -- 1. unpaid loans: total amount + average duration
> unpaid = FILTER loans BY loan_status == 1;
> unpaid_stats = FOREACH (GROUP unpaid ALL)
>   GENERATE SUM(unpaid.loan_amnt) AS total_amount,
>            AVG(unpaid.person_emp_length) AS avg_duration;
> DUMP unpaid_stats;
>
> -- 2. percentage repaid (0) vs. not repaid (1)
> by_status = FOREACH (GROUP loans BY loan_status)
>   GENERATE group AS loan_status, COUNT(loans) AS nb;
> total = FOREACH (GROUP by_status ALL) GENERATE SUM(by_status.nb) AS n;
> pct = FOREACH (CROSS by_status, total)
>   GENERATE by_status::loan_status, (double)by_status::nb / total::n * 100 AS pct;
> DUMP pct;
> ```
> **Key points:** `GROUP ... ALL` groups the whole relation into one bag (needed for a global `SUM`/`AVG`); `CROSS` with the total row gives you the denominator for a percentage — the Pig equivalent of Hive's `CROSS JOIN (SELECT COUNT(*)...)`.

> [!example]- Worked Example — Q4 and Q5 (top 3 purposes, percentages by purpose then grade)
> **Problem:** (4) the 3 most requested `loan_intent`; (5) repaid/unrepaid percentages by `loan_intent`, then by `loan_grade`.
>
> **Solution (Pig):**
> ```pig
> -- 4. top 3 loan purposes
> by_intent = FOREACH (GROUP loans BY loan_intent)
>   GENERATE group AS intent, COUNT(loans) AS nb;
> top3 = LIMIT (ORDER by_intent BY nb DESC) 3;
> DUMP top3;
>
> -- 5a. percentage by purpose (nested FOREACH: per-group filtered counts)
> pct_intent = FOREACH (GROUP loans BY loan_intent) {
>   repaid = FILTER loans BY loan_status == 0;
>   unpaid = FILTER loans BY loan_status == 1;
>   total  = COUNT(loans);
>   GENERATE group AS intent,
>            COUNT(repaid) * 100.0 / total AS pct_repaid,
>            COUNT(unpaid) * 100.0 / total AS pct_unpaid;
> };
> DUMP pct_intent;
>
> -- 5b. same, by grade
> pct_grade = FOREACH (GROUP loans BY loan_grade) {
>   repaid = FILTER loans BY loan_status == 0;
>   unpaid = FILTER loans BY loan_status == 1;
>   total  = COUNT(loans);
>   GENERATE group AS grade,
>            COUNT(repaid) * 100.0 / total AS pct_repaid,
>            COUNT(unpaid) * 100.0 / total AS pct_unpaid;
> };
> DUMP pct_grade;
> ```
> **Key points:** the `FOREACH ... { ... }` block is the Pig way to do "conditional aggregation" per group — filter the group's bag twice, count each, divide by the group size. Multiply by `100.0` to force floating-point division.

> [!note] These solutions are added explanations
> The TP gives the questions only (no correction). The Pig above is a worked answer built from the operators in [[03_Pig_Latin_Operators|note 03]]; it is not from the source PDF. Verify field order against your actual CSV before running.

---

## 5. TP Homework - Crime Data (Hive)

*(TP Hive §7)*

### 5.1 Exercise 1

Redo the exercise of the Pig section (credit loans) **using Hive**.

### 5.2 Exercise 2 - `CrimeData_200K.csv`

*(TP Hive pp.7-8)*

The file `CrimeData_200K.csv` contains **200 thousand rows of 5 columns**. Preview (header + 5 rows):

```
Dc_Dist,Dispatch_Date_Time,Text_General_Code,Lon,Lat
25,2010-03-03 11:57:00,Fraud,-75.117665,40.019968
15,2008-02-05 15:10:00,All Other Offenses,-75.083062,40.027315
24,2015-03-17 22:17:00,Prostitution and Commercialized Vice,-75.113389,39.996459
12,2010-07-11 23:19:00,All Other Offenses,-75.223246,39.937435
2,2006-12-05 22:59:00,All Other Offenses,-75.102684,40.044051
```

Columns:

| Column | Description |
|---|---|
| `Dc_Dist` | District number |
| `Dispatch_Date_Time` | Date and time the incident was handled (dispatched) |
| `Text_General_code` | Crime categories |
| `Lon` | Longitude |
| `Lat` | Latitude |

The Police Department hired you to prepare the data for dashboards.

> [!question] Exercise 2 tasks
> 1. Download the CSV from https://tinyurl.com/crimesdataset, then create a **database** containing a table with Hive and **load** the data into it.
> 2. Give the Hive queries to answer:
>    1. How many districts are there?
>    2. Give the **percentage of crimes per district**.
>    3. Which are the **3 months with the highest number of recorded incidents**? (`month` extracts the month from the date.)

> [!success]- Solution — Exercise 2
> **Setup:**
> ```sql
> CREATE DATABASE IF NOT EXISTS crimes;
> USE crimes;
>
> CREATE TABLE crime (
>   dc_dist INT,
>   dispatch_date_time STRING,
>   text_general_code STRING,
>   lon DOUBLE,
>   lat DOUBLE
> )
> ROW FORMAT DELIMITED FIELDS TERMINATED BY ','
> STORED AS TEXTFILE
> TBLPROPERTIES ("skip.header.line.count"="1");
>
> LOAD DATA LOCAL INPATH 'CrimeData_200K.csv' INTO TABLE crime;
> ```
> **2.1 — number of districts:**
> ```sql
> SELECT COUNT(DISTINCT dc_dist) AS nb_districts FROM crime;
> ```
> **2.2 — percentage of crimes per district:**
> ```sql
> SELECT dc_dist, COUNT(*) * 100.0 / (SELECT COUNT(*) FROM crime) AS pct
> FROM crime
> GROUP BY dc_dist;
> ```
> **2.3 — top 3 months by incidents:**
> ```sql
> SELECT month(dispatch_date_time) AS m, COUNT(*) AS nb
> FROM crime
> GROUP BY month(dispatch_date_time)
> ORDER BY nb DESC
> LIMIT 3;
> ```

> [!warning] Exam Trap: `Dispatch_Date_Time` must be STRING (or TIMESTAMP) for `month()`
> The CSV value is `2010-03-03 11:57:00`. If the column is declared `INT` it becomes NULL and `month()` returns NULL. Declare it `STRING` (as above) — Hive's `month()` parses the `yyyy-MM-dd HH:mm:ss` form — or `TIMESTAMP`.

> [!note] These solutions are added explanations
> The TP gives the questions only. The queries above are worked answers consistent with the TD2 patterns in §3 and [[06_HiveQL_DML_Queries_and_ACID_Transactions|note 06]]; they are not printed in the source PDF.

---

## 6. Cross-Cutting Patterns to Memorize

| Need | Pig idiom | Hive idiom |
|---|---|---|
| Group, count, sort desc, keep top N | `LIMIT (ORDER (FOREACH (GROUP r BY k) GENERATE group, COUNT(r) AS nb) BY nb DESC) N` | `SELECT k, COUNT(*) nb FROM t GROUP BY k ORDER BY nb DESC LIMIT N` |
| Filter a bag per group then aggregate | `FOREACH (GROUP r BY k) { x = FILTER r BY cond; GENERATE group, COUNT(x); }` | `SUM(IF(cond,1,0))` inside `GROUP BY` |
| Join then disambiguate fields | `JOIN a BY k, b BY k` then `b::field` | `JOIN b ON a.k=b.k` then `b.field` (alias) |
| Percentage with a denominator | `CROSS` with `GROUP ... ALL` total | `CROSS JOIN (SELECT COUNT(*) ...) t` |
| Edges → per-node counts | two `FOREACH` + `UNION`-style duplicate + `GROUP` | `UNION ALL` two projections with 1/0 flags, then `SUM` |
| Graph 2-hop without loops | rename self-join + `FILTER u1 != u3` + `DISTINCT` | `JOIN` twice + `WHERE a != c` + `DISTINCT` |
| Sessionization (gap > threshold) | `FILTER` + self-join on "no earlier row within gap" | `NOT EXISTS` correlated subquery |
| Null-safe row selection | `FILTER r BY f IS NOT NULL` | `WHERE f IS NOT NULL` |

> [!tip] The one-line rule
> **Pig groups into bags and you aggregate inside `FOREACH`; Hive groups into rows and you aggregate with `COUNT/SUM/AVG` in `SELECT`.** Almost every translation between the two follows from that single difference.

---

## 7. Active Recall Self-Quiz

> [!question]- Q1: In TD2 Ex1, why are there two `GROUP` statements?
> **Answer:** Part **c** counts **followers per user** → `GROUP B BY user_id`. Part **e** counts **who a user follows** → `GROUP B BY follower_id`. Same data, **different key**, so two independent groups.

> [!question]- Q2: What does `airports::country` mean and why not just `country`?
> **Answer:** `::` is Pig's **field disambiguation** after a `JOIN`. Both `vols` and `airports` are in scope; `country` exists only in `airports`, but the safe and required style after a join is `airports::country`. In Hive the equivalent is a table alias (`a.country`).

> [!question]- Q3: In the Top-20 airports query, why `UNION ALL` twice instead of one `GROUP BY` on `Origin` and `Dest`?
> **Answer:** Each flight contributes **one** outgoing flight (at `Origin`) and **one** incoming flight (at `Dest`). A single row must be counted **twice** for two different airports. `UNION ALL` duplicates the row with `entrant`/`sortant` flags, then `SUM` recovers in/out counts.

> [!question]- Q4: Why does Q3 of Ex4 need `COUNT(DISTINCT uuid)` and not `COUNT(*)`?
> **Answer:** One user can view several pages at the same `timestamp`. `COUNT(*)` would count page views (false "simultaneous users"); `COUNT(DISTINCT uuid)` counts **distinct users**, which is what "users connected at the same moment" means.

> [!question]- Q5: Explain the `NOT EXISTS` in the sessionization query in one sentence.
> **Answer:** A row is a **session start** iff **no earlier view by the same user exists within 1 800 000 ms** — i.e. the previous gap exceeds 30 minutes, so a new session begins.

> [!question]- Q6: Translate "percentage of delayed flights per carrier" from Hive to Pig.
> **Answer:** `GROUP vols BY UniqueCarrier`, then per group `COUNT(FILTER ... ArrDelay>15 OR DepDelay>15)` divided by `COUNT(vols)`, times `100.0` — e.g. `FOREACH (GROUP vols BY UniqueCarrier) { late = FILTER vols BY ArrDelay>15 OR DepDelay>15; GENERATE group, COUNT(late)*100.0/COUNT(vols) AS pct; }`.

> [!question]- Q7: What is the risk in `SUM(IF(...)) / COUNT(*)` and how do you fix it?
> **Answer:** **Integer division** can truncate the proportion to 0. Fix by casting to double (`CAST(... AS DOUBLE)`) or multiplying by `1.0` / using `100.0`.

> [!question]- Q8: Which correction solutions are missing, and what should you do about it in an exam?
> **Answer:** The correction provides **no Pig solutions for Ex2 Q4–Q7** (top-20 airports, proportion delayed, percentage per carrier, most used routes). Only Hive versions exist. In an exam, translate the Hive logic to Pig with the `GROUP → FOREACH { FILTER + GENERATE }` pattern from §6.
