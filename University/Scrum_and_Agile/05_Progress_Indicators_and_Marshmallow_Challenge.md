---
title: "05: Progress Indicators and the Marshmallow Challenge"
type: exam-note
course: Scrum and Agile
module: "Parts 13–14 & Closing"
status: to-study
confidence: low
source: Scrum course.md
source_section: "Parts 13–14 & 12.0 (Slides 61–68)"
aliases:
  - Progress Indicators
  - Burndown and Burnup
  - Velocity
  - Marshmallow Challenge
tags:
  - exam-prep
  - scrum-and-agile
  - psm-1
---

# 05: Progress Indicators and the Marshmallow Challenge

This note covers Scrum **Progress Indicators** (**Burndown Chart**, **Burnup Chart**, and **Velocity**), **Agile Game 2: The Marshmallow Challenge** (rules and the hidden-assumptions lesson), and **Closing PSM I Resources**. For how Velocity feeds into planning, see [[04_Scrum_Ceremonies_and_End_to_End_Process#2. Sprint Planning|Sprint Planning]].

- [[#1. Progress Indicators: Burndown vs. Burnup Charts]]
- [[#2. Progress Indicators: Velocity]]
- [[#3. Agile Game 2: The Marshmallow Challenge]]
- [[#4. Closing: Useful Links & PSM I Resources]]
- [[#5. Active Recall Self-Quiz]]

---

## 1. Progress Indicators: Burndown vs. Burnup Charts

> [!info] Definition: Burndown vs. Burnup Charts
> - **Burndown Chart (Sprint objective / "Objectif Sprint"):** Tracks **remaining effort** (e.g., hours) over the days of a **single Sprint** toward the Sprint goal (Slide 61).
> - **Burnup Chart (Product objective / "Objectif Produit"):** Tracks **completed work** against **total scope** across **multiple Sprints** toward the Product goal / deadline, making **scope changes visible** (Slide 61).
^def-burn-charts

> **[Diagram / Visual — (Slide 61)]:** Two charts side by side:
> - **Left — Burndown Chart** (caption: **Sprint objective** — "Objectif Sprint"): Vertical axis `CAPACITY [h]` (20–160 h); horizontal axis `SPRINT [day]` (1–10). **IDEAL EFFORT HOURS** (blue) descends linearly from 160 h to 0 at day 10. **EFFORT REMAINING** (red) starts at 160, drops quickly to ~110 h by day 2, stays nearly flat through days 3–5, then drops steeply through days 6–8 and reaches 0 near day 10.
> - **Right — Burnup Chart** (caption: **Product objective** — "Objectif Produit"): Vertical axis `Points`; horizontal axis `Sprints`. Includes: **Total Scope** (blue, steps up early, dips slightly, then runs flat), **Ideal Trajectory** (yellow straight line from origin to Total Scope at deadline), **Completed** (green S-curve), two pink dashed **Projection** lines (optimistic reaches Total Scope by deadline; pessimistic later), and a vertical dashed **Deadline at Sprint N**.

### Comparison Table

| Feature | Burndown Chart | Burnup Chart |
| :--- | :--- | :--- |
| **Objective** | **Sprint objective** | **Product objective** |
| **Vertical Axis** | Remaining effort (e.g., Hours) | Story Points |
| **Horizontal Axis** | Sprint days (e.g., Days 1–10) | Sprints (up to Deadline at Sprint N) |
| **Scope Changes** | Not explicitly separated | **Explicitly visible** via the Total Scope line |

---

## 2. Progress Indicators: Velocity

> [!info] Definition: Velocity
> - The team's **velocity** is the **number of effort points (story points) completed** per Sprint (Slide 62).
> - The **Product Owner** uses velocity to **adjust the product "roadmap"** (and it is an input to [[04_Scrum_Ceremonies_and_End_to_End_Process#Inputs and Outputs (Slide 53)|Sprint Planning]]).
^def-velocity

> **[Diagram / Visual — (Slide 62)]:** Hand-drawn **VELOCITY** chart for **TEAM XXL**. Vertical axis: `US DONE (STORY POINTS)` (10–60). Horizontal axis: `SPRINTS` (1–8).
> - **Points per Sprint:** ~20 (S1), 20 (S2), ~30 (S3), ~37 (S4), ~42 (S5), ~32 (S6), ~43 (S7), ~43 (S8).
> - **Running Average (`AV.`):** 20, 23, 26, 29, 29, 30, 31.
> - **Takeaway:** Velocity tends to **stabilize over Sprints** and provides a reliable basis for **forecasting**.

> [!warning] Exam Trap / Edge Case
> - **Wrong intuition:** "Velocity measures how fast a team *works* and should be used to compare two different teams."
> - **Correct fact:** Velocity is a team-specific empirical measure of **completed effort points** used for **forecasting** and adjusting the **product roadmap** (and Sprint capacity planning).

---

## 3. Agile Game 2: The Marshmallow Challenge

- **Duration:** **20 minutes** (timer icon `"20 Min"`, Slide 63).
- **Visual (Slide 63):** A timer `"20 Min"` next to a photo of white marshmallows overlaid with `"THE MARSHMALLOW CHALLENGE"`.

### Rules (Slide 64)
- You are a team.
- Build the **tallest structure**, and it must be **free-standing (self-supporting)**.
- Measured from the **surface of the table to the top of the marshmallow** (cannot be suspended from a chair, ceiling, or chandelier; if spaghetti rises higher than the marshmallow, measurement is still to the marshmallow).
- The **whole marshmallow must be on top** (cutting or eating part of the marshmallow disqualifies the team).
- **Kit resources:** **20 spaghetti sticks**, **1 meter of string**, **1 meter of adhesive tape**. Teams are free to break the spaghetti and cut the tape and string.

### Debrief & Core Lesson (Slide 65)
- Debrief questions:
  - What did you learn from this experience? Did you practice the Scrum way in this game?
  - Challenge or collaboration within the team? Active listening?
  - Did you think about improving?
  - Did you think about working iteratively and incrementally?
  - What do you think of your achievement? Of your organization?
- **Core Lesson (Hidden Assumptions):**
  - The marshmallow is a **metaphor for the hidden assumptions of a project** (e.g., assuming marshmallows are light and easily supported, only to discover too late when testing at the end that they collapse the structure).
  - **Main takeaway:** We must **identify project assumptions** (real customer needs, product cost, service duration), **test them early, and test them often**—this iterative prototyping mechanism drives effective innovation.

---

## 4. Closing: Useful Links & PSM I Resources

- **Official Scrum Guide Reference (Slide 66):** [scrumguides.org](http://www.scrumguides.org/)
- **PSM I Practice Assessments (Slide 66):** [scrum.org/open-assessments](https://www.scrum.org/open-assessments)
- **Certification (Slides 67–68):** Professional Scrum Master I (PSM I) certification.

---

## 5. Active Recall Self-Quiz

> [!question]- Q1: When should you use a Burnup Chart instead of a Burndown Chart?
> **Answer:** Use a **Burndown Chart** to track remaining effort within a **single Sprint** (Sprint objective). Use a **Burnup Chart** across **multiple Sprints** (Product objective) when you need to track completed work against **total scope** and make **scope changes** visible.

> [!question]- Q2: How does the Product Owner use Velocity, and why does the TEAM XXL chart show a running average?
> **Answer:** The **Product Owner** uses velocity (effort points completed per Sprint) to **adjust the product roadmap** and forecast delivery. Because individual Sprints fluctuate (e.g., 20 to 43 points), the running average shows how velocity **stabilizes over Sprints** for more reliable forecasting.

> [!question]- Q3: What is the central agile lesson of the Marshmallow Challenge?
> **Answer:** The marshmallow represents **hidden project assumptions** (customer needs, cost, duration). Waiting until the final minute to place the marshmallow causes catastrophic collapse; instead, teams must work **iteratively and incrementally** to **test assumptions early and often**.
