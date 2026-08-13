# CCAR-F Study Plan — 10-Day Template

> Built from `00_OFFICIAL_EXAM_BLUEPRINT.md`. All five domain guides are fully sourced as of 2026-08-10.
> The exam tests **architectural judgement under tradeoffs**, not recall. Plan accordingly: more scenario reasoning, less memorisation.
>
> This is written as a 10-day plan. If your timeline is longer or shorter, keep the **relative weighting** (D1 gets the most days, D5 the fewest) and stretch or compress the day-by-day breakdown proportionally.

---

## Before anything else — unblock registration

These can silently cost you the date. Do them **today**, whatever your timeline.

- [ ] **Confirm Claude Partner Network eligibility for your organization.** Pearson VUE states certification is "open to organizations in the Claude Partner Network." If your org isn't enrolled, nothing else matters.
- [ ] **Register with whichever email your organization requires** for Partner Network access (check with your program admin if unsure).
- [ ] **Re-download the exam guide** from the [cert page](https://anthropic-partners.skilljar.com/claude-certified-architect-foundations-certification) and diff against `00_OFFICIAL_EXAM_BLUEPRINT.md`. It's "subject to change without notice" — don't trust a saved link.
- [ ] **Book the slot.** 24-hour cancellation window; inside that you forfeit the fee.
- [ ] **Check your ID name matches registration exactly.** Corrections go to certifications-support@anthropic.com *before* scheduling.
- [ ] If testing online, **run the Pearson OnVUE system test**.

---

## Time allocation by weight

| Domain | Weight | Items (of 60) | Suggested study share |
|---|---|---|---|
| D1 Agentic Architecture & Orchestration | 27% | ~16 | **2.5 days** |
| D3 Claude Code Configuration & Workflows | 20% | 12 | 2 days |
| D4 Prompt Engineering & Structured Output | 20% | 12 | 2 days |
| D2 Tool Design & MCP Integration | 18% | ~11 | 1.5 days |
| D5 Context Management & Reliability | 15% | 9 | 1 day |

D5 is smallest by weight but appears as a **secondary domain in five of the six scenarios** — don't skip it.

---

## Day-by-day

### Days 1–3 — Read and self-test
| Day | Work |
|---|---|
| **1** | `00_OFFICIAL_EXAM_BLUEPRINT.md` end to end. Then **D1**. Do the D1 self-test cold. |
| **2** | **D3** and **D4**. Self-tests cold. |
| **3** | **D2** and **D5**. Self-tests cold. Note every question you got wrong — those are your weak domains. |

### Days 4–6 — Hands-on (the guide's four exercises)
The guide says the exam tests *practical judgement*. These map directly onto the scenarios.

| Day | Exercise |
|---|---|
| **4** | **Ex 1 — Multi-tool agent with escalation.** 3–4 MCP tools including two deliberately similar; agentic loop on `stop_reason`; structured errors with `errorCategory`/`isRetryable`; a hook blocking an over-threshold operation; a multi-concern message. *(D1, D2, D5)* |
| **5** | **Ex 2 — Claude Code team setup.** Project CLAUDE.md; `.claude/rules/` with glob frontmatter; a skill with `context: fork` + `allowed-tools`; `.mcp.json` with env var expansion plus a personal server; plan mode vs direct execution on three task sizes. *(D3, D2)* |
| **6** | **Ex 3 — Extraction pipeline** (nullable fields, validation-retry, few-shot for varied formats, batch of 100 with `custom_id` failure handling, confidence routing) **and Ex 4 — Multi-agent research pipeline** (coordinator with Task in `allowedTools`, parallel Task calls in one response, claim-source mappings, simulated timeout). *(D4, D5, D1, D2)* |

### Days 7–8 — Scenario drilling
Work each of the six scenarios from the blueprint as if it were live. For each, ask yourself:

1. What's the **most likely failure mode** here?
2. What's the **proportionate** fix — and what over-engineered option would look tempting?
3. Where would **deterministic enforcement** beat prompting?

Then re-read the **12 sample questions** and their official explanations. The explanations teach the grading logic more than the answers do.

### Day 9 — Weak domains + discrepancies
- Re-drill whatever the self-tests exposed
- Read `00_SOURCE_REGISTER.md` §Known discrepancies **twice** — 11 places where the guide and the live docs disagree
- Re-verify the volatile facts: CLI flags, SKILL.md frontmatter, MCP scopes

### Day 10 — Light review, then stop
Skim the seven cross-cutting judgement patterns below. Don't cram new material. Confirm logistics.

---

## The seven judgement patterns that decide most items

1. **Deterministic beats probabilistic** when compliance must be guaranteed — hooks and prerequisite gates over prompt instructions *(D1 §1.4, Sample Q1)*
2. **Proportionate response first** — better tool descriptions before few-shot before routing layers before re-architecture *(D2 §2.1, Sample Q2)*
3. **Self-reported confidence and sentiment are unreliable** for escalation *(D5 §5.2, Sample Q3)*
4. **Independent review instances beat self-review** — and beat extended thinking *(D4 §4.6)*
5. **Attention dilutes across many files** — split into focused passes; a bigger context window is *not* the fix *(D1 §1.6, Sample Q12)*
6. **Blame the assignment, not the worker** when all components succeed but output is incomplete *(D1 §1.2, Sample Q7)*
7. **Scope determines sharing** — project = team via git, user = just you *(D3 §3.1, Sample Q4)*

---

## Distractor patterns to recognise

| Pattern | Example from the sample questions |
|---|---|
| **Fabricated mechanism** | `--batch` flag, `CLAUDE_HEADLESS=true`, `.claude/config.json` with a commands array — none exist |
| **Over-engineering** | Training a classifier when prompt optimisation hasn't been tried |
| **Right idea, wrong layer** | A routing classifier for a tool-*ordering* problem |
| **Plausible but off-target** | Sentiment analysis for a case-*complexity* problem |
| **Bigger hammer** | Larger context window for an attention-quality problem |
| **Shifting burden to humans** | "Require developers to split large PRs" |

---

## Exam-day mechanics

- **60 items, 120 minutes** → 2 minutes per item. Scenario stems are long; budget reading time.
- **4 scenarios drawn from the bank of 6** — you've seen all six.
- **Multiple-response items state how many to select.** Read that line.
- **Cut score 720 on a 100–1,000 scale**, criterion-referenced. Percent-correct per domain is reported but **does not** determine pass/fail — so a weak domain hurts only through the total.
- Flag and move on. Nothing is gained by stalling on one item.

> **On the "96%" goal**: the exam doesn't report a percentage. Target "comfortably above the cut in every domain" and spend your remaining time on weak areas rather than perfecting strong ones.

---

## If you don't pass

14-day wait after the first attempt, 30 after the second, 90 after the third; four attempts per rolling 12 months, fee each time. The score report's per-domain percentages tell you exactly where to focus.

---

## File map

| File | Use |
|---|---|
| `00_OFFICIAL_EXAM_BLUEPRINT.md` | Authoritative. Domains, all task statements, 6 scenarios, 12 sample questions, scoring, policies |
| `00_SOURCE_REGISTER.md` | What's verified and the 11 guide-vs-docs discrepancies |
| `00_STUDY_PLAN.md` | This file |
| `../CLAUDE.md` | Project rules for Claude sessions |
| `../domains/D1`–`D5` | Domain guides, every claim sourced |
| `../archive/` (`00_EXAM_STUDY_GUIDE_INDEX.md`, `01_`–`05_` prefixed files) | **Superseded** — banner-marked, written against the wrong blueprint |
