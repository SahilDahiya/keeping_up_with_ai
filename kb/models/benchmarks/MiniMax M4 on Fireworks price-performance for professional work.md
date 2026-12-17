---
title: 'MiniMax M4 on Fireworks: price-performance for professional work'
kind: blog
topic: models
subtopic: benchmarks
secondary_topics:
- inference/optimization
summary: Fireworks benchmarks MiniMax M4 (2.74T total / 66B active parameter MoE,
  1M-token context) against GPT-6.3 Astra, Gemini 4 Carbon/3.8 Flash and Grok 4.7
  on LAB:Contracts, τ³-Banking, CorporateBench and RedlineBench, landing near the
  top of each leaderboard at 60-90% lower cost per task.
triage: null
skip_reason: null
source: fireworks
url: https://fireworks.ai/blog/minimax-m4-fireworks
author: null
published: '2026-12-16'
fetched: '2026-12-17T06:10:12Z'
classifier: claude
taxonomy_rev: 2
words: 375
content_sha256: d03e3e3db183645fc92f4a56c730f4e3c864285c2a09d064bb2d53c5f5513ac9
---

# MiniMax M4 on Fireworks: price-performance for professional work

MiniMax M4 ranks first among open-weight models on our [Specialized Intelligence Index](https://fireworks.ai/specialized-intelligence-index/leaderboard). Fireworks is one of the first inference platforms to make it available. On LAB: Contracts, it placed second of 21 with a 13.3% all-pass rate, edging Grok 4.7 at 13.0% while costing $1.95 per attempt versus $5.01.

## A flagship model for professional work

M4 is a natively multimodal mixture-of-experts model with 2.74 trillion total parameters and 66 billion active parameters. Its 1M-token context window can hold long contracts, document histories, codebases, screenshots, and tool traces, making it a strong fit for contract review, customer support, enterprise research, and workflows that reason over images before acting through tools.

## Strong results across professional work

Across four professional-work benchmarks on the [Fireworks SII](https://fireworks.ai/specialized-intelligence-index/models/minimax-m4), M4 consistently lands near the top of the field while remaining cost efficient.

On LAB: Contracts, which evaluates contract drafting against detailed legal criteria, M4 achieved a 13.3% all-pass rate across 50 tasks and three attempts per task, with a 90.3% criterion pass rate. That ranked second of 21 models, 0.7 points behind Gemini 4 Carbon at 14.0%. M4 also edged Grok 4.7 at 13.0% while costing $1.95 per attempt versus $5.01, or 61% less.

On τ³-Banking, which evaluates customer-support agents handling multi-step banking tasks, M4 scored 53.8 and ranked sixth of 27. It slightly outscored GPT-6.3 Astra at 53.6 while costing $0.16 per trial versus $1.62, roughly one-tenth as much.

On CorporateBench, which evaluates enterprise knowledge work, M4 scored 76.2 and ranked sixth of 18. It came within 1.4 points of Gemini 3.8 Flash while costing $0.37 per task versus $1.18, or 69% less.

On RedlineBench, which measures contract redlining, M4 scored 55.4 and ranked second of 16 models at $0.82 per task. The only higher-scoring model, GPT-6 Astra at max reasoning, scored 62.8 at $9.26 per task, more than 11 times as much.

## Pricing

Standard serverless pricing per million tokens is $0.80 for uncached input, $0.05 for cached input, and $3.10 for output. Priority pricing is $1.20, $0.075, and $4.65, respectively.

## Get started

MiniMax M4 is available through the Standard and Priority serverless tiers with its full 1M-token context window, image input, and tool use. Try it in the [Fireworks playground](https://app.fireworks.ai/models/fireworks/minimax-m4) or call it through the API.
