# GPT-6.3 Astra — Model comparison

[Home](../README.md) | Snapshot: 2026-12-12

## What changed from GPT-6.2 Astra?

- Direct audio and video understanding is rolling out.
- Persistent mode in Codex and the Responses API supports extended work on difficult tasks.
- OpenAI reports a 25% increase in API serving speeds for standard and fast modes.
- Standard token rates remain unchanged.

## Selected evaluation results

Scores below are reported by OpenAI, not reproduced by this repository.

| Evaluation | Astra 6.3 | Opus 5.5 | Fable 5.2 | Gemini 4 Neon |
|---|---:|---:|---:|---:|
| Terminal-Bench 4.1 | 67.3% | 65.8% | 65.8% | 61.2% |
| FrontierCode-AA 2.0 | 48.4% | 46.9% | 48.8% | 44.4% |
| AA Intelligence Index v5.0.2 | 64.0 | 59.1 | 64.8 | 61.5 |
| Vals Index v2.3 | 71.7% | 68.6% | 70.4% | 69.8% |
| Vals Code Migration v1.1 | 89.6% | 80.5% | 85.8% | 75.8% |

Astra is a strong candidate for migration and terminal-based workflows. Fable leads two of these evaluations. Small score differences may not translate into meaningful differences on your own codebase.

Source: [OpenAI release](https://openai.com/index/introducing-gpt-6-3-astra/).
