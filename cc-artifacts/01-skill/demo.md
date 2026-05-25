# Skill Demonstration

User invokes:

/lint-prompt

Input prompt:

```txt
Explain Roman history in detail.
```

Skill output:

## Weaknesses
- Scope is extremely broad
- No target audience
- No output format
- "In detail" is ambiguous

## Revised Prompt

```txt
Explain the fall of the Roman Republic for a college history student.

Include:
- key political causes
- major figures
- role of Julius Caesar
- transition to Augustus

Return:
- a short introduction
- 5 bullet points
- a concluding summary

Keep the response under 500 words.
```

## Optimization Notes
- Improved specificity
- Reduced hallucination risk
- Better output structure
- Improved token efficiency