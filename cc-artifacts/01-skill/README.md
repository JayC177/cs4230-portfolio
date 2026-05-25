# CC Artifact 1 — Custom Claude Code Skill

## Skill Overview

This repository contains a Claude Code skill called `lint-prompt`.

The skill reviews prompts and prompt templates for:
- clarity
- token efficiency
- hallucination risk
- formatting reliability
- ambiguity

This is useful during AI workflow development because prompt refinement is a repeated task in Sprint 1 work.

---

# Why This Skill Helps

Prompt debugging is repetitive and time-consuming. This skill provides progressive disclosure by focusing first on major structural issues before suggesting smaller optimizations.

The skill improves context injection quality by helping prompts provide clearer instructions and more reliable formatting expectations to the model.

It also supports an agentic loop workflow because the model can iteratively revise prompts, evaluate outputs, and refine behavior across multiple runs.

---

# When To Invoke The Skill

Invoke `lint-prompt` when:
- creating a new AI prompt
- optimizing prompts for Ollama or Claude
- improving JSON output consistency
- reducing hallucinations
- simplifying verbose prompts

---

# Demonstration

## Example Prompt

```txt
Summarize this article and make it detailed.
```

## Example Skill Output

### Weaknesses
- Output format is unspecified
- "Detailed" is ambiguous
- No length target
- No audience defined

### Revised Prompt

```txt
Summarize the article in 5 bullet points for a technical audience.
Include:
- main argument
- supporting evidence
- limitations
- final conclusion
Keep the response under 200 words.
```

### Optimization Notes
- Reduced ambiguity
- Improved output consistency
- Lower token usage
- Better formatting reliability