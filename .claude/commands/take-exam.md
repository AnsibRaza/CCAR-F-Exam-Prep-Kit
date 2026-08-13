---
description: Start an interactive, proctored run of a generated CCAR-F practice exam — pick by name, or leave blank to choose from a list
argument-hint: [exam name or form letter — leave blank to pick from a list]
arguments: [exam]
---

Run a generated CCAR-F practice exam in this project as an interactive proctored test. This command is the scripted equivalent of the manual launch prompt in `practice_exams/PRACTICE_EXAM_HOW_TO_RUN.md` — same rules, but it finds the right files for you instead of making you remember `PRACTICE_EXAM_<LETTER>/PRACTICE_EXAM_<LETTER>_QUESTIONS.md` paths.

## 1. Discover available exams

Glob `practice_exams/PRACTICE_EXAM_*/PRACTICE_EXAM_*_QUESTIONS.md`. Each form lives in its own subdirectory, e.g. `practice_exams/PRACTICE_EXAM_A/PRACTICE_EXAM_A_QUESTIONS.md`.

- **None found** — tell the user no exams have been generated yet in this project, point them at `/generate-practice-exam [count] [domain]`, and stop. Don't fabricate an exam.
- **One or more found** — for each match, Read only as much as you need (the `# CCAR-F Practice Exam — Form X` title line and the bolded stats line right beneath it, e.g. "**60 items · 120 minutes · Scaled cut score 720**" or "**10 items · ~20 minutes · Domain 1 ... only**") to build a short, human-readable label. Don't read the full exam file — that's wasted context for this step. Example labels:
  - "Form A — Full Mock Exam (60 items, all domains)"
  - "Form B — Domain 1 Drill (10 items, Agentic Architecture & Orchestration)"

  Build each label only from what the file's own title and stats line actually say — don't invent a domain breakdown or item count that isn't stated there.

## 2. Resolve `$exam` to exactly one exam

- **`$exam` is empty** — present every discovered exam as a single-select list using AskUserQuestion: one question, header "Exam", each option's label the short name from step 1, each option's description the file's stats line. Use the user's pick.
- **`$exam` is non-empty** — match it case-insensitively against (a) the form letter alone or with "form" (`"A"`, `"form a"`, `"Form B"`), and (b) words in the title/stats line (`"full mock"`, `"domain 1"`, `"drill"`, `"60"`, `"d1"`).
  - Exactly one match → proceed with it directly, no need to ask.
  - Zero matches → tell the user what didn't match, then show the full list via AskUserQuestion.
  - More than one match → show just the matching candidates via AskUserQuestion and let the user disambiguate.

State the resolved exam in one line before continuing, e.g. "Starting Form B — Domain 1 Drill (10 items)." For long exams (roughly 30+ items or ~60+ minutes) this is also the moment to mention that running it in a fresh session keeps context cleaner over a long proctored run — but proceed in the current session unless the user asks to start a new one.

## 3. Run the exam

Let `$QUESTIONS` and `$KEY` be the resolved exam's `practice_exams/PRACTICE_EXAM_<FORM>/PRACTICE_EXAM_<FORM>_QUESTIONS.md` and `_KEY.md` paths, and `$N` its item count from step 1.

1. Read `$QUESTIONS` now. Do **not** open `$KEY` until all `$N` questions are answered.
2. Before Q1, show the scenario preamble for Scenario 1. Show each new scenario's preamble the first time you reach it.
3. Present exactly ONE question per message:
   - Question number and "Question _n_ of $N"
   - The question stem
   - The options, in the order they appear in the file
   - For multiple-response items, state how many to select
   - **Shuffle the option order and relabel**, starting at A, across however many options the item has (4 for single-answer, 5 for multi-response). The file stores the correct answer(s) as A (and B, for multi-response items) throughout; randomising prevents position pattern-matching. Keep an internal record of your shuffle per question so you can grade accurately later.
4. After each answer: reply with ONLY "Recorded." and then the next question. NO feedback, NO correct answer, NO explanation, NO hints, NO reaction of any kind to correctness — and don't let your wording vary in a way that leaks it either.
5. Accept answers as single letters, or multiple letters for multi-response items (e.g. "AC" or "A,C"). "SKIP" records the item as unanswered and moves on. "BACK" lets the user revise the previous answer. "STATUS" reports only the question number and elapsed time.
6. Keep the running answer log internally — don't display it mid-exam.
7. After the last question, read `$KEY` and produce a report:
   a. **HEADLINE**: score out of `$N`. Report pass/fail only if the key states an explicit scoring band (like Form A's 42/60 ≈ 720-cut approximation) — if the key says there's no meaningful pass/fail mapping for this form (as Form B's does), report the raw score only and say so plainly.
   b. **BREAKDOWN table**: if the exam spans multiple domains, a domain breakdown (domain, items, correct, %, band) per the key's own scoring-bands table. If it's a single-domain form, a task-statement coverage table instead, per the key's own coverage table. Use whichever the key actually provides — don't invent one it doesn't have.
   c. **ITEM-BY-ITEM table**: question number, domain/task-statement, the user's answer, correct answer, ✅/❌.
   d. For **every** incorrect item: what the correct option does that theirs doesn't, and which judgement pattern or task statement it tests — written as feedback, not a quotation of the key.
   e. **WEAKEST AREAS**: the task statement(s) missed most, with which domain guide section(s) (`domains/D1_...md`–`domains/D5_...md`) to re-read.
   f. **PATTERN ANALYSIS**: whether the wrong answers cluster into a recognisable habit (e.g. trusting prompt-based enforcement over deterministic enforcement, reaching for a bigger context window, choosing over-engineered fixes) — only report a pattern if it's visible across 2+ misses; don't force one out of a single miss.
8. Timing: note the start time. Target is 2 minutes per item (`$N × 2` minutes total). Report total elapsed time at the end. Don't interrupt about time unless asked with "STATUS".

Begin now: resolve the exam per steps 1–2, then start with the Scenario 1 preamble and Question 1.

---

Argument received: exam=$exam
