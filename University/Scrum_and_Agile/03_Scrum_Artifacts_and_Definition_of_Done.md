---
title: "03: Scrum Artifacts and Definition of Done"
type: exam-note
course: Scrum and Agile
module: Part 7 (Artifacts & DoD)
status: to-study
confidence: low
source: Scrum course.md
source_section: "Part 7, 4.6–4.14 (Slides 40–48)"
aliases:
  - Scrum Artifacts
  - Definition of Done
tags:
  - exam-prep
  - scrum-and-agile
  - psm-1
---

# 03: Scrum Artifacts and Definition of Done

This note covers the **3 Scrum Artifacts** (**Product Backlog**, **Sprint Backlog**, and **The Increment**) and the **Definition of "DONE" (DoD)**, including full examples from the course slides. For the roles that own them, see [[02_The_Sprint_and_Scrum_Roles|02: The Sprint & Roles]]; for the ceremonies that inspect and adapt them, see [[04_Scrum_Ceremonies_and_End_to_End_Process|04: Ceremonies & Process]].

- [[#1. Scrum Artifacts Overview]]
- [[#2. The Product Backlog]]
- [[#3. The Sprint Backlog]]
- [[#4. The Increment & Composition]]
- [[#5. The Definition of "DONE" (DoD)]]
- [[#6. Active Recall Self-Quiz]]

---

## 1. Scrum Artifacts Overview

> [!info] Definition: Scrum Artifacts Purpose
> Scrum has **3 artifacts** designed specifically to **maximize the transparency of information** (Slide 40):
> 1. **Product Backlog**
> 2. **Sprint Backlog**
> 3. **The Increment**
^def-artifacts

> **[Diagram / Visual — (Slide 40)]:** Three illustrations: a stack of feature layers (Feature A, B, C, ...) in blue (**Product Backlog**); a grid of blue slabs paired with green cubes (**Sprint Backlog**: selected items broken into tasks); a blue cube made of layers (**Increment**).

---

## 2. The Product Backlog

> [!info] Definition: Product Backlog
> - An **ordered list** of everything that might be required in the product.
> - The **single source of requirements** for the entire Scrum team.
> - Written/owned by the **PO (Product Owner)** (see [[02_The_Sprint_and_Scrum_Roles#4.1 Product Owner (Slide 37)|Product Owner]]).
> - Evolves as the project progresses: it is a **"living artifact"** (Slide 41).
^def-product-backlog

### Content and Level of Detail (Slide 42)
Each Product Backlog item includes:
- A **description**
- An **order**
- An **estimate of the product value**
- An **estimate of the team effort**

*The first (highest-priority) features are generally more detailed than the following ones.*

> **[Diagram / Visual — (Slide 42)]:** A vertical bar representing the Product Backlog, with a double-headed arrow labelled **High** (top), **Priority** (middle), **Low** (bottom):
> - **Top (green):** *"Small User Stories, detailed and item ready for consumption in the next iteration."*
> - **Middle (yellow/salmon):** *"Medium and Large User Stories. Might need to be split into smaller User Stories, or incorporate more detail."*
> - **Bottom (blue):** *"Epics, Use Cases, larger requirements specifications, ideas."*
>
> **Takeaway:** The highest-priority items are small and detailed; lower-priority items are large and vague.

### Product Backlog Example (Slide 43)
Project: **SCRUM Test Project** — Query: Product Backlog *(original spelling preserved as written in the slide)*:

| Title | State | Backlog Priority | Story Points | Business Value | Iteration Path |
| :--- | :--- | :--- | :--- | :--- | :--- |
| As a Bank Customer I want to Register to the Online banking system so I can see my profile | Approved | 9 | 5 | 9 | `\Release 1\Sprint 1` |
| As a registered online banking cuotomer I want to login to online banking system so that I can View my profile | Approved | 9 | 5 | 9 | `\Release 1\Sprint 1` |
| As a Logged in Customer I want to my Account Transactions | Approved | 9 | 8 | 9 | `\Release 1\Sprint 1` |
| As a Logged In Customer I want to Create a New Account | Approved | 7 | 8 | 7 | `\Release 1\Sprint 1` |
| As a Logged In Customer I want to Pay my Creadit Card instalments | New | 5 | 8 | 5 | `\Release 1\Sprint 2` |
| As a Logged in Customer I want to Pay my Mobile Bill | New | 5 | 8 | 5 | `\Release 1\Sprint 2` |
| As a Logged in Customer I want to See Currency Rates | New | 5 | 5 | 5 | `\Release 1\Sprint 2` |
| As a Logged In Customer I want to Transfer Money between my accounts | New | 4 | 8 | 4 | `\Release 1\Sprint 3` |
| As a Logged In Customer I want to Add Local & International Beneficiaries | New | 4 | 13 | 4 | `\Release 1\Sprint 3` |
| As a Logged in Customer I want to Change my Password | New | 4 | 3 | 4 | `\Release 1\Sprint 2` |
| As a registered online banking cuotomer I want to recover my Password if I forget it | New | 4 | 5 | 4 | `\Release 1\Sprint 3` |
| **Total** | | | **76** | | |

---

## 3. The Sprint Backlog

> [!info] Definition: Sprint Backlog
> - **Belongs to the Development Team.**
> - A **subset of the Product Backlog**.
> - Contains the items that make it possible to achieve the **Sprint Goal**.
> - Makes visible the work needed to reach the Sprint Goal.
> - A **detailed plan** that makes the progress of the Sprint visible.
> - **Updated by the Development Team throughout the Sprint** (Slide 45).
^def-sprint-backlog

> **[Diagram / Visual — (Slide 45)]:** A hand-drawn sketch: a tall "product backlog" column (green top items circled, yellow lower items) with an arrow to a "sprint backlog" column (green items) beside which each item is broken down into small green task cards (3, 3, 2, and 3 tasks per item). **Takeaway:** The Sprint Backlog is the top slice of the Product Backlog, with each item broken into tasks.

### Sprint Backlog Example (Slide 44)
Project: **Shopping Website**

| Priority | Product Backlog Items | User Story # | User Story | Story Point | Estimate (Hours) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Database Creation | 9 | As an operations engineer, I want to be able store all customer information, so that I can serve to customers. | 40 | 240 |
| 2 | Login Page | 15 | As a site member, I want to login the site, so that I can do online shopping. | 20 | 160 |
| 3 | Category Page | 23 | As a site member, I want to be able to look for different categories of brands, so that I can choose what I want. | 100 | 400 |
| 4 | Payment Process | 18 | As a site member, I will be able to make payment, so that my deliveries can be shipped. | 40 | 240 |
| 5 | Contact Page | 3 | As a site member, I want to be able to find contact information of the site, so that in case I need, I can contact. | 13 | 80 |
| 6 | Banner Area | 1 | As a marketing personnel, I want to be able to make advertisement, so that I can attract visitors | 8 | 40 |

> [!warning] Exam Trap / Edge Case
> - **Wrong intuition:** "The Product Owner owns and updates the Sprint Backlog during the Sprint."
> - **Correct fact:** The **Product Owner** owns the **Product Backlog**; the **Development Team** owns and updates the **Sprint Backlog** throughout the Sprint.

---

## 4. The Increment & Composition

> [!info] Definition: The Increment
> - **Usable and potentially releasable.**
> - Must match the **Definition of "DONE"** (Slide 46).
> - **Composition (Slide 47):**
>   $$\text{Sprint Increment} = \text{Product Backlog items completed this Sprint} + \text{Cumulative value of all previous increments}$$
^def-increment

> **[Diagram / Visual — (Slide 46)]:** Left-to-right flow:
> 1. Product Owner formalizes the **PRODUCT BACKLOG** →
> 2. Team identifies what it will deliver in the **SPRINT BACKLOG** →
> 3. **SPRINT (1 to 4 weeks):** Team produces what is in the Sprint Backlog, with **Daily Scrum** ("Mêlée quotidienne") →
> 4. **PRODUCT potentially releasable, with an additional increment**.

> **[Diagram / Visual — (Slide 47)]:** A rising staircase of three steps (bottom to top):
> 1. **Product Backlog items completed and delivered during the Sprint** (lowest)
> 2. **The cumulative value of previous increments** (middle)
> 3. **The Sprint Increment** (highest)

---

## 5. The Definition of "DONE" (DoD)

> [!info] Definition: Definition of "DONE" (DoD)
> - It is a **team contract**, specific to the team.
> - Enables a **shared understanding of finished work**.
> - **Must be respected by the whole team.**
> - **"DONE" is the acceptance criterion in the Product Backlog** (Slide 48).
^def-dod

> **[Diagram / Visual — (Slide 48)]:** The word "DONE" in large red 3D letters with a target (bullseye) as the letter "O" and two arrows stuck in the center.

> [!warning] Exam Trap / Edge Case
> - **Wrong intuition:** "An Increment only includes the new features built in the current Sprint."
> - **Correct fact:** The Increment is **cumulative**—it is the sum of all Product Backlog items completed in the current Sprint *plus* the value of all previous Sprints' increments, and every piece must meet the **Definition of "DONE"**.

---

## 6. Active Recall Self-Quiz

> [!question]- Q1: Why is the Product Backlog called a "living artifact," and why are items at the top smaller than items at the bottom?
> **Answer:** It evolves continuously as the project progresses and new requirements or feedback emerge. High-priority items at the top are small, detailed User Stories ready for the next Sprint, while lower-priority items at the bottom remain large and vague (Epics, Use Cases, ideas) until needed—avoiding wasted upfront detail.

> [!question]- Q2: Who owns the Product Backlog vs. the Sprint Backlog, and how do their contents differ?
> **Answer:** The **Product Owner** owns the **Product Backlog** (the single ordered source of all product requirements). The **Development Team** owns the **Sprint Backlog** (a subset of top Product Backlog items selected for the Sprint Goal, broken down into concrete tasks and updated throughout the Sprint).

> [!question]- Q3: What makes an Increment "potentially releasable"?
> **Answer:** It is usable, integrates the current Sprint's completed Product Backlog items with all previous increments, and strictly satisfies the team's **Definition of "DONE"**.

> [!question]- Q4: What role does the Definition of "DONE" play for the Scrum Team?
> **Answer:** It acts as a **team contract** creating a shared understanding of what "finished" means, serves as the acceptance criterion for Product Backlog items, and must be respected by the whole team.
