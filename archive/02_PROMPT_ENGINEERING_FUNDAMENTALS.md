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

# Prompt Engineering Fundamentals - CCA-F Exam Reference

## Core Principles

### When to Use Prompt Engineering
- Controllable through prompt modifications
- Improving response format, style, or content
- Not always the solution (consider model selection, features)

### Before Prompt Engineering
1. Define clear success criteria for your use case
2. Establish empirical testing methods against those criteria
3. Have a first draft prompt to improve

## Key Prompting Techniques

### 1. Clarity and Specificity
- Be explicit about what you want
- Use precise language
- Avoid ambiguity
- Specify format, tone, and constraints

### 2. Role Prompting/Instructions
- Give Claude a specific role or persona
- Define the context and boundaries
- Set expectations for response style
- Example: "You are an expert software architect..."

### 3. Examples and Few-Shot Learning
- Provide examples of desired output
- Include diverse, high-quality examples
- Exam guide says **2–4** targeted examples for ambiguous scenarios; current platform docs say **3–5** for best results — see `../domains/D4_PROMPTING_AND_STRUCTURED_OUTPUT.md` for the tracked discrepancy. Don't cite a wider unsourced range.
- Shows patterns Claude should follow

### 4. XML Structuring
- Use XML tags for clear structure
- Better than plain text for complex prompts
- Organize different sections logically
- Helps Claude parse instructions

### 5. Thinking and Reasoning
- **[Unsourced/generic]** "Let's think step by step" is common LLM-prompting lore, not documented Anthropic guidance
- Documented manual chain-of-thought fallback (for use when extended thinking is off) uses `<thinking>`/`<answer>` tags, per platform prompting docs
- Encourage breaking down complex problems
- For tasks needing justification, ask for reasoning
- Claude's extended thinking handles complex reasoning

### 6. Prompt Chaining
- Break complex tasks into sequences
- Use outputs of previous steps as inputs
- Better results than single complex prompts
- Manages context effectively

## Long-Context Prompting
- Place long documents BEFORE your query
- Claude works best with information-first structure
- Images before text is optimal
- Use Files API for very long documents in multi-turn conversations

## Refusals and Safety
- Claude has built-in safety guidelines
- Refusals are intentional, not bugs
- Rephrase requests if legitimately rejected
- Cannot override safety through prompting

## Common Mistakes to Avoid
- Vague instructions
- Too many conflicting constraints
- Assuming Claude remembers previous conversations
- Not providing necessary context
- Over-engineering simple prompts

## Model-Specific Prompting

### Claude Fable 5
- Optimized for reasoning-heavy tasks
- Benefits from explicit chain-of-thought
- Best for novel/complex problem-solving

### Claude Opus 5
- Excellent for nuanced, detailed responses
- Good for coding and analysis tasks
- Handles complex multi-step reasoning

### Claude Sonnet 5
- Balanced approach works well
- Efficient with straightforward prompts
- Good for standard business/content tasks

### Claude Haiku 4.5
- Keep prompts concise
- Use extended thinking sparingly
- Optimize for clarity and directness

## Testing and Evaluation

### Define Success
- Measurable criteria for good responses
- Examples of acceptable outputs
- Automated metrics where possible

### Build Evaluations
- Test prompts against criteria
- Iterate based on results
- Track performance over changes

### Benchmarking
- Establish baseline performance
- Measure improvements quantitatively
- Document what works

## Advanced Techniques

### Constrained Outputs
- Use structured outputs for JSON
- Strict tool use for schema validation
- Ensures parseable, consistent responses

### Meta-Prompting
- Use Claude to generate optimized prompts
- Iterative improvement
- Data-driven optimization

## Prompt Engineering Tools

### Interactive Tutorials
- GitHub prompting tutorial
- Google Sheets interactive guide
- Hands-on learning

### Metaprompt Recipe
- Claude Cookbook includes prompt generation templates
- Start with metaprompt to bootstrap optimization

## Exam Tips
- Understand when prompting alone can/can't solve problems
- Know the difference between prompting and using features (tools, models, etc.)
- Be familiar with XML structuring for complex prompts
- Understand how thinking/reasoning works in context of prompts
- Know when to chain prompts vs. use single prompt
- Remember: good prompts are clear, specific, and testable
