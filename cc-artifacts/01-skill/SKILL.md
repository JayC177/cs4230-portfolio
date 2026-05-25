---
name: lint-prompt
description: Reviews AI prompts and prompt templates for clarity, structure, ambiguity, hallucination risk, and token efficiency.
tools:
  - read_file
  - search_code
  - edit_file
---

# Purpose

This skill reviews prompts used in AI workflows and suggests improvements for:
- clarity
- structured outputs
- reduced ambiguity
- token efficiency
- hallucination prevention
- reusable formatting

# When To Invoke

Invoke this skill when:
- writing new prompts
- debugging weak AI outputs
- optimizing prompts for local LLMs
- improving JSON formatting reliability
- reducing unnecessary token usage

# Instructions

1. Read the provided prompt carefully.
2. Identify ambiguous wording or unclear instructions.
3. Check whether the requested output format is explicit.
4. Look for unnecessary verbosity that increases token cost.
5. Suggest stronger delimiters, role instructions, or examples if needed.
6. Recommend structured outputs such as JSON when appropriate.
7. Explain WHY each suggestion improves reliability or efficiency.
8. Return:
   - strengths
   - weaknesses
   - revised prompt
   - optimization notes
