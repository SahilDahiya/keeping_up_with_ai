---
title: 'Kimi K3.2 Flash on Fireworks: Moonshot AI’s first Flash model'
kind: blog
topic: models
subtopic: benchmarks
secondary_topics:
- agents/multi-agent
summary: 'Fireworks benchmarks Kimi K3.2 Flash (Moonshot AI''s first Flash model)
  on its Specialized Intelligence Index, where it leads cost-adjusted score on Harvey''s
  LAB: Contracts (14.7% all-pass at $1.02/attempt vs Gemini 4 Carbon''s 14.0% at $4.68)
  and nearly matches Kimi K3.1 Pro on Sierra''s tau3-Banking (62.4% vs 63.3%) at a
  fifth of the cost ($0.20 vs $0.95 per trial).'
triage: null
skip_reason: null
source: fireworks
url: https://fireworks.ai/blog/kimi-k3-2-flash-fireworks
author: null
published: '2026-12-30'
fetched: '2027-01-01T06:06:32Z'
classifier: claude
taxonomy_rev: 2
words: 614
content_sha256: d79267a8b77da1ff30bb0f3d427482d2459948647d326a505326004fdee5d121
---

# Kimi K3.2 Flash on Fireworks: Moonshot AI’s first Flash model

Kimi K3.2 Flash, [Moonshot AI’s first Flash model](https://www.kimi.com/en/blog/kimi-k3-2-flash), is now available on Fireworks serverless. It can read text and screenshots together in a 1M-token context window and call tools. Moonshot built it for document processing, real-time assistants and browser use. It also pairs with Kimi K3.1 Pro on coding tasks, with Flash exploring the codebase and running tests while Pro plans and reviews changes.

Kimi K3.2 Flash is on the score-cost Pareto frontier for four of the nine [Specialized Intelligence Index](https://fireworks.ai/specialized-intelligence-index/) benchmarks we ran. On those boards, no model scores higher for less. The clearest case is Harvey’s LAB: Contracts, where it finished first, just ahead of Gemini 4 Carbon at less than a quarter of the cost per attempt ($1.02 vs. $4.68). On Sierra’s τ³-Banking, Flash came within 0.9 points of Kimi K3.1 Pro at about a fifth of the cost per trial ($0.20 vs. $0.95). It also outscored Kimi K3 on eight of the nine benchmarks, cost less on all nine and cost less than a fifth as much on six.

On the Standard tier, Kimi K3.2 Flash costs $0.30 per million uncached input tokens, $0.006 per million cached input tokens and $1.20 per million output tokens. Priority is also available.

## Kimi K3.2 Flash ranks first on contracts and second on banking

We used Harvey’s evaluation harness for LAB: Contracts and averaged two judges’ scores across 50 tasks with three attempts each. We ran Redline Bench and τ³-Banking at maximum reasoning effort and priced the tokens each run used at Fireworks Standard rates.

- First of 29 on [**Harvey’s LAB: Contracts**](https://fireworks.ai/specialized-intelligence-index/benchmarks/legal/lab-contracts). Agents draft and revise contracts to meet a set of requirements. Flash passed 89.6% of individual checks and had an all-pass rate of 14.7%, just ahead of Gemini 4 Carbon (14.0%). Flash cost $1.02 per attempt to Carbon’s $4.68.
- Fourth of 27 on [**Crosby’s Redline Bench**](https://fireworks.ai/specialized-intelligence-index/benchmarks/legal/redline-bench). Agents negotiate a contract over four rounds of tracked changes and comments. Flash scored 57.7% at $0.57 per task, and every model ahead of it cost more. It also beat Kimi K3.1 Pro (49.4% at $1.42). Results cover 139 of 140 tasks.
- Second of 34 on [**Sierra’s τ³-Banking**](https://fireworks.ai/specialized-intelligence-index/benchmarks/customer-support/tau3-banking), behind only Kimi K3.1 Pro. Agents use tools to resolve customer requests while following bank policy. Across 388 trials, Flash scored 62.4% at $0.20 per trial, compared with 63.3% at $0.95 for Pro.

Kimi K3.1 Pro kept a wider lead on [Epiq’s CorporateBench](https://fireworks.ai/specialized-intelligence-index/benchmarks/legal/epiq-laer-corporatebench), where agents answer questions across company emails, calendars and meeting notes. Pro scored 78.4% to Flash’s 72.6%. Flash hit the 30-minute limit on 30 of 128 tasks, earning a zero on each.

*Results are from Fireworks’ [Specialized Intelligence Index](https://fireworks.ai/specialized-intelligence-index/) runs on the Fireworks serverless deployment of Kimi K3.2 Flash as of December 29, 2026.*

## Validated against Moonshot AI’s reference scores

We ran each of the five launch benchmarks three times on our platform. All five averages were within 0.6 percentage points of Moonshot AI’s reference scores.

| Benchmark | Kimi K3.2 Flash on Fireworks | Moonshot AI reference | 
|---|---|---|
| MMMU Pro | 83.60% | 83.60% | 
| OCRBench | 86.80% | 87.10% | 
| ToolCall | 98.57% | 98.00% | 
| BEAM 1M | 42.83% | 42.68% | 
| DeepSWE | 78.89% | 79.1–79.4% | 

## Start building today

[Get started](https://docs.fireworks.ai/getting-started/quickstart) with Kimi K3.2 Flash on Fireworks serverless. Use the model ID `accounts/fireworks/models/kimi-k3p2-flash`.

Kimi K3.2 Flash on Fireworks is Zero Data Retention (ZDR) certified. It’s also available in [Nexus](https://fireworks.ai/product/nexus), so your team can use it in Claude Code, Codex and more with per-user budgets and spend tracked by model. An Ultra-fast tier for Kimi K3.2 Flash is coming soon.

See [Fireworks pricing](https://fireworks.ai/pricing) for current Standard and Priority rates.
