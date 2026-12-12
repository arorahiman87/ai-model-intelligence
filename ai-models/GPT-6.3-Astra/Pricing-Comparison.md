# Pricing and cost efficiency

[Home](../README.md) | Snapshot: 2026-12-12 | USD

## Standard API rates per million tokens

| Model | Input | Cached input | Output |
|---|---:|---:|---:|
| GPT-6.3 Astra | $8 | $0.40 | $40 |
| GPT-6.2 Astra | $8 | $0.40 | $40 |
| GPT-6.2 Sol | $2 | $0.10 | $10 |

Competitor token rates are omitted because their current official pricing was not independently verified for this snapshot. See the [benchmark comparison](Benchmark-Analysis.md) for cross-vendor task costs.

## Estimate a request

For standard short-context Astra pricing:

`cost = (uncached_input * 8 + cached_input * 0.40 + output * 40) / 1_000_000`

Example: 20,000 uncached input tokens and 5,000 billed output tokens cost $0.36. If 15,000 of those input tokens qualify for cached pricing, the estimated total becomes $0.246.

These examples exclude cache-write fees, tool charges, retries and other service-tier adjustments. Long-context rates may differ. Include billed reasoning tokens when estimating output costs.

## Production considerations

Track cost per successful task, not only cost per token. Set budgets and retry limits. Route simple tasks to cheaper models when evaluation results justify it. API billing and subscription or Copilot billing are separate.

Sources: [OpenAI pricing](https://platform.openai.com/pricing), [Release](https://openai.com/index/introducing-gpt-6-3-astra/).
