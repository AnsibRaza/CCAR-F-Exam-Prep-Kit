# How to run a practice exam

**Nothing ships pre-built in this project.** All practice exam content is
generated locally and gitignored (see `practice_exams/` in `.gitignore`) —
generate a form yourself first, e.g.:

```
/generate-practice-exam 60 weighted
```

for a full 60-item Form A matched to the official blueprint weights, or
`/generate-practice-exam 10 D1` for a shorter single-domain drill. Either
produces a `practice_exams/PRACTICE_EXAM_<FORM>/PRACTICE_EXAM_<FORM>_QUESTIONS.md` /
`_KEY.md` pair in that form's own subdirectory.

## Quickest way: `/take-exam`

```
/take-exam
```

Run it bare and it lists every generated form in this project as a pick-one
menu — you don't need to remember filenames or form letters. Or pass a name
or letter directly, e.g. `/take-exam Form B` or `/take-exam domain 1 drill`,
and it starts that one immediately if the match is unambiguous. It runs the
exact same proctoring rules documented below — one question at a time,
shuffled options, no feedback until the end, then a full graded report.

**For a long form (Form A's full 60 items especially)**, consider starting a
fresh Cowork session first so the 120-minute run doesn't share context with
whatever you were doing before — `/take-exam` will remind you of this for
longer forms, but it's your call.

## Manual / advanced: run it yourself

If you're not using Claude Code slash commands, or want to see exactly what
`/take-exam` does under the hood, start a **new Cowork session** in the
**project root** (not this `practice_exams/` subfolder — the paths below are
relative to root) and paste the prompt below. It's written for Form A; swap
in the filenames, item count, and time target for any other form.

---

## The launch prompt

```
Run my CCAR-F practice exam as an interactive proctored test.

FILES
- Questions: practice_exams/PRACTICE_EXAM_A/PRACTICE_EXAM_A_QUESTIONS.md
- Answer key: practice_exams/PRACTICE_EXAM_A/PRACTICE_EXAM_A_KEY.md

RULES — follow these exactly.

1. Read practice_exams/PRACTICE_EXAM_A/PRACTICE_EXAM_A_QUESTIONS.md now. Do NOT open
   practice_exams/PRACTICE_EXAM_A/PRACTICE_EXAM_A_KEY.md until I have answered all 60 questions.

2. Before Q1, show the scenario preamble for Scenario 1. Show each new
   scenario's preamble when we first reach it.

3. Present exactly ONE question per message:
   - Question number and "Question N of 60"
   - The question stem
   - The four options
   - For multiple-response items, state how many to select
   - SHUFFLE the option order and relabel A–D. The stored file has the
     correct answer as A throughout; randomising prevents position
     pattern-matching. Keep an internal record of how you shuffled each
     question so you can grade accurately.

4. After I answer: reply with ONLY "Recorded." and then the next question.
   NO feedback. NO correct answer. NO explanation. NO hints. NO reaction
   of any kind to whether I was right or wrong. Do not vary your wording
   in a way that signals correctness.

5. Accept my answers as single letters (A/B/C/D) or, for multiple-response
   items, as two letters (e.g. "AC" or "A,C"). If I type "SKIP", record it
   as unanswered and move on. If I type "BACK", let me change my previous
   answer. If I type "STATUS", tell me the question number and elapsed
   time only.

6. Keep a running answer log internally. Do not display it mid-exam.

7. After Q60, read practice_exams/PRACTICE_EXAM_A/PRACTICE_EXAM_A_KEY.md and produce a report:

   a) HEADLINE: score out of 60, percentage, and PASS / FAIL against the
      42/60 (70%) band that approximates the 720 scaled cut score.

   b) DOMAIN BREAKDOWN table: domain, items, correct, percentage, and
      whether it falls in the "solid" or "needs work" band from the key.

   c) ITEM-BY-ITEM table for all 60: question number, domain, my answer,
      correct answer, ✅/❌.

   d) For EVERY incorrect item: the reason I was wrong — what the correct
      option does that mine doesn't, and which judgement pattern or task
      statement it tests. Use the rationale in the key, but write it as
      feedback to me, not as a quotation.

   e) WEAKEST AREAS: the two or three task statements I missed most, with
      the specific domain guide sections to re-read (D1_–D5_ files).

   f) PATTERN ANALYSIS: whether my wrong answers cluster into a
      recognisable habit — for example choosing over-engineered fixes,
      trusting prompt-based enforcement over deterministic enforcement,
      or reaching for a larger context window.

8. Timing: note the start time. Target is 120 minutes for 60 items. Report
   total elapsed time at the end. Do not interrupt me about time unless I
   ask with "STATUS".

Start now with the Scenario 1 preamble and Question 1.
```

---

## Notes before you start

- **Block out 2 hours.** The real exam gives 120 minutes for 60 items — 2 minutes each. Practising under time pressure matters more than practising untimed.
- **Answer every question.** There is no penalty for guessing.
- **Don't look anything up.** The value is in finding out what you actually know.
- **Multiple-response items are all-or-nothing.** Both correct options, no incorrect ones.

## Interpreting your score

| Score | Reading |
|---|---|
| 54+ / 60 (90%+) | Comfortable margin. Focus remaining time on any single weak domain. |
| 48–53 (80–88%) | Likely pass. Drill the two weakest task statements. |
| 42–47 (70–78%) | Borderline. You'd pass on a good day. Re-read your weakest two domain guides in full. |
| Below 42 | Not ready yet. Work through the guide's four preparation exercises hands-on before re-testing. |

Remember the real exam reports a **scaled score 100–1,000 with a 720 cut**, not a percentage. The 70% mapping here is an approximation for practice purposes only.

## After the exam

1. Re-read the domain guide sections the report flags
2. Work the relevant preparation exercise from `00_STUDY_PLAN.md`
3. Re-take Form A after a few days — the session will reshuffle options, so position memory won't help you

## Known limitation of Form A — length-biased distractors

An audit of Form A found a real, measurable flaw: **correct answers run about 32% longer than incorrect ones on average**, and roughly two-thirds of the 60 items (40/60) have a correct answer that's notably longer than its distractors. Shuffling option order (which the launch prompt does) defeats *position*-based pattern matching, but does nothing for *length*-based matching — the correct answer's text is still the longest text, whichever letter it lands under.

Practical implications:

- **A high score on Form A may partly reflect test-taking pattern recognition, not domain knowledge.** Don't treat a strong Form A result as proof you're exam-ready on its own — cross-check against a cold read of the domain guides and the 12 official sample questions in `00_OFFICIAL_EXAM_BLUEPRINT.md` §9, which don't have this bias.
- **The real exam is not guaranteed to have this bias** — Form A's distractors were written by an LLM, not by Anthropic's exam writers, so this is a property of this practice form specifically, not a technique to rely on for the real thing.
- **If you're generating a new form (Form B, C, ...) for this project**, explicitly instruct the generator to write distractors matched in length and specificity to the correct answer, and verify afterward (compare character length of the correct option against the average of the incorrect ones per item — flag anything over ~15% longer).
