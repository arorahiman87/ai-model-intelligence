# Benchmark analysis

[Home](../README.md) | Snapshot: 2026-12-12

## Terminal-Bench 4.1

| Model | Score | Reported cost per task |
|---|---:|---:|
| GPT-6.3 Astra | 67.3% | $4.40 |
| Claude Opus 5.5 | 65.8% | $14.30 |
| Claude Fable 5.2 | 65.8% | $49.98 |
| Gemini 4 Neon | 61.2% | $5.82 |

Derived comparison: (49.98 - 4.40) / 49.98 = 91.2% lower cost for Astra versus Fable on this evaluation, with a 1.5 percentage-point score advantage.

## What the numbers mean

Terminal-Bench measures agent performance on terminal-based tasks. It is not a universal measure of software engineering ability. Cost per task is not a token price, and a lower average cost does not guarantee lower cost for every request.

## Reproduce a useful comparison

1. Select representative tasks from your repository: bug fixes, migration, feature work and tests.
2. Use identical starting commits, tools, permissions and acceptance criteria.
3. Record model version, reasoning effort, time budget and retries.
4. Measure passing tests, regressions, human review time, latency and total spend.
5. Repeat tasks to assess variability; report failures as well as successes.

Sources: [Release evaluations](https://openai.com/index/introducing-gpt-6-3-astra/), [System card](https://deploymentsafety.openai.com/gpt-6-3-astra/held-out-evaluations).
