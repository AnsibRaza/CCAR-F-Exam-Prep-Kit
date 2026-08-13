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

# Context Management & Prompt Caching - CCA-F Exam Reference

## Context Windows

### Context Window Basics
The context window is the model's "working memory" - all text it can reference:
- Includes system prompt + all messages + tool definitions
- Model's response also counts toward window
- Larger window = more complex tasks possible
- But accuracy degrades with more context (context rot)

### Context Window Sizes by Model
- **1M tokens**: Claude Fable 5, Opus 5, Sonnet 5, Opus 4.8+
- **200k tokens**: Claude Haiku 4.5, Opus 4.5 and earlier

### Context Composition
Example (1M token window for Opus 5):
- System prompt: ~100 tokens
- Conversation history: N tokens
- Current user message: M tokens
- Tool definitions: T tokens
- Response generation: up to 128k tokens max
- **Constraint**: Total must fit in 1M

### Context Awareness
Some models track remaining budget:
- Claude Sonnet 5, Sonnet 4.6, Sonnet 4.5, Haiku 4.5
- API injects `<budget:token_budget>200000</budget:token_budget>`
- Updates shown after each tool call
- Models manage remaining space intelligently

## Prompt Caching

### Purpose
- Reduce costs on repeated prompts
- Lower latency on cached content
- Efficient for long documents used repeatedly

### How It Works
1. Mark content for caching with `cache_control`
2. First request: cache written, regular pricing
3. Subsequent requests: cache read at 10% of base input price
4. Cache valid for 5 minutes (default) or 1 hour (premium)

### Cache Write Pricing
- 5-minute cache: 1.25x base input price
- 1-hour cache: 2x base input price

### Cache Read Pricing
- 10% of base input price (for cached tokens only)

### Example Pricing (Claude Opus 5)
- Base input: $5/MTok
- Cache write: $6.25/MTok
- Cache read: $0.50/MTok

## Automatic vs. Explicit Caching

### Automatic Caching
```json
{
  "cache_control": {"type": "ephemeral"},
  "system": "Your system prompt...",
  "messages": [...]
}
```
- Simplest approach
- Caches last block automatically
- Cache point moves forward in multi-turn
- Recommended for most use cases

### Explicit Block-Level Caching
```json
{
  "system": [{
    "type": "text",
    "text": "Your system prompt...",
    "cache_control": {"type": "ephemeral"}
  }],
  "messages": [...]
}
```
- Fine-grained control
- Can cache different sections separately
- Up to 4 cache breakpoints per request
- Useful for different change frequencies

## Cache Lifetime and Behavior

### Default 5-Minute TTL
- Cache entry is valid for 5 minutes from write
- **NOT absolute time** - based on inactivity
- Refreshed each time cached content is accessed
- Free refresh within TTL

### 1-Hour TTL
```json
{
  "cache_control": {"type": "ephemeral", "ttl": "1h"}
}
```
- Costs 2x base input price
- Longer validity for less frequent access
- Good for off-peak requests

### Important: Cache Refresh Behavior
If cache expires **after 5 minutes without access**:
- Cache evicted from system
- Must write new cache entry
- Costs incurred again

**Example**:
- Request 1: 0 min, writes cache
- Request 2: 2 min, reads cache ✓
- Request 3: 6 min, no cache (expired)
- Request 4: 7 min, starts fresh write

## What Gets Cached

### Cacheable Content
- Tool definitions (tools array)
- System messages (system field)
- Text in messages
- Images and documents
- Tool use blocks and results

### NOT Cacheable
- Thinking blocks cannot be directly cached
- (But thinking in previous turns gets cached with surrounding content)
- Empty text blocks
- Certain sub-content blocks

## Cache Invalidation

Content changes invalidate cache at that level and below:

| Change | Cache Effect |
|--------|--------------|
| Tool definitions | Entire cache invalidated |
| System messages | System + message caches invalidated |
| Images | Message cache invalidated |
| Tool choice | Message cache invalidated |
| Messages content | Message cache only |
| Effort setting | System + message caches |

### Important for Exams
- Changing `tool_choice` invalidates message cache
- Adding/removing images invalidates message cache
- Thinking configuration affects cache validity

## Multi-Turn Conversation Caching

### Cache Breakpoint Movement
Request 1:
- Input: System + Msg1 + Msg2 ← cache
- Cache written

Request 2:
- Input: System + Msg1 + Msg2 (from cache) + Response1 + Msg3 ← cache
- Msg1+Msg2 read from cache
- Response1+Msg3 written to new cache entry

Request 3:
- Input: Previous + Response2 + Msg4 ← cache
- Previous content read from cache
- Response2+Msg4 written to cache

### Lookback Window
- System checks past 20 blocks for existing cache entries
- Automatically finds longest cached prefix
- No manual management needed with automatic caching

## Cache Pre-Warming

Pre-load cache before users arrive:
```json
{
  "max_tokens": 0,
  "system": [{"type": "text", "text": "...", "cache_control": {...}}],
  "messages": [{"role": "user", "content": "warmup"}]
}
```
- `max_tokens: 0` writes cache without generating output
- Cache ready for immediate user requests
- Eliminates first-request latency penalty

## Context Compaction (Beta)

### Server-Side Compaction
- Summarizes earlier conversation, preserving it beyond the context window
- **Not automatic** — must be explicitly configured via `context_management.edits` with `compact_20260112` plus the `anthropic-beta: compact-2026-01-12` header; default token trigger is 150,000 (minimum configurable is 50,000)
- **Not the same feature as Claude Code's `/compact` slash command** (that's a separate, client-side mechanism covered under D5 TS 5.4) — don't conflate the two
- See `../domains/D5_CONTEXT_AND_RELIABILITY.md` for the fully-sourced version of this section

## Context Editing

Remove specific content from context:
- Clear old tool results in workflows
- Clear thinking blocks when needed
- Manage conversation length explicitly
- Selective cleanup without full reset

## Token Counting

> ⚠️ **Out of scope** — "token counting algorithms or tokenization specifics" is explicitly excluded per `../reference/00_OFFICIAL_EXAM_BLUEPRINT.md` §7. Kept below for background only; do not study for the exam.

### Purpose
- Estimate tokens before sending
- Verify cache will be effective
- Manage rate limits
- Plan cost

### API Endpoint
```python
response = client.messages.count_tokens(
    model="claude-opus-5",
    system="...",
    messages=[...],
    tools=[...]
)
print(response.input_tokens)
```

### Important
- Estimates only (can differ slightly)
- System-added tokens not billed to you
- Includes cached content in count (for planning)

## Best Practices

### For Caching
1. Cache static content (system, documents, tools)
2. Keep dynamic content (user input) uncached
3. Use automatic caching for multi-turn
4. Use explicit breakpoints for different change frequencies
5. Monitor cache hits in usage metrics

### For Context Management
1. Use compaction for long conversations
2. Remove unnecessary history
3. Prefer cached prefixes for repeated contexts
4. Use long documents early in prompt
5. Track token usage in responses

## Exam Tips
- Cache TTL is based on **inactivity**, not absolute time
- Accessing cache refreshes it for free
- 5-min cache good for frequent access, 1h for sporadic
- Cache invalidation is hierarchical (tool → system → message)
- Automatic caching recommended for most cases
- Know token costs of caching (write vs. read pricing)
- Context rot is real - more context = lower accuracy sometimes
- Token counting is free but rate-limited
