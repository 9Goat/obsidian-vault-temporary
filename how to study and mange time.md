---
title: Personal AI Study & Learning Workflow
type: workflow-guide
tags:
  - productivity
  - study-system
  - workflow
---

# Personal AI Study & Learning Workflow

> [!abstract] My Honest Audit of Your Current Toolkit
> Your prompts are genuinely high-quality—**do not throw them away.** However, trying to use every tool you collected will make you spend more time *preparing* to study than *actually studying*.
> 
> Here is the ruthless cut to make your system fast, 100% free, and effortless:
> 1. **DROP Knowt & Thea:** Knowt limits you to 1 AI file/month, and Thea caps your daily cramming questions while trapping your notes inside its app. **Anki** (100% free on Desktop, Android via *AnkiDroid*, or iPhone via *AnkiWeb* browser) + **Obsidian** + **Gemini** completely replace both—with zero limits and better phone hallway reviews.
> 2. **STOP converting all PDFs upfront:** Converting 15 lecture PDFs on Day 1 feels productive, but it's disguised procrastination. **Only convert the 1–2 lectures you are studying TODAY.**
> 3. **Use Gemini Guided Learning as your #1 Tutor (ChatGPT `/study` as backup):** Gemini works inside Projects/Gems and gives you interactive quizzes, flashcards, and visuals on the free tier. ChatGPT `/study` doesn't work inside Projects.
> 4. **Use alphaXiv for "on-the-spot" PDF reading & AI papers (not full tutoring):** Highlighting a confusing formula or French paragraph directly on a PDF in **alphaXiv** is way faster than starting a new chat. Save **Gemini Guided Learning** for structured section-by-section lessons and quizzes.
> 5. **Put the AI Studio Exam Simulator on a "VIP Only" rule:** Building a React app takes setup time. **Only** build an AI Studio Exam Simulator for **hard university midterms/finals**—never for routine weekly studying.
> 6. **Fix why you forget Permanent Notes:** Reading great AI-generated notes creates the *illusion* of knowing. For AI & programming, you only remember what you **build from a blank file** and **review in Anki**.

---

## Your Streamlined 6-Tool Stack (100% Free)

| Role | Tool to Use | Where You Use It |
| :--- | :--- | :--- |
| **1. Find Resources** | Web AI + `searching for resources.md` | Laptop |
| **2. Quick PDF Q&A & AI Papers** | **alphaXiv** (browser extension / web reader) | Laptop (inline PDF questions & AI research papers) |
| **3. Interactive Tutor** | **Gemini Guided Learning** (inside a Gem/Project) + `for guided learning ai.md` | Laptop |
| **4. Notes & Vault** | **Obsidian** + Copilot (`OpenCode` + `gemini-4-hydrogen`) + `/obsidian-study-architect` | Laptop (write) / Phone (read in hallway) |
| **5. Long-Term Memory** | `/anki-card-architect` -> **Anki** (with **FSRS** enabled, 5–10 min daily) | Laptop (generate & import) / **Phone** (hallway / outside / bed) |
| **6. Hard Exam Prep** | **Google AI Studio Exam Simulator** (`interactive exams sites(ai studio).md`) | Laptop (Midterms & Finals only) |

> [!tip] One-Time Anki Setup (Do This Once)
> In **Anki Desktop**, open **Deck Options -> FSRS -> Enable FSRS** (and click **Save**). FSRS automatically schedules reviews smarter than Anki's old default algorithm, cutting your daily hallway review workload by ~20–30% for the same memory retention.

---

## Workflow 1: Studying for University Exams
*Goal: Understand the syllabus fast, pass with high marks, zero wasted formatting time.*

### Step 1: Convert ONLY Today's Lecture (5 mins — Laptop)
1. Pick **1 lecture PDF** you are studying right now (do *not* batch-convert the whole semester).
   - *Quick Skim / Spot Help:* If you just want to read the PDF in your browser first and ask quick questions or translate a tricky slide, open it in **alphaXiv** and highlight the exact line to ask its AI.
2. Run `convert pdf courses to md.md` (or `/pdf-to-course-markdown`) in Gemini/ChatGPT to get a clean `.md` file, **OR** if the PDF is short and clean (under ~20 slides), skip straight to Step 2 with the PDF.
3. Open **Obsidian Copilot Chat** (`OpenCode` + `gemini-4-hydrogen`), run `/obsidian-study-architect`, choose **Exam Mode** (if it doesn't infer it automatically), approve the **Proposed Note Plan**, and let it build your structured chapter note (with collapsed `> [!question]-` active-recall quizzes).
   - *Rule:* Never spend more than 10 minutes tweaking the note. Let AI build it; your job is to **learn** it.

### Step 2: Learn 1 Section at a Time (1–2 Pomodoros — Laptop)
1. Open **Gemini Guided Learning** (inside a Gemini Gem/Project for that course), attach the `.md`/PDF file, and paste `for guided learning ai.md`.
2. Approve the Table of Contents it generates.
3. Go through **one sub-section at a time**: read the short explanation, study the worked example, and **answer its end-of-section challenge without looking at your notes.**
   - *(Tip: Keep the original PDF open in **alphaXiv** on the side if you want to quickly inspect a visual diagram or highlight a single equation without derailing your Guided Learning session.)*
4. Once done, update your Obsidian note's YAML `status` / `confidence` properties to track where you stand.

### Step 3: Lock It In for Hallway Reviews (2 mins — Laptop -> Phone)
1. At the end of your study session, open **Obsidian Copilot Chat** and run `/anki-card-architect` on the chapter note you just finished (e.g., `/anki-card-architect [[01_Trees_and_Graphs]]`).
2. It automatically generates high-yield **Basic + Cloze** cards (with proper Anki MathJax & trap cards) and saves them to `_anki_exports/<Note_Name>_anki.txt`.
3. Open **Anki Desktop** -> **File -> Import** -> select that `.txt` file (sub-decks and formatting load automatically from the headers) -> click **Import** -> hit **Sync**.
4. Review those cards on your **phone** when walking, waiting in college hallways, or relaxing—never waste desk focus time on simple memorization.

### Step 4: Exam Simulation (1–2 Weeks Before Midterms/Finals — Laptop)
1. **Weekly check-ins:** Just use the collapsed `> [!question]-` quiz inside your Obsidian note + Gemini Guided Learning quizzes.
2. **Big Midterms & Finals:** Feed your course `.md` files into **Google AI Studio** with `interactive exams sites(ai studio).md` to spin up your realistic University Exam Simulator (strict timer, partial-credit AI professor grading, and weak-spot retests).

---

## Workflow 2: Permanent Learning (AI, Programming & Tech)
*Goal: Truly master skills long-term, connect ideas across projects, and never forget them a month later.*

> [!warning] The Golden Rule for Permanent Learning
> **Do NOT transcribe entire 300-page programming books or video courses with `convert pdf courses to md.md`.** You will burn out and forget it anyway. Use the lean **Learn -> Build -> Capture -> Anki** loop below instead.

### Step 1: Filter the Best Resource First (10 mins — Laptop)
1. Run `searching for resources.md` in AI search to find 1–2 modern, hands-on resources (e.g., official docs, a top GitHub repo, or a structured video course).
2. **For AI Research Papers:** Use **alphaXiv** directly to explore papers, read the AI overview/visual blog, and highlight sections to ask inline questions without switching tabs.
3. Pick **ONE** resource and close the other 10 tabs.

### Step 2: Active Guided Learning + Coding Along (1–2 Pomodoros — Laptop)
1. Learn the concept using **Gemini Guided Learning** (with `for guided learning ai.md` or standard chat) alongside your code editor—or **alphaXiv** + your code editor when working through an AI paper.
2. **Never just watch or read.** Type and run every piece of code yourself, break it on purpose, and test what happens.

### Step 3: Capture Permanent Atomic Notes (5 mins — Laptop)
1. When you finish a topic (e.g., *Python Decorators*, *Self-Attention*, *Docker Volumes*), paste your lesson chat summary, alphaXiv notes/highlights, or doc excerpt into **Obsidian Copilot Chat**.
2. Run `/obsidian-study-architect` and choose **Permanent Mode**.
3. Review the Proposed Note Plan so it updates existing notes in `10_Concepts/`, creates walkthroughs in `20_Guides_and_Sources/`, and keeps `00_MOCs/` organized—avoiding duplicates.

### Step 4: The "Anti-Forgetting" Loop (Why You Won't Forget Anymore)
You forget permanent notes because you never force your brain to **retrieve and use** them. Do these two things:
1. **The Blank-File Test (Next Day):** Before starting a new topic, open a blank code file or blank sheet and try to implement or explain yesterday's concept **without opening Obsidian**. Check your Obsidian note *only* after getting stuck.
2. **Micro-Anki Export (2 mins):** Right after creating a Permanent Concept note in `10_Concepts/`, run `/anki-card-architect` on it in **Obsidian Copilot Chat**. It automatically generates **3–5 atomic cards** (intuition, core syntax/pattern, gotcha/trade-off) into `_anki_exports/<Concept>_anki.txt`. Import it into Anki Desktop (`File -> Import`), hit **Sync**, and review on your **phone** for 5 minutes a day so concepts stay sharp months later.

---

## General Rules & Anti-Procrastination System

Apply these rules to **both** workflows every single day:

### 1. How to Beat Procrastination & Start Immediately
- **The 2-Minute Micro-Start:** Never tell yourself *"I'm going to study Chapter 4 for 2 hours."* Tell yourself: *"I am just going to sit at my desk, open Gemini, and finish ONE 5-minute sub-section."* Starting removes 80% of the resistance.
- **Stay Out of Bed:** Desk/chair = deep focus (Laptop). Bed/hallway = light review only (Anki flashcards or reading Obsidian notes on your phone).
- **Daily Plan Only (3 Tasks Max):** Every morning or night, write **only today's** top 1–3 tiny study targets on paper or a daily note—never plan a 3-week schedule you'll break by Thursday.

### 2. How to Run Your Pomodoros Without Drifting
- **25 min focus / 5 min break** (or 40/10 once you're in flow).
- **The "Tool-Tinkering Ban":** During a 25-minute Pomodoro timer, you are **forbidden** from editing prompts, tweaking Obsidian themes/plugins, or organizing folders. If you think of a prompt tweak, write it on a scrap note and only touch it *after* your study Pomodoros are done.
- **Phone in Another Room (during Laptop Pomodoros):** Keep your phone away while studying at the desk; save the phone strictly for breaks or hallway Anki sessions.

### 3. The "Explain It in Your Head" Checkpoint
Before ending any study session, close your laptop for 60 seconds and explain what you just learned **out loud or in your head** as if teaching a friend. Wherever your explanation gets vague or tangled is the *exact* gap to review tomorrow.