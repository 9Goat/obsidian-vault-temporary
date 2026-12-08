---
title: "01: Agility in Practice and Scrum Theory"
type: exam-note
course: Scrum and Agile
module: Part 4 & Part 5
status: to-study
confidence: low
source: Scrum course.md
source_section: "Parts 4–5 (Slides 19–31)"
aliases:
  - Agility in Practice
  - Scrum Theory
tags:
  - exam-prep
  - scrum-and-agile
  - psm-1
---

# 01: Agility in Practice and Scrum Theory

This note covers **Agility in Practice** (the Agile umbrella and the Scrum Ball Point Game) and **Scrum Definition & Theory** (empirical process control, the three pillars, the iterative and incremental approach, and divide-and-conquer principles). These foundations explain *why* Scrum works the way it does before diving into [[02_The_Sprint_and_Scrum_Roles|The Sprint and Scrum Roles]].

- [[#1. Agility in Practice & The Agile Umbrella]]
- [[#2. Agile Game 1: The Scrum Ball Point Game]]
- [[#3. Scrum Definition & Framework]]
- [[#4. Empirical Process Control & The Three Pillars]]
- [[#5. Iterative & Incremental Approach, Divide & Conquer, and Optimization]]
- [[#6. Active Recall Self-Quiz]]

---

## 1. Agility in Practice & The Agile Umbrella

> [!info] Definition: Agile Umbrella
> **Agile** is an umbrella term covering multiple lightweight methods and frameworks; **Scrum** is one framework under the Agile umbrella.
>
> Methods/frameworks under the Agile umbrella (Slide 19):
> - **Scrum**
> - **FDD** (Feature-Driven Development)
> - **Kanban**
> - **DSDM** (Dynamic Systems Development Method)
> - **XP** (Extreme Programming)
> - **ASD** (Adaptive Software Development)
> - **Lean**
> - **Crystal**
^def-agile-umbrella

> **[Diagram / Visual — (Slide 19)]:** Title "Agility in practice". A hand-drawn black umbrella labelled **AGILE**. Around/under it are the names of the agile methods and frameworks: **Scrum, FDD, Kanban, DSDM, XP, ASD, Lean, Crystal**.

> [!warning] Exam Trap / Edge Case
> - **Wrong intuition:** "Agile and Scrum are the same thing."
> - **Correct fact:** Agile is the broader umbrella philosophy/category; Scrum is one specific framework within it (alongside Kanban, XP, Lean, etc.).

---

## 2. Agile Game 1: The Scrum Ball Point Game

- **Duration:** 20 minutes (timer icon: `"20 Min"`, Slide 20).
- **Visual (Slide 20):** A timer showing `"20 Min"` next to a humorous cartoon of people juggling/tossing many colored balls, with the French caption: *"When I think of all the work waiting for me at the office!"*

### Rules (Slide 21)
- You are a team.
- Between each team member, the balls must take flight (go through the air).
- **No passing** to your direct neighbor.
- The **starting point is the finishing point**.
- All team members must touch the ball **only once**, except the starting point, which is also the finishing point.
- A ball that falls, touches the ground, or does not respect these rules is **lost**.

### Debrief Questions (Slide 22)
- What happened? How is it going?
- How did you experience it?
- What worked? What did not work?
- What did you observe?
- How did you organize yourselves?
- Were there any leaders?
- What was your best iteration and why?
- Where did the improvement come from? Did we work harder? Faster?
- Did the team's self-organization work well?
- Where did the "leadership" come from? With what style? Did it work?

> [!tip] Added explanation
> The Ball Point Game demonstrates **self-organization**, **iterative improvement** across short cycles, and **flow**—teams improve throughput not by working frantically faster, but by inspecting and adapting their process each iteration.

---

## 3. Scrum Definition & Framework

> [!info] Definition: Scrum (Official Scrum Guide Definition)
> "A framework within which people can address complex adaptive problems, while productively and creatively delivering products of the highest possible value." — Ken Schwaber and Jeff Sutherland, *Scrum Guide* (Slide 24).
^def-scrum

> **[Diagram / Visual — (Slide 25)]:** A funnel (framework) diagram. The text "Scrum is a" is on the left and "Framework" on the right of the funnel. Four circles enter the funnel at the top: **Change** (green), **Complexity** (dark navy), **Productivity** (blue), and, lower in the funnel, **Creativity** (pink/salmon). A down arrow exits the funnel at the bottom toward the text: **"Product with the highest possible value"**. Takeaway: Scrum is a framework that takes change, complexity, productivity and creativity and channels them into a product of the greatest possible value.

```mermaid
flowchart TD
    A[Change] --> F[Scrum Framework]
    B[Complexity] --> F
    C[Productivity] --> F
    D[Creativity] --> F
    F --> E[Product with the highest possible value]
```

> [!warning] Exam Trap / Edge Case
> - **Wrong intuition:** "Scrum is a methodology or prescriptive step-by-step process."
> - **Correct fact:** Scrum is a **framework**, not a rigid methodology—it provides structure within which people address complex adaptive problems.

---

## 4. Empirical Process Control & The Three Pillars

> [!info] Definition: Empirical Process Control (Scrum Theory)
> Scrum is founded on **empirical process control theory** (empiricism): knowledge comes from **experience** and making **decisions based on what is known** (Slide 26).
^def-empiricism

> **[Diagram / Visual — (Slide 26)]:** Colored circles and arrows: **Known facts** (teal) → **Decision making** (green). **Experiences** (orange) **+** **Decision making** → **Knowledge** (large purple circle). Takeaway: knowledge comes from experience combined with decisions made on the basis of known facts.

> [!info] Definition: The Three Pillars of Scrum
> Three pillars uphold every implementation of empirical process control (Slide 27):
> 1. **Transparency** — significant aspects of the process must be visible to those responsible for the outcome.
> 2. **Inspection** — Scrum users must frequently inspect Scrum artifacts and progress toward a Sprint Goal to detect undesirable variances.
> 3. **Adaptation** — if an inspector determines that one or more aspects of a process deviate outside acceptable limits, the process or material must be adjusted as soon as possible.
^def-three-pillars

```mermaid
flowchart LR
    T[Transparency] --- E((Empirical Process Control))
    I[Inspection] --- E
    A[Adaptation] --- E
```

*(Note: See [[04_Scrum_Ceremonies_and_End_to_End_Process|04: Ceremonies & Process]] for how the [[04_Scrum_Ceremonies_and_End_to_End_Process#3. The Daily Scrum (Daily Meeting)|Daily Scrum]] and other ceremonies operationalize Transparency, Inspection, and Adaptation.)*

---

## 5. Iterative & Incremental Approach, Divide & Conquer, and Optimization

### Iterative and Incremental Approach (Slide 28)
> **[Diagram / Visual — (Slide 28)]:** A large blue box at the top: **"Iterative and incremental approach"**, with two red boxes beneath it: **"Optimize predictability"** and **"Control risk"**.

- Scrum uses an **iterative and incremental approach** specifically to:
  1. **Optimize predictability**
  2. **Control risk**

### Divide and Conquer (Slide 29)
*(Adapted from "Kanban and Scrum — Making the Most of Both")*

- **Divide the organization** into **small teams** *(visual: three oval groups of stick-figure people)*.
- **Divide the work** into a list of **small, concrete deliverables** *(visual: large green cube → split into many small cubes → stacked into a tower with currency markers € arrows up and down, representing cost/value)*.
- **Divide time** into **short iterations of fixed duration** *(visual: timeline from January to April with tick marks and arrows pointing down to cubes of progressively increasing size/completeness)*.

### Optimizing the Release Plan and the Process (Slide 30)
*(Adapted from "Kanban and Scrum — Making the Most of Both")*

- **Update and optimize the release plan:** Review the priorities in collaboration with the customer, based on what you learned after each iteration *(visual: figures turning interlocking red gears)*.
- **Optimize the process:** Capitalize on good practices and improve the less good ones after each iteration *(visual: three road signs — **CONTINUE DOING**, **START DOING**, **STOP DOING**)*.

### Big Group vs. Small Team (Slide 31)
> **A large group** spending **a lot of time** building **a big thing**
>
> ⇓ *(replaced by)*
>
> **A small team** spending **a little time** building **a small thing… but integrating regularly** to see **the whole.**

---

## 6. Active Recall Self-Quiz

> [!question]- Q1: How does empirical process control generate knowledge, and what happens if one of the three pillars is missing?
> **Answer:** Knowledge comes from **experience** combined with **decisions made on the basis of known facts**. All three pillars (**Transparency**, **Inspection**, **Adaptation**) are required together: without transparency, inspection is misleading; without inspection, deviations go undetected; without adaptation, inspection produces no improvement.

> [!question]- Q2: Why does Scrum use an iterative and incremental approach instead of building everything in one big phase?
> **Answer:** To **optimize predictability** and **control risk**. By dividing work into small concrete deliverables, teams into small units, and time into short fixed-length iterations, teams integrate regularly, inspect real working increments, and adjust both the release plan and the process after every iteration.

> [!question]- Q3: In the Scrum Ball Point Game, what do the rules (no passing to direct neighbors, balls must take flight, starting = finishing point) force the team to practice?
> **Answer:** They prevent brute-force sequential handoffs and force **self-organization**, **cross-team coordination**, **process inspection**, and **iterative improvement** (as highlighted in the debrief: improvement comes from how the team organizes and adapts, not merely working harder or faster).

> [!question]- Q4: What is the difference between optimizing the release plan and optimizing the process after an iteration?
> **Answer:** **Optimizing the release plan** means reviewing product priorities *with the customer* based on what was learned. **Optimizing the process** means the team reflects internally on practices—deciding what to **Continue Doing**, **Start Doing**, and **Stop Doing**.

> [!question]- Q5: A colleague says "We use Kanban, so we are not Agile because Agile means Scrum." How would you correct them?
> **Answer:** **Agile** is an umbrella term encompassing many methods and frameworks—including **Scrum, Kanban, XP, Lean, FDD, DSDM, ASD, and Crystal**. Using Kanban is still Agile; Scrum is just one framework under the Agile umbrella.
