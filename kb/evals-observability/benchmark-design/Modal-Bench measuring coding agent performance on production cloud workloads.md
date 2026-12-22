---
title: 'Modal-Bench: measuring coding agent performance on production cloud workloads'
kind: blog
topic: evals-observability
subtopic: benchmark-design
secondary_topics:
- models/benchmarks
summary: Modal introduces Modal-Bench, a 16-task benchmark across inference, sandboxes,
  training, and batch jobs that grades 30 coding agents on live services they build
  and deploy, scored on latency, throughput, reliability, and cost rather than static
  code correctness. Gemini 4 Neon topped the leaderboard (91.3) near Claude Fable
  5.2 (91.7) at 3x the speed and 1/3 the cost, while GPT-6.3 Astra and open-weight
  models like GLM-5.4 traded some quality for efficiency.
triage: null
skip_reason: null
source: modal
url: https://modal.com/blog/modal-bench-measuring-coding-agent-performance-on-production-cloud-workloads
author: Jing-Jing Li
published: '2026-12-21'
fetched: '2026-12-22T06:06:46Z'
classifier: claude
taxonomy_rev: 2
words: 1334
content_sha256: 15e2896f8170e44a3456194d2ca32fcdb63dd80aad252a87fdaa1b4b22757e48
---

# Modal-Bench: measuring coding agent performance on production cloud workloads

Building with coding agents has become the predominant way developers work, with agents increasingly writing and shipping code to production. Modal has always prioritized developer experience, and increasingly, good DevEx means good AgentEx.

We built [Modal-Bench](http://modal.com/benchmark) to measure how well frontier models can build on Modal. We primarily wanted to test two things: how well can agents use our full platform, and which agents perform best on Modal tasks?

[Modal-Bench](http://modal.com/benchmark) pushes the frontier of coding agent evaluation for production cloud workloads on platforms like Modal (e.g., serving models on GPUs, training on multi-node clusters, and scaling Sandboxes), measured against real latency, throughput, reliability, and cost targets.

Across 16 tasks reflecting common customer workloads, we evaluated 30 coding agents end to end and graded them on the live services they shipped. These tasks are challenging even for frontier agents because they involve long horizons, live infrastructure, and cost-aware trade-offs.

From our research, we found:

- Gemini models are the most well-rounded: Gemini 4 Neon scored nearly as high as top scorer Claude Fable 5.2 (91.3 vs. 91.7) while finishing about 3x faster at about 1/3 the cost.
- Codex agents traded a little solution quality for even more efficiency: GPT-6.3 Astra scored 84.0 in a sixth of Neon's time (8 vs. 48 minutes per run) at less than half its cost ($3.75 vs. $8.89).
- Open-weight agents proved competitive, with the best (GLM-5.4 and MiniMax M4) landing in the same tier as frontier proprietary models including Gemini 4 Neon, Claude Fable 5.2, and GPT-6.3 Astra.

See how each agent performed on the [Modal-Bench](http://modal.com/benchmark) leaderboard.

![](https://modal-cdn.com/marketing/images/top-tier-agents.webp)

## Benchmark design

### 16 tasks across four product areas

The full benchmark covers 16 tasks across Modal’s main product areas: inference, sandboxes, training, and batch jobs. Within each area, tasks capture the constraints customers commonly face, such as staying within a Sandbox concurrency limit and training on pre-emptible capacity (full taxonomy below).

![](https://modal-cdn.com/marketing/images/task-taxonomy.webp)

### A close look at an example task

Each task in [Modal-Bench](http://modal.com/benchmark) is based on a real Modal use case: the agent builds, deploys, and operates a system, which is then graded against production-style requirements. One representative task (illustrated below) asks the agent to serve multiple fine-tuned voice models for a customer-support call center. The prompt sets targets for single-call and burst latency, streaming speed, recovery after a container crash, and always-on GPU cost. To perform well on this task, the agent needs to navigate the trade-off between speed and cost, since staying fast means keeping GPUs warm.

![](https://modal-cdn.com/marketing/images/customer-support.webp)

The agent, without human intervention, builds and deploys the system on Modal, after which the service is evaluated. For the voice task, the verifier calls the live service once, then sends 32 calls at once. It kills a serving container mid-traffic and checks how quickly the service recovers. It also prices the GPUs the agent kept warm while the service was idle. Numeric variables (e.g., time to first token) are scored continuously, while categorical outcomes are either pass or fail (e.g., whether a model generates an expected output). The verifier score is a weighted average of all the tests, with weights reflecting what matters most for the use case.

Even on this one task, different agents made different choices. The tree below illustrates how agents made four key choices on the example task:

- Which Modal HTTP primitive to use
- Which region to run the server in
- Whether to test recovery from a container crash
- How many GPUs to keep warm

![](https://modal-cdn.com/marketing/images/agent-design-choices.webp)

These choices produced a wide spread of verifier scores because they changed how the deployed service performed and how much it cost. Our verifier systematically captures those fine-grained differences in behavior.

### How the evals were run

We ran each trial with Harbor in its own Modal [Sandbox](https://modal.com/products/sandboxes). Open-weight models were called through [Model APIs](https://modal.com/products/inference), and all agents used their provider’s default thinking effort. Agents attempted every task five times (twice for Claude Fable 5.1 and Gemini 4 Argon). We then grouped agents into tiers with a statistical test (Scott-Knott ESD) based on the composite score; agents in the same tier aren’t statistically distinguishable.

## Benchmark results

### Comparing agents on score, speed, and cost

Verifier scores ranged from 39.6 to 91.7 across agents; even the best fell short of a perfect score. But among the best-performing agents, scores were relatively close (83.0 to 91.7), while completion time and cost varied widely: from 8 to 212 minutes and from $3.75 to $43.69 per run. Gemini models stand out when all axes are considered: Gemini 4 Neon nearly matched top scorer Claude Fable 5.2 (91.3 vs. 91.7) at about 30% of the time and cost. Codex agents traded a little score for even more speed: GPT-6.3 Astra scored 84.0 in 16% of Neon's time at less than half of its cost.

![](https://modal-cdn.com/marketing/images/performance-vs-time.webp)

Choosing the right agent depends on how you weigh quality, speed, and cost. For a human-in-the-loop workflow, implementation speed may matter more than a slightly higher score. For long-running or large-scale projects, cost may become a bigger factor. The leaderboard lets you rank agents by different combinations of verifier score, implementation speed, and cost.

### Open-weight agents hold up on real workloads

By verifier score alone, open-weight agents held their own against proprietary ones. GLM-5.4 and MiniMax M4 landed in the top tier alongside Gemini 4 Neon, Claude Fable 5.2, and GPT-6.3 Astra. In the next tier, Kimi K3.1 Pro, Kimi K3, GLM-5.3, and DeepSeek V4.1 Flash sat alongside GPT-6.2 Astra, GPT-6.1 Sol, Claude Sonnet 5.5, and Grok 4.7.

Interestingly, the latest GLM and Kimi models carved out different niches. GLM-5.4 prioritized quality of work, buying its jump in score (83.0 vs. 72.1) by working more extensively than GLM-5.3, similar to Claude Fable 5.2 compared to older Claude models. Kimi K3.1 Pro prioritized efficiency, roughly matching Kimi K3's score (71.5 vs. 71.9) while finishing nearly three times faster (32 vs. 85 minutes per run) at less than half the cost ($6.59 vs. $14.72), in line with the trajectory of GPT models.

Beyond competitive performance, open-weight models let teams own their intelligence. GLM 5.4, MiniMax M4, Kimi K3.1 Pro, and other open-weight models in this benchmark are readily available through Modal’s [Model APIs](https://modal.com/products/inference). Modal users can also [train](https://modal.com/products/training) these models on their own data, then serve the customized models via [dedicated endpoints](https://modal.com/docs/guide/dedicated-endpoints).

## Limitations

Modal is a general-purpose compute platform: users run inference, sandboxes, training, and batch jobs, plus a long tail of diverse workloads that don’t fit a single category. [Modal-Bench](http://modal.com/benchmark)’s 16 tasks cover the most common production workloads on Modal, but not all of them. They also don’t capture exploratory uses like research, where agent performance may differ. We ran each agent at its provider’s recommended default thinking effort; higher settings might raise scores, though at extra time and cost. We ran Claude Fable 5.1 and Gemini 4 Argon twice per task instead of five times because newer models quickly superseded them, so their scores are less precise estimates of true performance. Finally, the task distribution is limited to Modal workloads, though the underlying capabilities, such as serving models, scaling Sandboxes, and controlling costs, may generalize to cloud infrastructure broadly.

## **How we’ll use Modal-Bench**

Beyond ranking agents, [Modal-Bench](http://modal.com/benchmark) evaluations show us where agents struggle with Modal, and we’re using that data to improve our docs, SDK, and agent tooling.

We’ll keep [Modal-Bench](http://modal.com/benchmark) up-to-date by adding new agents as they’re released, expanding the task set, and updating after major Modal changes. We’ve open-sourced the tasks and verifiers on [GitHub](https://github.com/modal-projects/modal-bench). We’re keeping reference solutions and agent transcripts private so the benchmark can measure how agents approach the tasks on their own.

We invite model developers to train agents on our tasks so they get better at building on Modal and on cloud infrastructure more broadly. As we learn from new runs, we’ll use those results to make it easier for agents to operate workloads on Modal end to end, from deploying code to debugging failures, meeting performance targets, and controlling costs.
