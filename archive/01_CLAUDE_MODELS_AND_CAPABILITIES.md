> # ⚠️ SUPERSEDED — DO NOT STUDY AS-IS
>
> This file was written against an **incorrect** understanding of the exam blueprint,
> before the official CCAR-F Exam Guide was retrieved on 2026-08-10.
>
> - The exam code is **CCAR-F**, not CCA-F.
> - The real domains are: Agentic Architecture & Orchestration (27%), Tool Design & MCP
>   Integration (18%), Claude Code Configuration & Workflows (20%), Prompt Engineering &
>   Structured Output (20%), Context Management & Reliability (15%).
> - Parts of this file cover topics that are **explicitly out of scope** for the exam.
> - Parts of this file are **unsourced recall**, not verified documentation.
>
> **Use instead**: `../reference/00_OFFICIAL_EXAM_BLUEPRINT.md` and the `../domains/D1_`–`D5_` domain guides.
> See `../reference/00_SOURCE_REGISTER.md` for the per-file verdict.

---

# Claude Models and Capabilities - CCA-F Exam Reference

## Overview
This document covers Claude's model family, their capabilities, and key features for the Claude Certified Architect (CCA-F) examination.

## Claude Model Family

### Current Models (2026)

#### Claude Fable 5 (claude-fable-5)
- **Tier**: Most capable/next-generation
- **Context Window**: 1M tokens
- **Max Output**: 128k tokens
- **Capabilities**: 
  - Adaptive thinking (always on)
  - Highest reasoning capability
  - Best for long-horizon agentic work
  - No extended thinking
- **Pricing**: $10/input MTok, $50/output MTok
- **Latency**: Slower
- **Use Cases**: Most demanding reasoning tasks

#### Claude Opus 5 (claude-opus-5)
- **Tier**: Advanced/Complex work
- **Context Window**: 1M tokens
- **Max Output**: 128k tokens
- **Capabilities**:
  - Adaptive thinking available
  - Complex analysis, coding, creative tasks
  - Extended reasoning capability
- **Pricing**: $5/input MTok, $25/output MTok
- **Latency**: Moderate
- **Use Cases**: Enterprise, complex agentic coding
- **Knowledge Cutoff**: May 2026

#### Claude Sonnet 5 (claude-sonnet-5)
- **Tier**: Best balance (default recommendation)
- **Context Window**: 1M tokens
- **Max Output**: 128k tokens
- **Capabilities**:
  - Adaptive thinking available
  - Fastest among high-capability models
  - No extended thinking
- **Pricing**: $2/input MTok, $10/output MTok
- **Latency**: Fast
- **Use Cases**: Most production workloads
- **Knowledge Cutoff**: January 2026

#### Claude Haiku 4.5 (claude-haiku-4-5-20251001)
- **Tier**: Fastest/Most efficient
- **Context Window**: 200k tokens
- **Max Output**: 64k tokens
- **Capabilities**:
  - Extended thinking available (budget_tokens)
  - No adaptive thinking
  - Lightning-fast responses
- **Pricing**: $1/input MTok, $5/output MTok
- **Latency**: Fastest
- **Use Cases**: High-volume, latency-sensitive applications

#### Claude Mythos 5 (claude-mythos-5)
- Launched alongside Fable 5; a separate invitation-only "Mythos Preview" variant also exists
- **[Needs verification]**: tier, context window, pricing, and capability details not independently confirmed in this pass — re-check against https://platform.claude.com/docs/en/about-claude/models/overview before relying on specifics

### Model Versioning
- Modern Claude models use dateless IDs (e.g., `claude-opus-5`)
- These are pinned snapshots, not evergreen versions
- Always explicit about which version you're using
- Model deprecation follows Anthropic's announced schedule

## Key Capabilities

### Vision/Multimodal
- All current models support image input and analysis
- Supports JPEG, PNG, GIF, WebP formats
- Maximum image dimensions: 8000x8000 px
- Image limits:
  - 600 per request (1M context models)
  - 100 per request (200k context models)
- Resolution tiers affect token cost (28×28 visual tokens per patch)

### Extended Thinking (Reasoning)
- Available on **Haiku 4.5 only**, via `budget_tokens`
- Fable 5, Opus 5, and Sonnet 5 do **not** have extended thinking — they use adaptive thinking instead (see below)
- Use for complex problem-solving
- Thinking tokens count as output tokens

### Adaptive Thinking
- On by default for:
  - Claude Fable 5
  - Claude Opus 5
  - Claude Sonnet 5
  - Claude Opus 4.8 and later
- Automatic/always-on for the models listed above — not a request-time flag
- `thinking.type: "enabled"` is the **extended thinking** toggle (Haiku 4.5 only), not the adaptive-thinking switch — don't conflate the two
- Claude automatically allocates thinking budget
- More efficient than extended thinking

### Tool Use
- All current models support tool definitions
- Strict tool use (schema validation) available
- Parallel tool use supported
- Server tools: web_search, web_fetch, code_execution, advisor, tool_search, memory, bash, text_editor, computer_use
- Token costs for tools detailed in pricing table

### Structured Outputs
- JSON schema enforcement
- All current models supported
- Reduces parsing errors and schema violations
- Compatible with batch processing and streaming

### Context Windows & Long Documents
- 1M tokens: Fable 5, Opus 5, Sonnet 5
- 200k tokens: Haiku 4.5
- Context awareness injected on compatible models
- Streaming large outputs may be required for efficiency

## Performance Characteristics

### Latency
- Fastest: Haiku 4.5
- Fast: Sonnet 5
- Moderate: Opus 5
- Slower: Fable 5

### Intelligence Spectrum
- Most capable: Fable 5 → Opus 5 → Sonnet 5 → Haiku 4.5
- Cost-performance trade-off important for architecture decisions

### Knowledge Cutoff
- Fable 5 & Sonnet 5: January 2026
- Opus 5: May 2026
- Haiku 4.5: February 2025
- Always use web search for current information

## Model Selection Decision Tree

1. **Need maximum reasoning?** → Fable 5
2. **Enterprise/complex coding?** → Opus 5
3. **Standard production workload?** → Sonnet 5
4. **High-volume, latency-critical?** → Haiku 4.5

## Exam Tips
- Know the context window sizes of each model
- Understand pricing differences for cost optimization
- Be able to match use cases to appropriate models
- Understand thinking capabilities (what's available on which model)
- Remember token cutoffs for knowledge recency considerations
