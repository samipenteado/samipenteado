# Prompt engineering portfolio

Six prompts I designed for real workflows in n8n, across four model families (Claude, GPT, Gemini and Llama). Each page shows the prompt as it runs, the output contract and the design decisions behind it. API keys and personal data are removed.

| # | Prompt | Model | Technique highlights |
|---|---|---|---|
| 1 | [Lead Leak Audit: report writer](01-lead-leak-audit-report.md) | Gemini Flash + fallback | Facts computed in code, bilingual few-shot, JSON Schema with enums, count consistency |
| 2 | [Job application status classifier](02-job-status-classifier.md) | Claude Sonnet | Closed label set, "no news" path, asymmetric caution, deterministic twin |
| 3 | [Editorial curator with human approval](03-editorial-curator.md) | GPT-5 mini | Code ranks and model chooses, fixed fields, approval protocol in the output |
| 4 | [Content brief generator](04-content-brief-generator.md) | GPT-5 mini | Brief not article, sources to verify, draft and review flags |
| 5 | [B2B prospecting email writer](05-b2b-prospecting-email.md) | Claude Sonnet | Grounding, banned list, hard limits, guardrails outside the prompt |
| 6 | [ATS resume generator](06-ats-resume-generator.md) | Llama 3.3 70B | One call for two outputs, layout as rules, defensive parsing |

## Principles that repeat across them

1. **Put facts in code and words in the model.** Scores, counts, deduplication and ranking are computed before the model is called. The model explains and writes; it doesn't calculate.
2. **Define the output contract.** JSON with closed lists, item limits and required fields, validated by a parser, so the next step never breaks.
3. **Forbid invention explicitly.** Every prompt that touches facts says what the model may not invent, and what to do when data is missing.
4. **Give the model a way to say "nothing".** A "no news" flag or a defined empty case keeps a classifier from forcing a label onto noise.
5. **Match temperature to the task.** 0.1 for classification, 0.25 to 0.3 for curation and reports, 0.6 for emails that must not sound identical.
6. **Keep a human at the decision points.** Approval commands, review flags and preview modes decide what goes out, not the model.
7. **Leave to code what code does better.** Signatures, unsubscribe lines, layout and limits are appended or enforced outside the prompt.
