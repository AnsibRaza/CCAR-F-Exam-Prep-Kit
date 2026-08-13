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

# Claude API Fundamentals - CCA-F Exam Reference

## Messages API Basics

### Creating a Message
Core structure:
```python
response = client.messages.create(
    model="claude-opus-5",
    max_tokens=1024,
    system="You are a helpful assistant",
    messages=[
        {"role": "user", "content": "Hello"}
    ]
)
```

### Required Parameters
- `model`: Model ID (e.g., "claude-opus-5")
- `max_tokens`: Maximum output tokens (min 1, max 128k for most models)
- `messages`: List of message objects

### Optional Parameters
- `system`: System prompt/instructions
- `tools`: Tool definitions array
- `tool_choice`: Control whether/which tools Claude uses
- `thinking`: Enable thinking/reasoning
- `temperature`: 0 (deterministic) to 1 (random)
- `top_p`: Nucleus sampling parameter
- `top_k`: Top-k sampling
- `stream`: Enable streaming responses

## Message Structure

### Message Object
```json
{
  "role": "user|assistant",
  "content": "text" | [content blocks]
}
```

### Content Types
- **Text**: `{"type": "text", "text": "..."}`
- **Image**: `{"type": "image", "source": {...}}`
- **Document/PDF**: `{"type": "document", "source": {...}}`
- **Tool Use**: `{"type": "tool_use", "id": "...", "name": "...", "input": {...}}`
- **Tool Result**: `{"type": "tool_result", "tool_use_id": "...", "content": "..."}`
- **Thinking**: `{"type": "thinking", "thinking": "..."}`

## Response Object

### Message Response
```json
{
  "id": "msg_...",
  "type": "message",
  "role": "assistant",
  "content": [...],
  "model": "claude-opus-5",
  "stop_reason": "end_turn|tool_use|max_tokens|...",
  "stop_sequence": null,
  "usage": {
    "input_tokens": N,
    "output_tokens": M,
    "cache_creation_input_tokens": 0,
    "cache_read_input_tokens": 0
  }
}
```

### Stop Reasons
- `"end_turn"`: Natural completion
- `"tool_use"`: Claude called a tool
- `"max_tokens"`: Hit max_tokens limit
- `"stop_sequence"`: Hit specified stop sequence
- `"model_context_window_exceeded"`: Exceeded context window
- `"pause_turn"`: Server-tool agentic loop hit its iteration limit for the turn — resume by sending another request
- `"refusal"`: Model declined to continue for safety reasons

Both `pause_turn` and `refusal` are in-scope (Domain 1 agentic loops / Domain 5 reliability) — this list was previously missing them.

## Streaming

### Enabling Streaming
```python
with client.messages.stream(...) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)
```

### Event Types
1. `message_start`: Initial message object
2. `content_block_start`: Beginning of content block
3. `content_block_delta`: Text/input JSON increment
4. `content_block_stop`: End of content block
5. `message_delta`: Updates to message metadata
6. `message_stop`: Final event
7. `ping`: Keep-alive events

### Benefits
- Immediate feedback to users
- Lower perceived latency
- Reduced memory for large outputs
- Better UX for real-time applications

### Delta Types
- `text_delta`: Text increments
- `input_json_delta`: Partial JSON for tool use
- `thinking_delta`: Thinking process chunks
- `signature_delta`: Cryptographic signing

## Batch Processing API

### When to Use Batches
- Large volume processing
- Don't need immediate results (≤1 hour)
- Want 50% cost reduction
- Processing can be asynchronous

### Batch Request Structure
```python
requests = [
    Request(
        custom_id="request-1",
        params=MessageCreateParamsNonStreaming(
            model="claude-opus-5",
            max_tokens=1024,
            messages=[...]
        )
    ),
    ...
]

batch = client.messages.batches.create(requests=requests)
```

### Batch Lifecycle
1. Create: Submit requests
2. Processing: `processing_status: "in_progress"`
3. Poll: Check status periodically
4. Results: `processing_status: "ended"`
5. Download: Stream results via API

### Batch Limitations
- 100,000 requests per batch OR 256 MB, whichever first
- 24-hour processing window
- Results available 29 days after creation
- No streaming in batch (`stream: false` required)
- No `max_tokens: 0` (cache pre-warming not supported)

### Batch Pricing
- 50% discount on all tokens
- Example: Opus 5 input $2.50/MTok (vs $5 regular)
- Savings stack with prompt caching (best-effort cache hits)

### Monitoring Batches
```python
# Retrieve status
batch = client.messages.batches.retrieve(batch_id)

# Poll for completion
while batch.processing_status == "in_progress":
    time.sleep(60)
    batch = client.messages.batches.retrieve(batch_id)

# Stream results
for result in client.messages.batches.results(batch_id):
    if result.result.type == "succeeded":
        # Process message
    elif result.result.type == "errored":
        # Handle error
```

## Vision/Images

### Supported Formats
- JPEG, PNG, GIF, WebP
- Max 8000×8000 px per image
- Max 20 images per request (more context-dependent)

### Image Sources
- Base64-encoded: `{"type": "base64", "media_type": "...", "data": "..."}`
- URL: `{"type": "url", "url": "https://..."}`
- File ID: `{"type": "file", "file_id": "..."}` (via Files API)

### Image Tokens
- Images charged in "visual tokens"
- 1 visual token = 28×28 px patch
- Cost = ceil(width/28) × ceil(height/28)
- Larger images downscaled to fit token limits

### Resolution Tiers
- **High-res** (4.7+): 2576 px long edge, 4784 visual tokens max
- **Standard** (others): 1568 px long edge, 1568 visual tokens max

### Best Practices
- Place images before text in prompt
- Include descriptive alt text
- High clarity images best
- Multiple images for comparison

## Files API

### Uploading Files
```python
with open("document.pdf", "rb") as f:
    file = client.beta.files.upload(
        file=("document.pdf", f, "application/pdf")
    )
```

### Using File IDs
```python
message = client.beta.messages.create(
    model="claude-opus-5",
    max_tokens=1024,
    messages=[{
        "role": "user",
        "content": [{
            "type": "document",
            "source": {"type": "file", "file_id": file.id}
        }]
    }]
)
```

### Benefits
- Upload once, reference many times
- Smaller request payloads in multi-turn
- Supports PDFs, images, text
- Reduces latency with repeated documents

## Error Handling

### Common Errors
- `invalid_request_error`: Bad parameters
- `authentication_error`: API key issues
- `permission_error`: Insufficient permissions
- `not_found_error`: Resource not found
- `rate_limit_error`: Exceeded rate limits
- `overloaded_error`: API overloaded

### Retry Strategy
- Exponential backoff for rate_limit and overloaded errors
- Don't retry auth or invalid_request errors
- Implement timeout handling
- Log errors for debugging

## Rate Limits

### By Usage Tier
- **Start**: 2k requests/min
- **Build**: 4k requests/min
- **Scale**: 8k requests/min

### Separate Limits
- Token counting has independent limits
- Batch API requests separate from sync
- Different models may have different limits

### Monitoring Usage
- Check response headers for rate limit info
- Track input/output tokens
- Plan for burst capacity

## Pricing Overview

### Per-Model Costs
- Input and output token rates vary
- Batch: 50% of standard
- Cache write: 1.25x (5m) or 2x (1h) base input
- Cache read: 10% base input
- Vision: Additional for images

### Example (Claude Opus 5)
- Standard input: $5/MTok
- Standard output: $25/MTok
- Batch input: $2.50/MTok
- Batch output: $12.50/MTok

## Exam Tips
- Know the required parameters for Messages API
- Understand stop_reason values
- Know when streaming is beneficial
- Batch is for volume, async work (not real-time)
- 50% discount on batches stacks with caching
- Rate limits are per-tier and separate per feature
- Vision costs tokens based on visual patches
- Always handle errors gracefully
