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

# Claude Certified Architect - Foundations (CCA-F) Exam Study Guide

## Overview
This comprehensive study guide covers all major domains tested in the CCA-F certification exam. The materials are organized by topic for efficient exam preparation.

## Exam Domains & Topics Covered

### 1. Claude Models and Capabilities (`01_CLAUDE_MODELS_AND_CAPABILITIES.md`)
**Key Areas:**
- Claude model family overview (Fable 5, Opus 5, Sonnet 5, Haiku 4.5)
- Context window sizes and capabilities
- Model-specific performance characteristics
- Pricing and cost optimization
- Knowledge cutoffs and training data
- Extended thinking vs. adaptive thinking
- When to choose which model
- Vision and multimodal capabilities
- Tool use support across models

**Exam Focus:**
- Know context window size for each model
- Understand pricing differences
- Able to match use cases to appropriate models
- Model selection decision criteria
- What thinking modes are available per model

---

### 2. Prompt Engineering (`02_PROMPT_ENGINEERING_FUNDAMENTALS.md`)
**Key Areas:**
- Core prompting principles and best practices
- Clarity, specificity, and structured instructions
- Role prompting and persona definition
- Few-shot examples (2-20+ examples)
- XML structuring for complex prompts
- Encouragement for step-by-step reasoning
- Prompt chaining and decomposition
- Long-context prompting strategies
- Model-specific prompting techniques
- Testing and evaluation of prompts
- When prompting is/isn't the solution

**Exam Focus:**
- Best practices for different models
- Understanding when to use which technique
- Trade-offs between approaches
- How to structure prompts for clarity
- Iterative improvement strategies
- Avoiding common mistakes

---

### 3. Tool Use & Agentic Workflows (`03_TOOL_USE_AND_AGENTS.md`)
**Key Areas:**
- Tool definition structure and schema
- Client tools vs. server tools
- Tool use loop and agentic patterns
- Parallel tool calling
- Strict tool use and schema validation
- When Claude uses tools (auto vs. forced)
- Anthropic-provided tools (web search, code execution, bash, memory, etc.)
- Orchestrating multi-turn agent workflows
- Tool context management and token costs
- Error handling in tool use
- Integration with other features (streaming, caching, batch)

**Exam Focus:**
- Difference between client and server tools
- How tool loop works (turns)
- When to force vs. allow tool use
- Schema design for tools
- Understanding token costs of tools
- Best practices for tool orchestration
- Troubleshooting tool use issues

---

### 4. Context Management & Prompt Caching (`04_CONTEXT_MANAGEMENT_AND_CACHING.md`)
**Key Areas:**
- Context window concept and limits
- Context composition and tracking
- Progressive token accumulation
- Context rot and accuracy degradation
- Context awareness in compatible models
- Prompt caching fundamentals
- Automatic vs. explicit cache breakpoints
- Cache lifecycle (5-min vs. 1-hour TTL)
- Cache write/read/refresh pricing
- Cache invalidation rules
- Multi-turn caching strategies
- Cache pre-warming
- Server-side compaction
- Token counting API
- Context editing and selective cleanup

**Exam Focus:**
- Cache TTL is **inactivity-based**, not absolute time
- Automatic caching recommended for most cases
- Cache pricing: write (1.25x), read (10%)
- Cache invalidation hierarchy
- When to use 5-min vs. 1-hour cache
- Multi-turn cache breakpoint movement
- Token counting for cost planning
- Context window overflow behavior per model

---

### 5. API Fundamentals (`05_API_FUNDAMENTALS.md`)
**Key Areas:**
- Messages API structure and parameters
- Required vs. optional parameters
- Message and response objects
- Stop reasons and interpretation
- Streaming: benefits, event types, deltas
- Batch Processing API (asynchronous, volume processing)
- Batch lifecycle and monitoring
- Batch cost savings (50% discount)
- Batch limitations and constraints
- Vision/image support and token costs
- Files API for document handling
- Error handling and retry strategies
- Rate limits by tier
- Pricing structure and cost calculation

**Exam Focus:**
- Required parameters for Messages API
- Stop reason interpretation
- When to use streaming vs. non-streaming
- Batch processing for large volumes
- 50% discount applies to batches
- Image token calculation
- Rate limits are per-tier and separate
- Error types and appropriate responses

---

## Quick Reference: Key Exam Topics

### Model Selection Flowchart
1. Need maximum reasoning? → **Fable 5**
2. Complex enterprise/coding? → **Opus 5**
3. Standard production? → **Sonnet 5** (recommended default)
4. High-volume, latency-critical? → **Haiku 4.5**

### Context Windows
- **1M tokens**: Fable 5, Opus 5, Sonnet 5
- **200k tokens**: Haiku 4.5

### Prompt Caching Economics
- **Cost**: Cache write 1.25x (5m) / 2x (1h), read 10%
- **TTL**: 5 min default (inactivity), 1 hour optional
- **Use Case**: Repeated prompts, large documents, multi-turn conversations

### Tool Use Architecture
- **Client tools**: You execute (bash, text_editor, memory, computer_use, custom)
- **Server tools**: Anthropic executes (web_search, web_fetch, code_execution, advisor, tool_search, MCP)
- **Loop**: User message → Tool call → Tool result → Response/next call

### API Features
- **Streaming**: Incremental response, lower latency perception
- **Batching**: 50% discount, async, up to 100k requests or 256MB
- **Caching**: Cost savings on repeated content
- **Vision**: Image tokens = ceil(width/28) × ceil(height/28)

---

## Study Strategies

### For Understanding Concepts
1. Start with models overview
2. Move to prompt engineering basics
3. Learn tool use patterns
4. Study context management
5. Explore API details

### For Practical Application
1. Review decision trees (when to use what)
2. Study examples in each guide
3. Understand trade-offs
4. Practice mentally architecting solutions

### For Exam Preparation
1. Review "Exam Tips" sections in each guide
2. Focus on decision criteria
3. Understand pricing implications
4. Know limitations and constraints
5. Study error handling approaches

---

## Key Concepts to Master

### Token Economics
- Input vs. output pricing
- Model-specific token costs
- Batch discount (50%)
- Cache write/read costs
- Vision/image tokens
- Tool definition tokens

### Performance Optimization
- Model selection for speed/capability trade-off
- Streaming for perceived latency
- Batch for throughput
- Caching for cost/latency
- Context management for accuracy

### Architecture Patterns
- Agentic loops with tools
- Multi-turn conversations
- Long-document handling
- Streaming for real-time
- Batch for bulk processing

### Error Handling
- Retry strategies
- Rate limit management
- Graceful degradation
- Monitoring and logging
- User communication

---

## Critical Exam Reminders

✅ **Cache TTL resets on access** - It's inactivity-based, not absolute
✅ **Automatic caching is recommended** - Handles multi-turn efficiently
✅ **50% batch discount applies always** - Stacks with caching
✅ **Know model context windows** - Critical for architecture decisions
✅ **Streaming ≠ Batch** - Different use cases
✅ **Tool use is iterative** - Multiple turns in conversation
✅ **Server tools run on Anthropic infrastructure** - Client tools run on your side
✅ **Stop reasons are important** - Indicate why response ended

---

## Files in This Study Guide

1. `00_EXAM_STUDY_GUIDE_INDEX.md` - This file (master index)
2. `01_CLAUDE_MODELS_AND_CAPABILITIES.md` - Model selection, capabilities, pricing
3. `02_PROMPT_ENGINEERING_FUNDAMENTALS.md` - Prompt techniques, best practices
4. `03_TOOL_USE_AND_AGENTS.md` - Tool definitions, agentic workflows
5. `04_CONTEXT_MANAGEMENT_AND_CACHING.md` - Caching, context windows, token counting
6. `05_API_FUNDAMENTALS.md` - Messages, Batch, Streaming, Vision APIs

---

## Additional Resources

### Official Documentation
- https://docs.claude.com - Complete official API docs
- https://platform.claude.com/docs - Platform documentation
- https://support.claude.com - Support documentation

### Learning Resources
- Claude Cookbook - Code examples and patterns
- Interactive tutorials - GitHub prompt engineering tutorial
- Official SDKs - Python, TypeScript, and other languages

### Exam Preparation
- Review all "Exam Tips" sections
- Understand decision trees
- Know pricing and cost optimization
- Study error handling patterns
- Practice architectural decisions

---

## Version Information
- **Study Guide Created**: 2026-08-10
- **Claude Documentation Version**: Current (August 2026)
- **Exam Focus**: CCA-F (Claude Certified Architect - Foundations)
- **Valid for Models**: Fable 5, Opus 5, Sonnet 5, Haiku 4.5, and earlier active models

---

**Good luck with your CCA-F certification exam!**
