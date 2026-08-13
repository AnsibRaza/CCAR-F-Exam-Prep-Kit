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

# Tool Use and Agentic Workflows - CCAR-F Exam Reference (superseded, see banner above)

## What is Tool Use?

Tool use allows Claude to:
- Call external functions you define
- Use Anthropic-provided server tools
- Iterate through multi-turn tool calling loops (agentic workflows)
- Return structured tool_use blocks

## How Tool Use Works

### The Tool Loop (Turns)

**Turn 1: Initial Request**
1. You send a message with tool definitions
2. Claude responds with `tool_use` block naming the tool + parameters
3. `stop_reason: "tool_use"`

**Turn 2: Tool Result**
1. Your code executes the tool
2. You send tool_result block back to Claude
3. Claude processes result and responds

**Turn 3: Repeat or End**
- If more tool calls needed: return to Turn 2
- If complete: `stop_reason: "end_turn"`

### Client vs. Server Tools

**Client Tools** (you execute):
- User-defined tools
- Bash, text editor, memory tool, computer use
- Must handle execution logic
- Return tool_result blocks

**Server Tools** (Anthropic executes):
- Web search
- Web fetch
- Code execution
- Advisor tool
- Tool search tool
- MCP connectors
- Results returned directly in response

## Tool Definitions

### Structure
```json
{
  "name": "tool_name",
  "description": "What the tool does",
  "input_schema": {
    "type": "object",
    "properties": {
      "param1": {"type": "string", "description": "..."},
      "param2": {"type": "number", "description": "..."}
    },
    "required": ["param1"]
  }
}
```

### Best Practices
- Clear, specific descriptions
- Comprehensive parameter descriptions
- Mark only truly required parameters as required
- Use JSON schema properly

## When Claude Uses Tools

With default `tool_choice: {"type": "auto"}`:
- Claude decides whether to call a tool
- Calls when request maps to tool capability
- Doesn't call for general knowledge/creative tasks
- Can be steered with system prompt instructions

### Forcing Tool Use
```json
{"type": "auto", "disable_parallel_tool_use": true}  // Single tool at a time
{"type": "any"}  // Must use some tool
{"type": "tool", "name": "specific_tool"}  // Must use specific tool
```

## Parallel Tool Use

Claude can call multiple tools simultaneously:
- Set `disable_parallel_tool_use: false` (or omit for default auto)
- Useful for independent operations
- Reduces total turns needed

## Strict Tool Use

Enforce schema validation on tool inputs:
- Add `"strict": true` to tool definition
- Guarantees Claude's inputs match schema exactly
- Uses grammar-constrained sampling
- Prevents downstream parsing errors

```json
{
  "name": "update_user",
  "strict": true,
  "input_schema": { ... }
}
```

## Anthropic-Provided Client Tools

### Memory Tool
- Persist data across conversations
- Retrieve remembered information
- File-based storage
- Multi-session patterns available

### Bash Tool
- Run shell commands
- Maintains session state
- Can edit files, run scripts, etc.

### Text Editor Tool
- View and modify text files
- Debug code
- Make edits to files

### Computer Use Tool
- Take screenshots
- Control mouse/keyboard
- Desktop automation

## Server Tools Detail

### Web Search
- Search the internet
- Returns cited results
- Use for current information
- Count as server tool calls

### Web Fetch
- Retrieve full page content
- Good for known URLs
- Returns processed text
- Handles JavaScript rendering differently than fetch

### Code Execution
- Run Python/Bash in sandbox
- Generate files
- Analyze data
- Usage-based pricing (not token-based additional)

### MCP Connector
- Connect to Model Context Protocol servers
- Extend available tools
- Custom integrations

## Agentic Workflows

### Basic Pattern
1. User message
2. Claude decides on tools needed
3. Loop: Execute → Result → Claude response
4. Continue until `end_turn`

### Orchestration
- Multiple turns managing complex tasks
- Claude thinks through steps
- Handles errors and retries
- Manages state across turns

### Best Practices
- Clear tool descriptions
- Good error messages from tools
- Let Claude decide what to do next
- Set up tools for idempotency

## Tool Context Management

### Token Costs
- Tool definitions consume tokens
- Can use many tokens with complex schemas
- Tool_use blocks in messages consume tokens

### Reducing Tool Context
- Only include necessary tools
- Use tool search tool to load tools on demand
- Make schemas concise but clear
- Remove unused tools between requests

## Pricing for Tool Use

All models have tool use system prompt overhead:
- 264-804 tokens depending on model and tool_choice (current pricing table range — was 286-674, now stale)
- Higher for `"type": "tool"` (forcing tool use)
- Factor into cost calculations

## Tool Use with Other Features

### With Streaming
- Tool calls stream as partial JSON
- Can parse incrementally
- Fine-grained tool streaming available

### With Prompt Caching
- Tool definitions are cacheable
- System prompt cached
- Cache hits reduce tool overhead

### With Batch Processing
- Server tools fully supported
- Running server-side agentic loop
- May iterate more than sync requests

### With Extended Thinking
- Claude can think about which tools to use
- Spending thinking tokens on tool selection
- Better tool call decisions

## Troubleshooting

### Claude Not Using Tools
- Tool descriptions unclear
- Tool doesn't match user request
- Try system prompt: "Use the tools to investigate before responding"
- Ensure tool_choice allows it

### Invalid Tool Calls
- Use strict mode for validation
- Check schema matches reality
- Provide better descriptions
- Test with Messages API first

### Infinite Tool Loops
- Add explicit stop conditions
- Track attempt count
- Set max iterations
- Claude should naturally stop when done

## Exam Tips
- Understand the difference between client and server tools
- Know when Claude calls tools vs. responds directly
- Be familiar with tool loop pattern
- Understand strict tool use and its benefits
- Know which tools are server-provided vs. client-defined
- Understand token costs of tools
- Be able to design good tool schemas
- Know best practices for tool descriptions
