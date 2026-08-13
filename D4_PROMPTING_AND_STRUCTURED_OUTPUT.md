# Domain 4 — Prompt Engineering & Structured Output (20%)

> **Sources** *(all retrieved 2026-08-10)*
> - Official CCAR-F Exam Guide v1.0, July 2026. [PDF](https://everpath-course-content.s3-accelerate.amazonaws.com/instructor%2F6nizmqk8tpzpfjvt6qmmav7rh%2Fpublic%2F1783542750%2FClaude+Certified+Architect+%E2%80%93+Foundations+Exam+Guide.pdf)
> - Prompting best practices — https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices
> - Structured outputs — https://platform.claude.com/docs/en/build-with-claude/structured-outputs
> - Strict tool use — https://platform.claude.com/docs/en/agents-and-tools/tool-use/strict-tool-use
> - Batch processing — https://platform.claude.com/docs/en/build-with-claude/batch-processing
> - Tool use — define tools (`tool_choice` modes) — https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools#forcing-tool-use *(the `tool_choice` breakdown has moved off the `tool-use/overview` page to here — retarget any old citation)*
> - CLI reference (`--json-schema`) — https://code.claude.com/docs/en/cli-reference
>
> **Coverage**: complete. One exam-guide-vs-docs numeric discrepancy found — see 4.2.

Roughly 12 of 60 items.

> **Framing.** This domain is *not* a generic prompting-technique quiz. Every task statement is about **choosing the right intervention for a specific observed failure**. Learn the failure→fix mapping, not the technique list.

---

## 4.1 Explicit criteria over vague instructions

`[Verified: exam guide]`

### The core claim

> General instructions like **"be conservative"** or **"only report high-confidence findings"** fail to improve precision compared to **specific categorical criteria.**

| Bad | Good |
|---|---|
| "Check that comments are accurate" | "Flag comments only when claimed behavior contradicts actual code behavior" |
| "Be conservative" | "Report bugs and security issues; skip minor style and local patterns" |
| "Only high-confidence findings" | Explicit severity criteria **with concrete code examples per level** |

### Why false positives matter disproportionately

> High false positive **categories** undermine confidence in the accurate categories.

One noisy category poisons trust in the whole tool. The guide's remedy is blunt: **temporarily disable high-false-positive categories** to restore developer trust while you improve those prompts.

`[Verified: prompting best practices]` The docs' framing is consistent — *"Be specific about the desired output format and constraints"*, and the **golden rule**: *"Show your prompt to a colleague with minimal context on the task and ask them to follow it. If they'd be confused, Claude will be too."*

**Exam pattern**: when precision is the problem, the answer is **categorical criteria** — never confidence thresholds, never "be more careful" phrasing.

---

## 4.2 Few-shot prompting

`[Verified: exam guide + prompting best practices]`

### When few-shot is the answer

> Few-shot examples are **the most effective technique** for achieving consistently formatted, actionable output **when detailed instructions alone produce inconsistent results.**

Note the precondition. Compare Domain 2 Sample Question 2, where few-shot was the **wrong** answer because the root cause was thin tool descriptions — few-shot there would *"add token overhead without fixing the underlying issue."*

> ⚠️ **Count discrepancy.** The **exam guide** says **2–4 targeted examples** for ambiguous scenarios. The **platform docs** say *"Include 3–5 examples for best results."* These overlap at 3–4. **Answer per the exam guide (2–4)** if a question asks; if options straddle both, prefer 3–4.

### What good examples look like

`[Verified: prompting best practices]`

- **Relevant** — mirror your actual use case closely
- **Diverse** — cover edge cases and vary enough that Claude doesn't pick up unintended patterns
- **Structured** — wrap in `<example>` tags, multiple in `<examples>` tags, so Claude distinguishes them from instructions

You can also ask Claude to evaluate your examples for relevance and diversity, or generate more from an initial set.

### What the exam wants few-shot used for

`[Verified: exam guide]`

- Show **reasoning for why one action was chosen over plausible alternatives** — not just the output
- Demonstrate **ambiguous-case handling** (tool selection for ambiguous requests, branch-level coverage gaps)
- Enable **generalisation to novel patterns**, not just matching pre-specified cases
- **Reduce hallucination in extraction** — informal measurements, varied document structures
- Demonstrate output format (location, issue, severity, suggested fix)
- Distinguish acceptable code patterns from genuine issues, cutting false positives **while still generalising**
- Handle varied document structures — inline citations vs bibliographies, methodology sections vs embedded details
- Fix empty/null extraction of required fields

---

## 4.3 Structured output via tool use and JSON schemas

`[Verified: exam guide + structured outputs + strict tool use]`

### The primary claim

> **`tool_use` with JSON schemas is the most reliable approach for guaranteed schema-compliant structured output, eliminating JSON syntax errors.**

`[Verified: strict tool use doc]` The mechanism is **grammar-constrained sampling** — the model's token sampling is constrained to schema-valid outputs. Enable with `"strict": true` as a top-level property alongside `name`, `description`, `input_schema`:

```python
tools=[{
    "name": "extract_invoice",
    "description": "Extract structured fields from an invoice document.",
    "strict": True,
    "input_schema": {
        "type": "object",
        "properties": {
            "vendor": {"type": "string"},
            "total":  {"type": "number"},
            "currency": {"type": "string", "enum": ["USD", "EUR", "GBP", "other"]},
            "po_number": {"type": ["string", "null"]},
        },
        "required": ["vendor", "total", "currency"],
        "additionalProperties": False,
    },
}]
```

**Guarantees**: tool `input` strictly follows `input_schema`, and tool `name` is always valid.

The docs' motivating example: a booking system needing `passengers: int`. Without strict mode Claude might send `"two"` or `"2"`; with `strict: true` it's always `2`.

### The limit that gets tested

> Strict JSON schemas via tool use **eliminate syntax errors but do NOT prevent semantic errors** — line items that don't sum to the total, values in the wrong fields.

**Syntax is guaranteed; meaning is not.** This sets up 4.4's validation loops.

### `tool_choice` for extraction

`[Verified: exam guide + tool use overview]`

| Value | Extraction use |
|---|---|
| `"auto"` | Model **may return text instead of calling a tool** — insufficient when you require structured output |
| `"any"` | Must call a tool but chooses which — **use when multiple extraction schemas exist and the document type is unknown** |
| `{"type": "tool", "name": "extract_metadata"}` | Force a **specific** extraction to run before enrichment steps |

### Schema design rules

| Rule | Reason |
|---|---|
| Make fields **optional / nullable** when source docs may not contain the info | **Prevents the model fabricating values to satisfy required fields** |
| Enum + `"other"` + detail string | Extensible categorisation |
| Add `"unclear"` enum values | Handles ambiguous cases explicitly |
| Include **format normalisation rules in the prompt** alongside the strict schema | Schema alone can't handle inconsistent source formatting |

**The nullable-fields point is high-yield.** A required field on absent data is an invitation to hallucinate.

### Two features, one pipeline

`[Verified: structured outputs doc]`

| Feature | Controls | Parameter |
|---|---|---|
| **JSON outputs** | Claude's **response format** — what Claude says | `output_config.format` with `type: "json_schema"` |
| **Strict tool use** | **Tool parameters** — how Claude calls your functions | `strict: true` on the tool |

They're independent and **combinable in one request**. The exam frames structured output through **tool use**, so lead with that.

### Constraints worth knowing

`[Verified: structured outputs doc]`

- **Complexity limits**: 20 strict tools per request · 24 optional parameters total · 16 union-typed parameters. Exceeding these → 400 *"Schema is too complex for compilation."* Compilation timeout 180s
- **Property ordering**: required properties are emitted first, then optional, each in schema order. Mark all as required if order matters
- **Enum casing is not guaranteed** — compare case-insensitively; avoid enums differing only in capitalisation
- **Output may not match the schema** when `stop_reason` is `"refusal"` or `"max_tokens"`
- **Grammar caching**: compiled grammars cached 24h from last use. Invalidated by schema-structure changes or a change to the tool set — but **not** by editing only `name` or `description`
- **Incompatible with**: citations (400 error), message prefilling
- **Compatible with**: batch processing, token counting, streaming
- Schemas are cached separately from message content → **never put PHI in schema property names, enum values, const values, or regex patterns**

### The CI path

`[Verified: CLI reference]` For Claude Code in a pipeline, `--json-schema` produces validated JSON after the agent completes — **print mode only**, and it **errors on an invalid schema** (v2.1.205+). See D3 §3.6.

---

## 4.4 Validation, retry, and feedback loops

`[Verified: exam guide]`

### Retry with error feedback

The follow-up request should include:

1. The original document
2. The failed extraction
3. **The specific validation errors**

### The limit of retry — heavily tested

> Retries are **ineffective when the required information is simply absent from the source document**, as opposed to format or structural errors.

| Retry helps | Retry doesn't help |
|---|---|
| Format mismatches | Information exists only in an external document not provided |
| Structural output errors | Data genuinely absent from the source |

Recognising which situation you're in is the skill being assessed.

### Self-correction schema design

Patterns the guide names explicitly:

| Pattern | Purpose |
|---|---|
| Extract **`calculated_total`** alongside **`stated_total`** | Flag arithmetic discrepancies |
| **`conflict_detected`** boolean | Mark inconsistent source data |
| **`detected_pattern`** field on findings | Analyse *which code constructs* trigger findings, enabling systematic study of false-positive dismissals |

### Error type distinction

**Semantic validation errors** (values don't sum, wrong field placement) vs **schema syntax errors** (eliminated by tool use). Only the former need validation loops.

`[Verified: prompting best practices]` The docs' related pattern: **self-correction chaining** — generate a draft → review against criteria → refine based on the review, each as a separate API call so you can log, evaluate, or branch.

---

## 4.5 Batch processing strategy

`[Verified: exam guide + batch processing doc]`

### The facts

| Property | Value |
|---|---|
| Cost | **50% savings** |
| Window | **Up to 24 hours** |
| Latency SLA | **None guaranteed** |
| Correlation | **`custom_id`** |
| Live synchronous back-and-forth in one request | **Not supported** — each turn is a separate submission |

`[Verified: batch doc]` Additional limits: 100,000 requests or 256 MB per batch, whichever first · results available 29 days · `stream: true` and `max_tokens: 0` rejected · **results may not match input order — always match on `custom_id`** · most batches complete in under 1 hour but that is not a guarantee.

Note: the batch API **does** support tool use, including server tools, and pre-built multi-turn conversation histories — the batch worker runs the same server-side agentic loop as the synchronous Messages API, and even runs more iterations per turn before returning `pause_turn`. What's actually unsupported is a *live*, interactive back-and-forth within a single batch call — not tool use or multi-turn content in general.

### The appropriateness test

| Appropriate | Inappropriate |
|---|---|
| Non-blocking, latency-tolerant | **Blocking workflows** |
| Overnight reports, weekly audits, nightly test generation | **Pre-merge checks** |

Sample Question 11: a manager proposes moving both a blocking pre-merge check and an overnight technical-debt report to batch. Answer: **batch the report only**. Relying on batches "often" finishing fast *"isn't acceptable for blocking workflows."* Result ordering is not a valid objection — `custom_id` handles it.

### SLA arithmetic

`[Verified: exam guide]` The guide's example: **"4-hour windows to guarantee 30-hour SLA with 24-hour batch processing."**

`[Inferred]` The arithmetic: a document arriving just after a submission waits up to 4 hours for the next batch, then up to 24 hours to process — **28 hours worst case**, inside the 30-hour SLA with margin. Expect item variants that change one of the three numbers.

### Failure handling

- Resubmit **only failed documents**, identified by `custom_id`
- Apply modifications on resubmission — e.g. **chunking documents that exceeded context limits**
- **Refine prompts on a sample set before batch-processing large volumes** to maximise first-pass success and cut resubmission cost

---

## 4.6 Multi-instance and multi-pass review

`[Verified: exam guide]`

### Self-review limitation

> A model **retains reasoning context from generation**, making it less likely to question its own decisions in the same session.

> **Independent review instances** (without prior reasoning context) are **more effective at catching subtle issues than self-review instructions or extended thinking.**

Note the explicit ranking: a fresh instance beats "review your own work" **and** beats extended thinking. Neither substitutes.

Ties to D3 §3.6 (session context isolation in CI).

### Multi-pass review

1. **Per-file local analysis passes** — consistent depth, catches local issues
2. **A separate cross-file integration pass** — data flow across files

Avoids **attention dilution** and **contradictory findings** (flagging a pattern in one file while approving identical code elsewhere in the same PR).

See D1 §1.6 and Sample Question 12 — and remember a **larger context window is the wrong answer**.

### Confidence in review routing

Run verification passes where the model **self-reports confidence alongside each finding** to enable calibrated review routing.

> ⚠️ **Looks contradictory but isn't.** D5 §5.2 says self-reported confidence is unreliable as an **escalation trigger** for case complexity. Here it routes **review attention** across a large volume of findings, and D5 §5.5 requires field-level confidence to be **calibrated against labeled validation sets**. Raw confidence as an escalation trigger: bad. Calibrated confidence as a routing signal: fine.

---

## Supporting technique reference

`[Verified: prompting best practices]` — general craft the guide assumes but doesn't test directly.

### Long-context prompting (20k+ tokens)

- **Put longform data at the top**, above your query, instructions, and examples
- *"Queries at the end can improve response quality by up to 30 percent in tests, especially with complex, multidocument inputs"*
- Wrap each document in `<document>` tags with `<document_content>` and `<source>` subtags
- **Ground responses in quotes**: ask Claude to quote relevant parts first, so it focuses on relevant content and ignores the rest

*Connects to D5 §5.1 — "lost in the middle" and putting key findings at the beginning.*

### XML structuring

Wrap each content type in its own tag (`<instructions>`, `<context>`, `<input>`). Use consistent, descriptive names. Nest when there's a natural hierarchy.

### Grounding against hallucination

The docs give a sample prompt worth recognising:

```
<investigate_before_answering>
Never speculate about code you have not opened. If the user references a specific file,
you MUST read the file before answering. … Never make any claims about code
before investigating unless you are certain of the correct answer.
</investigate_before_answering>
```

### Prompt chaining today

> *"With adaptive thinking and subagent orchestration, Claude handles most multistep reasoning internally. Explicit prompt chaining is still useful when you need to **inspect intermediate outputs or enforce a specific pipeline structure**."*

That's the modern justification for D1 §1.6's "fixed sequential pipeline" pattern.

---

## Cross-cutting judgement patterns

1. **Categorical criteria beat confidence language** for precision
2. **Few-shot when instructions have already failed** — not as a first resort over a description/root-cause fix
3. **Nullable fields prevent fabrication**
4. **Schemas guarantee syntax, never semantics**
5. **Retry fixes format, not absence**
6. **Batch = latency-tolerant only**; `custom_id` solves ordering
7. **Independent instance > self-review > extended thinking**
8. **Long inputs go first; the query goes last**

---

## Quick self-test

1. Review tool has too many false positives. You've tried "be conservative." Next? *(Specific categorical criteria defining what to report vs skip.)*
2. Detailed instructions still give inconsistent output format. Fix? *(Few-shot — 2–4 targeted examples per the guide.)*
3. Extraction returns fabricated values for fields absent from the source. Schema fix? *(Make those fields optional/nullable.)*
4. Strict tool use is on and output is valid JSON, but line items don't sum to the total. What failed? *(Nothing — schemas guarantee syntax, not semantics. Add a validation loop with `calculated_total` vs `stated_total`.)*
5. Document type is unknown and you have several extraction schemas. `tool_choice`? *(`"any"`.)*
6. Validation fails because the value only exists in a document you didn't supply. Retry? *(No — retry can't recover absent information.)*
7. Blocking pre-merge check, and an overnight debt report. Which goes to batch? *(The report only.)*
8. Batch results come back out of order. Problem? *(No — correlate on `custom_id`.)*
9. Best way to catch subtle bugs in code Claude just generated? *(A second, independent instance — not self-review, not extended thinking.)*
10. Where does a 30k-token document go relative to your question? *(Document first, query last.)*
