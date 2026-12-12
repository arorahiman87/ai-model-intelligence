# Developer cheat sheet

[Home](../README.md) | Snapshot: 2026-12-12

## Which model should I evaluate?

| Workload | Starting point | Acceptance check |
|---|---|---|
| Repository-wide migration | Astra 6.3 | Behavior preserved; regression suite passes |
| Complex terminal debugging | Astra 6.3 | Reproducible fix; tests pass |
| Difficult agentic coding | Astra and Fable | Compare success rate and total spend |
| Routine classification or extraction | Lower-cost model such as Sol | Schema validity and accuracy |
| UI generation | Astra and competing models | Accessibility, responsive layout, usability |
| Long-running research or engineering | Astra persistent mode where available | Checkpoints, evidence and budget limits |

These are suggested evaluation starting points, not independently tested recommendations.

## Access

OpenAI announces rollout in ChatGPT, Codex and the API (`gpt-6.3-astra`). Check account eligibility and endpoint support. For GitHub Copilot, check the [official changelog](https://github.blog/changelog/) and your model selector; exact availability was not independently confirmed for this guide.

## Prompt template for repository work

```text
Goal: [specific engineering outcome]
Context: [repository, relevant modules, constraints]
Acceptance criteria: [tests, behavior, performance]
Permissions: [allowed files and commands]
Budget: [time, tokens, retries]
Deliverables: patch, test results, risks and unresolved issues.
Do not deploy or modify production data without approval.
```

## Before shipping

- Review generated diffs and dependencies.
- Run unit, integration and security checks.
- Keep credentials outside prompts and logs.
- Require human approval for destructive or production actions.
- Measure actual costs and failures before scaling.

Source: [OpenAI release](https://openai.com/index/introducing-gpt-6-3-astra/). Engineering checklist and prompt template are original practical guidance.
