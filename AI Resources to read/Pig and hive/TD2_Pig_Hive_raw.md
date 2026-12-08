# Hadoop Querying with Pig and Hive: Exercise Sheet (TD2) with Corrections

*Sources: `TD2_Pig_Hive-3.pdf` (exercise sheet, 3 pages) and `Correction_TD_Hadoop_Pig_Hive-1.pdf` (correction, 6 pages). Each question is paired directly with its matching solution, tagged with the source file and page.*

**Exercise sheet header (TD2, p. 1):**

- Institution: ISET-Bizerte
- Department: Information Technology (Technologies de l'Informatique)
- Subject: Big Data Management (Gestion des données massives)
- Academic year: 2022 - 2023
- Level: DSI3
- Instructor: H. HMIDA
- Title: Querying Hadoop with Pig and Hive

**Correction header (Correction, p. 1):** "Correction of the Hadoop TD: Pig and Hive". ISET-Bizerte • Department of Information Technology • Level: DSI3 • Subject: Big Data Management • Year: 2022 - 2023.

---

## 1 Exercise 1: Twitter Data Analysis (Pig)

### 1.1 Exercise 1: Context and File Format

*(TD2, p. 1)*

We have a text file `tw.txt` taken from Twitter databases, whose format is as follows:

```
USER_ID \t FOLLOWER_ID \n
```

where `USER_ID` and `FOLLOWER_ID` represent Twitter user identifiers.

For example, the following extract:

```
12 13
12 14
12 15
16 17
```

Users 13, 14 and 15 are followers of user 12. User 17 is a follower of 16.

### 1.2 Exercise 1, Question 1: Pig Script for Followers Analysis

*(Question: TD2, p. 1. Solution: Correction, p. 1)*

**Question 1.** Write a Pig script that performs the following tasks:

- a. Load the content of the file.
- b. Select the rows without missing values.
- c. Count the number of followers per user, sorted in descending order.
- d. Clean the previous result by eliminating outliers, considering a minimum threshold of 3 followers.
- e. Count the number of users that a user follows.
- f. Display the two results.

**Solution: Pig Latin script (processing followers, filters and cleaning):**

```pig
-- a. Load the content of the file
A = LOAD 'tw.txt' USING PigStorage('\t') AS (user_id:chararray, follower_id:chararray);

-- b. Select the rows without missing values
B = FILTER A BY user_id IS NOT NULL AND follower_id IS NOT NULL;

-- c. Count the number of followers per user, sorted in descending order
C1 = GROUP B BY user_id;
C2 = FOREACH C1 GENERATE group AS user_id, COUNT(B) AS nb_followers;
C3 = ORDER C2 BY nb_followers DESC;

-- d. Eliminate outliers (minimum threshold of 3 followers)
D = FILTER C3 BY nb_followers >= 3;

-- e. Count the number of users that a user follows
E1 = GROUP B BY follower_id;
E2 = FOREACH E1 GENERATE group AS user_id, COUNT(B) AS nb_following;

-- f. Display the two results
DUMP D;
DUMP E2;
```

### 1.3 Exercise 1, Question 2: Two-Level Relations Between Users

*(Question: TD2, p. 1. Solution: Correction, pp. 1-2)*

**Question 2.** We want to determine the 2-level relations between users. For example, if 14 is a follower of 12 and 18 is a follower of 14, then there is a 2-level relation between 12 and 14. *(sic: as written in the source; the relation described is between 12 and 18.)* Write the necessary Pig code, giving a result without duplicates and without loops (b follows a and a follows b).

**Solution: 2-level relations (no duplicates, no loops):**

```pig
-- Rename fields to perform a clean self-join
B1 = FOREACH B GENERATE user_id AS u1, follower_id AS u2;
B2 = FOREACH B GENERATE user_id AS u2_bis, follower_id AS u3;

-- Join: the follower from level 1 becomes the followed user at level 2
J = JOIN B1 BY u2, B2 BY u2_bis;

-- Extract the direct relation level 1 -> level 3
R2_raw = FOREACH J GENERATE u1, u3;

-- Filter out loops (Example: a follows b, and b follows a -> u1 == u3)
R2_no_loop = FILTER R2_raw BY u1 != u3;

-- Remove duplicates
R2_final = DISTINCT R2_no_loop;
```

---

## 2 Exercises 2 and 3: Air Traffic Analysis (Pig and Hive)

### 2.1 Exercise 2: Context and Data Files (Pig)

*(TD2, pp. 1-2)*

**Exercise 2: (Analysis of air traffic data).** The data on US domestic air traffic (see https://community.amstat.org/jointscsg-section/dataexpo/dataexpo2009) are provided as 2 CSV files:

**`airports.csv`:** list of airports described by the following fields:

| Field | Description |
|---|---|
| `iata` | IATA airport code |
| `airport` | Airport name |
| `city` | Airport city |
| `state` | USA state |
| `country` | Airport country |
| `lat` | Latitude |
| `long` | Longitude |

**`2008.csv`:** details of the 2008 flights with the following structure (the source shows two side-by-side column pairs; they are listed here in reading order, left pair first, then right pair):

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

After loading the files into HDFS, answer the following questions with **a Pig Latin script for each question**:

1. Which routes (source-destination) have flight times of more than 7 hours.
2. Which are the destination countries of flights delayed for weather reasons.
3. What is the cause of cancellation of the largest number of flights.
4. The Top 20 airports according to the total number of flights. For each airport code, compute the incoming and outgoing flights per day and per month.
5. Compute the proportion of delayed flights (a flight is considered delayed if the delay is greater than 15 min).
6. Compute the percentage of delayed flights per carrier (company).
7. Which are the most heavily used routes.

### 2.2 Exercise 3: Statement (Hive)

*(TD2, p. 2)*

**Exercise 3:** Solve the previous exercise with Hive.

### 2.3 Exercises 2 and 3: Table Creation and Loading (Hive Version)

*(Correction, p. 2)*

> **Note:** The correction file provides these table definitions (Hive version) as the setup for the Hive solutions. For the Pig solutions, the relations `vols` and `airports` are used directly. No separate Pig `LOAD` statements are given in the correction file. (`vols` = flights; `airports` field `lon` here corresponds to `long` in the exercise sheet.)

```sql
CREATE TABLE airports (
  iata STRING, airport STRING, city STRING, state STRING, country STRING, lat DOUBLE, lon DOUBLE
) ROW FORMAT DELIMITED FIELDS TERMINATED BY ',';

CREATE TABLE vols (
  Year INT, Month INT, DayofMonth INT, DayOfWeek INT, DepTime INT, CRSDepTime INT,
  ArrTime INT, CRSArrTime INT, UniqueCarrier STRING, FlightNum INT, TailNum STRING,
  ActualElapsedTime INT, CRSElapsedTime INT, AirTime INT, ArrDelay INT, DepDelay INT,
  Origin STRING, Dest STRING, Distance INT, TaxiIn INT, TaxiOut INT, Cancelled INT,
  CancellationCode STRING, Diverted INT, CarrierDelay INT, WeatherDelay INT,
  NASDelay INT, SecurityDelay INT, LateAircraftDelay INT
) ROW FORMAT DELIMITED FIELDS TERMINATED BY ',';
```

### 2.4 Exercises 2 and 3, Question 1: Routes With Flight Time Over 7 Hours

*(Question: TD2, p. 2. Solutions: Correction, pp. 2-3)*

**Question 1.** Which routes (source-destination) have flight times of more than 7 hours (420 minutes)?

**Solution, Pig:**

```pig
vols_7h = FILTER vols BY AirTime > 420;
lignes_7h = FOREACH vols_7h GENERATE Origin, Dest;
DUMP (DISTINCT lignes_7h);
```

**Solution, Hive:**

```sql
SELECT DISTINCT Origin, Dest FROM vols WHERE AirTime > 420;
```

### 2.5 Exercises 2 and 3, Question 2: Destination Countries of Weather-Delayed Flights

*(Question: TD2, p. 2. Solutions: Correction, p. 3)*

**Question 2.** Which are the destination countries of flights delayed for weather reasons?

**Solution, Pig:**

```pig
vols_meteo = FILTER vols BY WeatherDelay > 0;
vols_dest = JOIN vols_meteo BY Dest, airports BY iata;
pays_dest = FOREACH vols_dest GENERATE airports::country;
DUMP (DISTINCT pays_dest);
```

**Solution, Hive:**

```sql
SELECT DISTINCT a.country FROM vols v JOIN airports a ON v.Dest = a.iata WHERE v.WeatherDelay > 0;
```

### 2.6 Exercises 2 and 3, Question 3: Most Frequent Cancellation Cause

*(Question: TD2, p. 2. Solutions: Correction, p. 3)*

**Question 3.** What is the cause of cancellation of the largest number of flights?

**Solution, Pig:**

```pig
vols_annules = FILTER vols BY Cancelled == 1;
grp_cause = GROUP vols_annules BY CancellationCode;
cnt_cause = FOREACH grp_cause GENERATE group AS cause, COUNT(vols_annules) AS nb;
top_cause = LIMIT (ORDER cnt_cause BY nb DESC) 1;
DUMP top_cause;
```

**Solution, Hive:**

```sql
SELECT CancellationCode, COUNT(*) as nb FROM vols WHERE Cancelled = 1 GROUP BY CancellationCode ORDER BY nb DESC LIMIT 1;
```

### 2.7 Exercises 2 and 3, Question 4: Top 20 Airports and Daily/Monthly Statistics

*(Question: TD2, p. 2. Solutions: Correction, pp. 3-4)*

**Question 4.** The Top 20 airports according to the total number of flights. For each airport code, compute the incoming and outgoing flights per day and per month.

**Solution, Pig:** *No Pig solution for this question is provided in the correction file.*

**Solution, Hive (global Top 20):**

```sql
SELECT airport, COUNT(*) as total FROM (
  SELECT Origin AS airport FROM vols
  UNION ALL
  SELECT Dest AS airport FROM vols
) t GROUP BY airport ORDER BY total DESC LIMIT 20;
```

**Solution, Hive (daily and monthly statistics):**

```sql
SELECT airport, Year, Month, DayofMonth, SUM(entrant) as nb_entrant, SUM(sortant) as nb_sortant
FROM (
  SELECT Dest as airport, Year, Month, DayofMonth, 1 as entrant, 0 as sortant FROM vols
  UNION ALL
  SELECT Origin as airport, Year, Month, DayofMonth, 0 as entrant, 1 as sortant FROM vols
) t GROUP BY airport, Year, Month, DayofMonth;
```

*(In the code, `entrant` = incoming and `sortant` = outgoing.)*

### 2.8 Exercises 2 and 3, Question 5: Proportion of Delayed Flights

*(Question: TD2, p. 2. Solutions: Correction, p. 4)*

**Question 5.** Compute the proportion of delayed flights (a flight is considered delayed if the delay is greater than 15 min).

**Solution, Pig:** *No Pig solution for this question is provided in the correction file.*

**Solution, Hive:**

```sql
SELECT SUM(IF(ArrDelay > 15 OR DepDelay > 15, 1, 0)) / COUNT(*) as proportion_retard FROM vols;
```

*(`proportion_retard` = delayed proportion.)*

### 2.9 Exercises 2 and 3, Question 6: Percentage of Delayed Flights per Carrier

*(Question: TD2, p. 2. Solutions: Correction, p. 4)*

**Question 6.** Compute the percentage of delayed flights per carrier (company).

**Solution, Pig:** *No Pig solution for this question is provided in the correction file.*

**Solution, Hive:**

```sql
SELECT UniqueCarrier, (SUM(IF(ArrDelay > 15 OR DepDelay > 15, 1, 0)) / COUNT(*)) * 100 as pct_retard FROM vols GROUP BY UniqueCarrier;
```

*(`pct_retard` = delayed percentage.)*

### 2.10 Exercises 2 and 3, Question 7: Most Heavily Used Routes

*(Question: TD2, p. 2. Solutions: Correction, p. 4)*

**Question 7.** Which are the most heavily used routes?

**Solution, Pig:** *No Pig solution for this question is provided in the correction file.*

**Solution, Hive:**

```sql
SELECT Origin, Dest, COUNT(*) as nb_vols FROM vols GROUP BY Origin, Dest ORDER BY nb_vols DESC;
```

---

## 3 Exercise 4: Weblog Analysis (HiveQL)

### 3.1 Exercise 4: Context, File Structure and Sample Data

*(TD2, p. 3)*

**Exercise 4: (Weblog analysis).** The company Outbrain published, on the Kaggle platform (https://www.kaggle.com/c/outbrain-click-prediction/data), these web logs containing data on internet users' visits to various web pages (page views) and the clicks on the recommendations contained in these pages.

The file `page_views.csv` is structured as follows:

| Field | Description |
|---|---|
| `uuid` | user identifier |
| `document_id` | document identifier (web page) |
| `timestamp` | (ms since 1970-01-01 - 1465876799998) |
| `platform` | (desktop = 1, mobile = 2, tablet = 3) |
| `geo_location` | (country>state>DMA) |
| `traffic_source` | (internal = 1, search = 2, social = 3) |

and a preview of a few rows of this file:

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

Give the HiveQL queries that answer the following questions (questions 1-7 below, each followed by its solution from the correction file).

### 3.2 Exercise 4, Question 1: Creating the page_views Table

*(Question: TD2, p. 3. Solution: Correction, p. 4)*

**Question 1.** Create a `page_views` table according to the structure of the CSV file, knowing that the property `skip.header.line.count` must be set to 1 to ignore the header of the CSV file.

**Solution:**

```sql
CREATE TABLE page_views (
  uuid STRING, document_id INT, timestamp BIGINT, platform INT, geo_location STRING, traffic_source INT
)
ROW FORMAT DELIMITED FIELDS TERMINATED BY ','
STORED AS TEXTFILE
TBLPROPERTIES ("skip.header.line.count"="1");
```

### 3.3 Exercise 4, Question 2: Loading the CSV Data

*(Question: TD2, p. 3. Solution: Correction, p. 5)*

**Question 2.** Load the data from the CSV file.

**Solution:**

```sql
LOAD DATA LOCAL INPATH 'page_views.csv' INTO TABLE page_views;
```

### 3.4 Exercise 4, Question 3: Users Connected at the Same Moment

*(Question: TD2, p. 3. Solution: Correction, p. 5)*

**Question 3.** Are there users who connected at the same moment?

**Solution:**

```sql
SELECT timestamp, COUNT(DISTINCT uuid) as nb_users
FROM page_views
GROUP BY timestamp
HAVING nb_users > 1;
```

### 3.5 Exercise 4, Question 4: Timestamps With At Least 3 Distinct Connections

*(Question: TD2, p. 3. Solution: Correction, p. 5)*

**Question 4.** Which are the timestamps for which there are at least 3 connections from different users?

**Solution:**

```sql
SELECT timestamp
FROM page_views
GROUP BY timestamp
HAVING COUNT(DISTINCT uuid) >= 3;
```

### 3.6 Exercise 4, Question 5: Connections and Percentage per Traffic Source

*(Question: TD2, p. 3. Solution: Correction, p. 5)*

**Question 5.** Compute the number of connections from each source. Compute the percentage (you can use the function `IF(condition, valeur_Vrai, valeur_Faux)`, i.e. `IF(condition, value_if_true, value_if_false)`).

**Solution:**

```sql
SELECT traffic_source, COUNT(*) as nb_connections,
  (COUNT(*) / total.cnt) * 100 as pourcentage
FROM page_views
CROSS JOIN (SELECT COUNT(*) as cnt FROM page_views) total
GROUP BY traffic_source, total.cnt;
```

*(`pourcentage` = percentage.)*

### 3.7 Exercise 4, Question 6: Users Connected From All Sources

*(Question: TD2, p. 3. Solution: Correction, p. 5)*

**Question 6.** Which users connected from all the sources?

**Solution:**

```sql
SELECT uuid
FROM page_views
GROUP BY uuid
HAVING COUNT(DISTINCT traffic_source) = 3;
```

### 3.8 Exercise 4, Question 7: Number of Sessions per Platform

*(Question: TD2, p. 3. Solutions: Correction, pp. 5-6)*

**Question 7.** If we define a session as the activity of a user over at most 30 minutes, compute the number of sessions from each platform. To answer this question, proceed with the following steps (correction threshold: 30 min = 1 800 000 ms):

#### 3.8.1 Exercise 4, Question 7a: Temporary Table of Session Start Timestamps

*(Question: TD2, p. 3. Solution: Correction, p. 5)*

**Question 7a.** Determine, for each user, the different session start timestamps and the platform used (no timestamp that is lower with a gap <= 30 minutes), in a temporary table `sessions`.

**Solution (temporary table of unique sessions):**

```sql
CREATE TEMPORARY TABLE sessions AS
SELECT p1.uuid, p1.timestamp, p1.platform
FROM page_views p1
WHERE NOT EXISTS (
  SELECT 1 FROM page_views p2
  WHERE p2.uuid = p1.uuid
  AND p2.timestamp < p1.timestamp
  AND (p1.timestamp - p2.timestamp) <= 1800000
);
```

#### 3.8.2 Exercise 4, Question 7b: Final Count of Sessions per Platform

*(Question: TD2, p. 3. Solution: Correction, p. 6)*

**Question 7b.** Count the different sessions of each platform from the intermediate table.

**Solution (final count of sessions per platform):**

```sql
SELECT platform, COUNT(*) as nb_sessions
FROM sessions
GROUP BY platform;
```

---

## Table of Contents

*A paired exercise sheet and correction for a Big Data Management lab covering Pig Latin and HiveQL analyses of Twitter follower data, US air traffic data and Outbrain web logs.*

- [Hadoop Querying with Pig and Hive: Exercise Sheet (TD2) with Corrections](#hadoop-querying-with-pig-and-hive-exercise-sheet-td2-with-corrections)
  - [1 Exercise 1: Twitter Data Analysis (Pig)](#1-exercise-1-twitter-data-analysis-pig)
    - [1.1 Exercise 1: Context and File Format](#11-exercise-1-context-and-file-format)
    - [1.2 Exercise 1, Question 1: Pig Script for Followers Analysis](#12-exercise-1-question-1-pig-script-for-followers-analysis)
    - [1.3 Exercise 1, Question 2: Two-Level Relations Between Users](#13-exercise-1-question-2-two-level-relations-between-users)
  - [2 Exercises 2 and 3: Air Traffic Analysis (Pig and Hive)](#2-exercises-2-and-3-air-traffic-analysis-pig-and-hive)
    - [2.1 Exercise 2: Context and Data Files (Pig)](#21-exercise-2-context-and-data-files-pig)
    - [2.2 Exercise 3: Statement (Hive)](#22-exercise-3-statement-hive)
    - [2.3 Exercises 2 and 3: Table Creation and Loading (Hive Version)](#23-exercises-2-and-3-table-creation-and-loading-hive-version)
    - [2.4 Exercises 2 and 3, Question 1: Routes With Flight Time Over 7 Hours](#24-exercises-2-and-3-question-1-routes-with-flight-time-over-7-hours)
    - [2.5 Exercises 2 and 3, Question 2: Destination Countries of Weather-Delayed Flights](#25-exercises-2-and-3-question-2-destination-countries-of-weather-delayed-flights)
    - [2.6 Exercises 2 and 3, Question 3: Most Frequent Cancellation Cause](#26-exercises-2-and-3-question-3-most-frequent-cancellation-cause)
    - [2.7 Exercises 2 and 3, Question 4: Top 20 Airports and Daily/Monthly Statistics](#27-exercises-2-and-3-question-4-top-20-airports-and-dailymonthly-statistics)
    - [2.8 Exercises 2 and 3, Question 5: Proportion of Delayed Flights](#28-exercises-2-and-3-question-5-proportion-of-delayed-flights)
    - [2.9 Exercises 2 and 3, Question 6: Percentage of Delayed Flights per Carrier](#29-exercises-2-and-3-question-6-percentage-of-delayed-flights-per-carrier)
    - [2.10 Exercises 2 and 3, Question 7: Most Heavily Used Routes](#210-exercises-2-and-3-question-7-most-heavily-used-routes)
  - [3 Exercise 4: Weblog Analysis (HiveQL)](#3-exercise-4-weblog-analysis-hiveql)
    - [3.1 Exercise 4: Context, File Structure and Sample Data](#31-exercise-4-context-file-structure-and-sample-data)
    - [3.2 Exercise 4, Question 1: Creating the page_views Table](#32-exercise-4-question-1-creating-the-page_views-table)
    - [3.3 Exercise 4, Question 2: Loading the CSV Data](#33-exercise-4-question-2-loading-the-csv-data)
    - [3.4 Exercise 4, Question 3: Users Connected at the Same Moment](#34-exercise-4-question-3-users-connected-at-the-same-moment)
    - [3.5 Exercise 4, Question 4: Timestamps With At Least 3 Distinct Connections](#35-exercise-4-question-4-timestamps-with-at-least-3-distinct-connections)
    - [3.6 Exercise 4, Question 5: Connections and Percentage per Traffic Source](#36-exercise-4-question-5-connections-and-percentage-per-traffic-source)
    - [3.7 Exercise 4, Question 6: Users Connected From All Sources](#37-exercise-4-question-6-users-connected-from-all-sources)
    - [3.8 Exercise 4, Question 7: Number of Sessions per Platform](#38-exercise-4-question-7-number-of-sessions-per-platform)
      - [3.8.1 Exercise 4, Question 7a: Temporary Table of Session Start Timestamps](#381-exercise-4-question-7a-temporary-table-of-session-start-timestamps)
      - [3.8.2 Exercise 4, Question 7b: Final Count of Sessions per Platform](#382-exercise-4-question-7b-final-count-of-sessions-per-platform)
