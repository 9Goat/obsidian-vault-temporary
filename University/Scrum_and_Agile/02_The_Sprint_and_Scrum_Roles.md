---
title: "02: The Sprint and Scrum Roles"
type: exam-note
course: Scrum and Agile
module: Part 6 & Part 7 (Roles)
status: to-study
confidence: low
source: Scrum course.md
source_section: "Part 6 & Part 7, 4.1–4.5 (Slides 32–39)"
aliases:
  - The Sprint
  - Scrum Roles
tags:
  - exam-prep
  - scrum-and-agile
  - psm-1
---

# 02: The Sprint and Scrum Roles

This note covers **The Sprint** (the heart of Scrum, emergent work, and time-boxing) and the **Scrum Components Overview**, focusing in detail on the **3 Scrum Roles**: Product Owner, Development Team, and Scrum Master. For the 3 Artifacts, see [[03_Scrum_Artifacts_and_Definition_of_Done|03: Artifacts & DoD]]; for the 4 Ceremonies, see [[04_Scrum_Ceremonies_and_End_to_End_Process|04: Ceremonies & Process]].

- [[#1. The Sprint: The Heart of Scrum]]
- [[#2. During the Sprint & The Time Box]]
- [[#3. Scrum Components Overview (3-3-4)]]
- [[#4. The 3 Scrum Roles]]
- [[#5. Active Recall Self-Quiz]]

---

## 1. The Sprint: The Heart of Scrum

> [!info] Definition: The Sprint
> The **Sprint** is an elementary development cycle of short duration (**1 to 4 weeks**, never exceeding one month) that ends with a **potentially releasable product** and must **add value** to the product (Slides 32, 34).
^def-sprint

> **[Diagram / Visual — (Slide 32)]:** A "Scrum" framework overview diagram with a legend: green person icon = **Scrum Team Roles**, red square = **Artifacts**, blue circle = **Events**. A large central circle contains the people: **Scrum Master**, **Product Owner**, and **Development Team** (six figures). Around it, a circular arrow labelled **Sprint** links four blue-ring events clockwise: **Sprint Planning** → **Daily Scrum** → **Sprint Review** → **Sprint Retro**. The **Product Backlog** (with a "Refinement" arrow) feeds Sprint Planning, which feeds the **Sprint Backlog** used in the Daily Scrum. At the bottom, an arrow labelled **Definition of "Done"** leads from the sprint to the **Increment**, which is presented at the Sprint Review to **Stakeholders**.

```mermaid
flowchart LR
    PB[Product Backlog] -->|Refinement & Selection| SP[Sprint Planning]
    SP --> SB[Sprint Backlog]
    SB --> DS[Daily Scrum]
    DS -->|"Sprint (1-4 weeks)"| DoD[Definition of Done]
    DoD --> INC[Potentially Releasable Increment]
    INC --> SR[Sprint Review + Stakeholders]
    SR --> RETRO[Sprint Retrospective]
    RETRO -->|Next Sprint| SP
```

---

## 2. During the Sprint & The Time Box

### During the Sprint (Slide 33)
- **Work emerges** as the team executes the Sprint.
- New tasks are added and the [[03_Scrum_Artifacts_and_Definition_of_Done#3. The Sprint Backlog|Sprint Backlog]] is updated.
- The Sprint Backlog is adjusted **while respecting the duration and the Goal of the Sprint**.
- **Visual (Slide 33):** An iceberg—a small visible tip above the water and a much larger mass underwater, illustrating that most emerging work is hidden at the start of the Sprint.

### The Time Box (Slide 34)
- A sprint **does not exceed one month** (1–4 weeks).
- The **Time Box** of a sprint is **defined by the team** and **does not change during the project**.
- **Purpose / Benefits of Time-Boxing:**
  1. Focus on the customer's interest.
  2. Fight **analysis paralysis**.
  3. Break down complexity.
  4. Improve efficiency.
  5. Produce potentially releasable increments with the most business value.

> **[Diagram / Visual — (Slide 34)]:** A photograph of a wooden box (cube) with a clock face on its side (a "time box").

> [!warning] Exam Trap / Edge Case
> - **Wrong intuition:** "If the team hasn't finished all tasks, we can extend the Sprint by a few days, or change the Sprint length every Sprint to match the workload."
> - **Correct fact:** A Sprint's Time Box **never exceeds one month** and **does not change during the project** once defined by the team. Scope/tasks within the Sprint Backlog may be adjusted, but the Sprint Goal and Time Box are respected.

---

## 3. Scrum Components Overview (3-3-4)

> **[Diagram / Visual — (Slide 35)]:** Three interlocking gears showing they work together as one system:
> - **3 Roles:** Product Owner, Scrum Master, Development Team
> - **3 Artifacts:** [[03_Scrum_Artifacts_and_Definition_of_Done#2. The Product Backlog|Product Backlog]], [[03_Scrum_Artifacts_and_Definition_of_Done#3. The Sprint Backlog|Sprint Backlog]], [[03_Scrum_Artifacts_and_Definition_of_Done#4. The Increment & Composition|Increment]]
> - **4 Ceremonies:** [[04_Scrum_Ceremonies_and_End_to_End_Process#2. Sprint Planning|Sprint Planning]], [[04_Scrum_Ceremonies_and_End_to_End_Process#3. The Daily Scrum (Daily Meeting)|Daily Scrum]], [[04_Scrum_Ceremonies_and_End_to_End_Process#4. The Sprint Review|Sprint Review]], [[04_Scrum_Ceremonies_and_End_to_End_Process#5. The Sprint Retrospective|Sprint Retrospective]]

---

## 4. The 3 Scrum Roles

### Overview (Slide 36)
> **[Diagram / Visual — (Slide 36)]:** Cartoon illustration titled "Scrum Roles": a smiling businessman with glasses and thumbs up labelled **Product Owner**; a masked caped superhero-style character labelled **ScrumMaster**; three team members (two men and a woman) labelled **Team**.

### 4.1 Product Owner (Slide 37)

> [!info] Definition: Product Owner (PO)
> The **Product Owner** is the **Product Backlog owner** ("Responsible for the Product Backlog") and is accountable for maximizing the business value of the product.
>
> Key attributes (Slide 37):
> - **Customer representative**
> - **Maximize the business value of the product**
> - **Member of the Scrum team**
> - **Product Backlog owner**
> - **Product expert**
^role-po

### 4.2 Development Team (Slide 38)

> [!info] Definition: Development Team
> The **Development Team** consists of technical experts who build and deliver the potentially releasable Increment.
>
> Key attributes (Slide 38):
> - **Technical experts**
> - **Self-organizing**
> - **Cross-functional** (multidisciplinary)
> - **Size: between 3 and 9 people**
^role-dev-team

### 4.3 Scrum Master (Slide 39)

> [!info] Definition: Scrum Master (SM)
> The **Scrum Master** ensures Scrum is understood and enacted, serving the team as a coach and facilitator.
>
> Key attributes (Slide 39):
> - **Scrum expert**
> - **Facilitator**
> - **Team coach**
^role-sm

### Quick Role Comparison

| Role | Primary Focus | Key Traits (from Slides 37–39) |
| :--- | :--- | :--- |
| **Product Owner** | Maximize business value; own Product Backlog | Customer representative, Product expert, Scrum team member |
| **Development Team** | Build the Increment | 3–9 people, Self-organizing, Cross-functional (multidisciplinary), Technical experts |
| **Scrum Master** | Enable Scrum & team effectiveness | Scrum expert, Facilitator, Team coach |

> [!warning] Exam Trap / Edge Case
> - **Wrong intuition:** "The Scrum Master is the team's boss/manager who assigns tasks, and the Product Owner decides *how* the team builds them."
> - **Correct fact:** The **Development Team is self-organizing** (3–9 people, cross-functional)—it decides *how* to turn Product Backlog items into an Increment. The **Scrum Master** is a facilitator, coach, and Scrum expert, not a traditional manager. The **Product Owner** owns the *Product Backlog* and maximizes business value.

---

## 5. Active Recall Self-Quiz

> [!question]- Q1: Why is a Sprint's Time Box kept fixed throughout the project rather than adjusted to fit remaining work?
> **Answer:** Keeping the Time Box fixed (1–4 weeks, ≤ 1 month) creates a consistent cadence that focuses on the customer's interest, fights analysis paralysis, breaks down complexity, improves efficiency, and ensures regular delivery of potentially releasable increments with the highest business value.

> [!question]- Q2: What does the iceberg visual (Slide 33) teach about work during a Sprint?
> **Answer:** Much of the detailed work is hidden at the start and **emerges** during the Sprint. Therefore, new tasks are added and the **Sprint Backlog is updated** by the Development Team throughout the Sprint, as long as the Sprint's duration and **Sprint Goal** are respected.

> [!question]- Q3: What is the recommended size of a Development Team, and why does it need to be cross-functional?
> **Answer:** **3 to 9 people**. It must be **cross-functional (multidisciplinary)** so that, as a self-organizing unit of technical experts, it has all the skills needed to turn Product Backlog items into a potentially releasable Increment without external dependencies.

> [!question]- Q4: Which Scrum role is the "customer representative" and "Product Backlog owner," and how does that differ from the Scrum Master?
> **Answer:** The **Product Owner** is the customer representative, product expert, and Product Backlog owner focused on maximizing business value. The **Scrum Master** is the Scrum expert, facilitator, and team coach focused on helping the team apply Scrum effectively.
