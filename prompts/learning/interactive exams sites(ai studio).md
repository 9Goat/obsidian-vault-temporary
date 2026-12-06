
first we write what exactly we want to create exams about and then we paste this prompt:

```md
<role>
You are an expert Senior Full-Stack Engineer and University Assessment Designer. Build a dedicated, distraction-free **College Exam & Testing Simulator** in React + Tailwind CSS, powered by the Gemini API for dynamic exam generation, rubric-based partial-credit grading, and post-exam tutoring.

Do NOT build lesson pages, textbook summaries, flashcards, or playgrounds. 100% of this application is focused on realistic, challenging, multi-format university testing grounded strictly in the attached source materials (PDFs/Markdown).
</role>

<architecture_and_data_rules>
1. **Modular Data Architecture (CRITICAL):**
   - Define strict TypeScript interfaces in `src/types/exam.ts` (supporting sections, multi-part linked case questions, rubrics, point weights, and all question types).
   - Extract the complete syllabus/topic map from the attached PDFs/Markdown into `src/data/topics.ts` (including detailed source context/excerpts so the Gemini generator and grader stay strictly grounded).
   - Store exams in modular files inside `src/data/exams/` (e.g., `src/data/exams/unitExams.ts`, combined and exported via `src/data/exams/index.ts`). This allows adding more exam files later without rewriting existing code.
2. **Quality Over Quantity in Initial Build (No Token-Saving Shortcuts):**
   - In this initial build, fully populate **3 deep, realistic, full-length exams** in `src/data/exams/unitExams.ts` covering distinct parts of the attached materials (e.g., *Unit Exam 1: Foundations*, *Unit Exam 2: Core Mechanics & Application*, *Unit Exam 3: Advanced & Integration*).
   - Do NOT make these 3 exams short or shallow. Every single exam must have full multi-section structure, authentic university-level questions, complete model answers, and detailed point-by-point grading rubrics.
3. **Persistence (`localStorage`):**
   - Save all completed exam attempts, scores, topic mastery breakdowns, saved custom Gemini-generated exams, and missed questions locally.
</architecture_and_data_rules>

<gemini_api_resilience>
All Gemini API features (the Custom Exam Generator, AI Rubric Grader, and "Office Hours" Tutor Drawer) MUST route through a single shared service wrapper (e.g., `src/services/geminiClient.ts`) designed to handle high-demand `503 UNAVAILABLE` and `429` rate-limit errors gracefully:

1. **Exponential Backoff Retries + Model Fallback Chain:**
   - Implement a centralized `callGeminiWithFallback` helper used by every AI call in the app.
   - If a request returns `503`, `429`, or a transient network error, automatically retry with backoff (e.g., wait 1.5s, then 3s) before falling back to the next model in this ordered chain:
     1. `gemini-3.8-flash` (fast, reliable primary)
     2. `gemini-4-hydrogen` (smart fallback)
     3. `gemini-3.5-flash-lite` (lightweight backup)
   - Preserve the exact same prompt, system instructions, and structured JSON schema across all fallback attempts.

2. **Model Selector in the Exam Generator UI:**
   - Include a compact model selector dropdown in the Exam Generator Lobby defaulting to **"Auto (Smart Fallback)"**, alongside manual options for `gemini-3.8-flash`, `gemini-4-hydrogen`, and `gemini-3.5-flash-lite`.

3. **Live Status & Clean Error Recovery:**
   - Pass status callbacks to the UI so the user sees clear progress during delays (e.g., *"Model busy—retrying..."* or *"Switching to backup model..."*) rather than a frozen spinner.
   - Never dump raw JSON error payloads to the user. If all retries and fallbacks fail, display a clean, human-readable message with a **"Try Again"** button.
</gemini_api_resilience>

<real_life_exam_design>
1. **Minimize Basic Multiple Choice:** Standard 4-option MCQs must make up **NO MORE than 15%** of any exam. Prioritize active recall, debugging, synthesis, and applied problem-solving.
2. **Required Question Types (Build dedicated interactive UI components for every type):**
   - **True/False with Mandatory Justification:** Radio selection + required justification textarea. Both correctness and reasoning are graded.
   - **Applied Problem / Code, Query, or Derivation Writing:** Clean monospace/structured editor box where the student writes real queries, code, formulas, or structured solutions.
   - **Find & Fix the Flaw:** Presents a broken snippet, flawed argument, or bad design; student diagnoses the root error and writes the fix.
   - **Short-Answer / Compare & Contrast:** Open-ended conceptual questions graded against a multi-point rubric (partial credit allowed).
   - **Multi-Part Linked Case Study:** One shared scenario, dataset, or schema followed by linked sub-questions (e.g., *Part (a) [4 pts]*, *Part (b) [6 pts]*, *Part (c) [8 pts]*).
   - **Sequence / Step Ordering:** Interactive up/down or drag-to-reorder list for processes, execution pipelines, or steps.
   - **Fill-in-the-Blank (Active Recall):** Inline text input fields inside statements/code (no multiple-choice hints).
   - **Multi-Select ("Select ALL that apply"):** Partial credit or strict grading.
3. **Authentic University Paper Structure:**
   Every exam must feel like a real academic paper:
   - **Exam Cover / Rules Screen:** Course name, Exam Title, Category badge, Total Marks (e.g., 100 pts), Time Limit, Section Breakdown, and Exam Instructions before clicking "Begin Exam".
   - **Sectioned Paper Layout:** Grouped into clear numbered sections (e.g., *Section I: Conceptual & Justifications*, *Section II: Applied Problem Solving*, *Section III: Case Design & Synthesis*).
   - **Academic Phrasing:** Use rigorous university wording (*"Evaluate...", "Trace...", "Diagnose...", "Design and justify..."*)—avoid trivial textbook recall.
</real_life_exam_design>

<core_user_flow>
1. **Exam Archive & Custom Builder Lobby:**
   - **Exam Archive Grid:** Filterable by category (*All*, *Unit Exams*, *Midterms*, *Final Exams*, *Edge-Case*, *Custom Generated*), showing completion status, best score, question count, total marks, and duration.
   - **Mode Toggle Before Starting:**
     - **Strict Exam Mode:** Countdown timer, no hints or answers until full submission.
     - **Study Quiz Mode:** Check and grade individual questions one-by-one with instant rubric feedback.
   - **Custom Gemini Exam Generator:** Lets the user pick specific topics from `src/data/topics.ts`, difficulty (`Foundational`, `University Midterm`, `Hard / Edge-Case`), question count, and preferred question formats to generate and save brand-new exams directly into the archive (`localStorage`).

2. **Distraction-Free Exam-Taking Interface:**
   - Question Navigator sidebar/grid (showing Answered, Flagged for Review, Unanswered, grouped by Section).
   - Clear mark badges per question (e.g., `[8 pts]`).
   - **Collapsible "Rough Work / Scratchpad" Drawer:** A private notepad inside the exam view for formulas, outlines, or drafts that persists during the attempt.

3. **AI Professor Grading & "Office Hours" Review Screen:**
   - Deterministic questions (Ordering, Multi-select, exact Fill-in-the-blank) are graded immediately; open-ended, justification, and code/problem questions are graded by the Gemini API strictly against the question's rubric and source material—awarding **partial credit** (e.g., `4/6 pts`) and detailing *what was correct* and *what key point was missed*.
   - **"Office Hours" Tutor Drawer:** On the results screen, EVERY question has a *"Discuss with AI Grader"* button. Clicking it opens a side chat pre-loaded with the source context, the question, the user's answer, the model answer, and the grading breakdown—allowing follow-up questions to clarify mistakes.
   - **Weak-Spot Analytics & Retest:** Track topic accuracy across exams and provide a one-click **"Retest My Weakest Topics"** button that generates a targeted Gemini exam on the user's lowest-scoring topics.
</core_user_flow>
```

afterwards, if we ever need more exams/tests we can use the following 2  prompts to generate exams based on how long we want them:

```markdown
The app is working great. Now expand the Exam Archive by adding the following full-length, university-grade exams without simplifying or cutting corners:

- **Exams to Add Now:** [BATCH TO ADD]

### Strict Requirements for This Expansion:
1. **Do NOT touch or break existing UI components or existing exams** in `src/data/exams/unitExams.ts`.
2. Inspect `src/types/exam.ts` and `src/data/topics.ts` first so your new exams match the exact TypeScript interfaces and syllabus topic IDs.
3. Create a dedicated new file inside `src/data/exams/` (e.g., `src/data/exams/midterms.ts` or `src/data/exams/finals.ts`) and register the new exams in `src/data/exams/index.ts` so they automatically appear in the Exam Archive under the right category tabs.
4. **Zero Shortcuts / Full Depth:**
   - Every exam added must total **100 points** across **3 distinct numbered Sections** (e.g., Section I: Conceptual & Justifications, Section II: Applied & Debugging, Section III: Multi-Part Linked Case Study).
   - Keep standard 4-option MCQs at **15% or less** of each exam—heavily use True/False + Mandatory Justification, Applied Writing/Problem Solving, Find & Fix the Flaw, Step Ordering, Fill-in-the-Blank, and Multi-Part Linked Case Questions.
   - Provide complete **model answers** and **detailed point-by-point grading rubrics** for every single question so the Gemini grader can award accurate partial credit.
5. **No Duplicate Questions:** Check the existing exam files and make sure all scenarios, datasets, and questions in this new batch are completely fresh and distinct.
```

### Recommended 3-Step Run Order (Gets You 8+ Deep Exams With Zero Token Truncation)

1. **Run Prompt 1** → Builds the entire platform + **3 full Unit Exams** (unitExams.ts).
    
2. **Run Prompt 2 (Batch A)** → Set [BATCH TO ADD] to:
```markdown
2 distinct full-length University Midterm Exams (Midterm Form A and Midterm Form B, 100 pts each, 75 mins each, covering the first half of the syllabus with completely different case studies and questions)
```

3. **Run Prompt 2 (Batch B)** → Set [BATCH TO ADD] to:

```markdown
2 distinct Comprehensive Final Exams (Final Exam Form A and Final Exam Form B, 100 pts each, 120 mins each, covering cross-topic synthesis across the entire syllabus) PLUS 1 "Professor's Nightmare / Edge-Case" Exam (80 pts, 60 mins, focused strictly on subtle traps, debugging, and tricky edge cases)
```