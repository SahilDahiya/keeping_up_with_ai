---
title: 'Nibbling: Open-source post-training of Inkling 2 Small'
kind: blog
topic: models
subtopic: fine-tuning
secondary_topics: []
summary: Baseten post-trained Inkling 2 Small into "Nibbling" using multi-teacher
  on-policy distillation across three domain-specific RL-trained teachers (software
  engineering, knowledge work, scientific reasoning), matching or beating the base
  model's accuracy while using about half the output tokens at comparable effort levels.
triage: null
skip_reason: null
source: baseten
url: https://www.baseten.co/blog/nibbling-open-source-post-training-of-inkling-2-small/
author: Harry Partridge; Charles O'Neill; Paras Stefanopoulos; Yuhang Yang; Ali Taha
published: '2026-12-15'
fetched: '2026-12-17T06:10:05Z'
classifier: claude
taxonomy_rev: 2
words: 1029
content_sha256: ed2ab09c90ab5ee525043b4a4394988e01ae215b00983a2625d3e5dd83848e41
---

# Nibbling: Open-source post-training of Inkling 2 Small

AI models
# Nibbling: Open-source post-training of Inkling 2 Small

We're sharing our full training recipe, environment audits, weights, ablations, and findings from training Nibbling, a post-train of Inkling 2 Small.


- Authors
- Last updated
- Originally published

Most open-weight model releases share only their final checkpoints, without the environments, data, or training details behind them. These final checkpoints are undeniably useful for the applied AI community. However, the training details, data, and environments used are equally valuable for researchers.

In this vein, we post-trained Inkling 2 Small and are releasing our findings, along with the full training recipe, environment audits, ablations, and a detailed infrastructure writeup in our Base Labs [technical report](https://labs.baseten.co/articles/nibbling-open-source-post-training). The resulting model, which we call Nibbling, improves the accuracy and efficiency across software engineering, knowledge work, and scientific reasoning.

Aside from the efficiency improvements achieved via post-training, our goal with this work is to show how far training on largely open-source datasets can take you in improving model capabilities and efficiency, especially for an already-strong open-weight model. To train Nibbling, we audited public RL environments and benchmarks, built six environments of our own, trained three domain-specific teachers, and distilled them into a single model with multi-teacher on-policy distillation (MOPD).

We trained Nibbling using four off-the-shelf Baseten products accessible to anyone: [Training Jobs](https://docs.baseten.co/training/overview) and [Workstations](https://docs.baseten.co/training/workstations), [RL Rollouts](https://docs.baseten.co/rl-rollouts/overview), the [Baseten Delivery Network (BDN)](https://www.baseten.co/blog/how-the-baseten-delivery-network-bdn-makes-cold-starts-fast/), and [Baseten Sandboxes](https://www.baseten.co/products/sandboxes/). Other teams can run the same setup without building a custom single-cluster stack.

Nibbling's gains come mainly from efficiency. For all three domains we distilled into Nibbling, it reaches the same or higher scores than Inkling 2 Small while generating fewer tokens. At high effort, it scores slightly higher than Inkling 2 Small does at xhigh while using about half as many output tokens. It also uses fewer tokens than any of the other open models shown, and only DeepSeek-V4.1-Flash scores higher.

In post-training, compute often gets most of the attention, but data quality is usually the harder problem to solve. Static benchmarks can absorb noisy rubrics or grader bugs as evaluation variance. During RL, a model will find and exploit those bugs instead of learning the task.

To address this, we audited every environment before training by reading rollouts from early runs. Common failures included LLM judges vulnerable to prompt injection, context-blind graders that passed empty or `"ok"` replies, contradictory financial corpus data, and environments that rewarded verbosity or premature abstention.

We also built six environments from scratch covering causal discovery, parametric CAD, visual block counting, graph navigation, synthetic charts, exact math, and structured writing. Each includes a difficulty dial so we can calibrate tasks to where the base model succeeds 20% to 50% of the time, giving RL a clear learning signal.

For full details on the training environments, see the [technical report](https://labs.baseten.co/articles/nibbling-open-source-post-training).

Rather than running one large RL job across every domain at once, we first trained three separate teachers on software engineering, knowledge work, and scientific and visual reasoning. Splitting the domains let us tune context lengths, batch mixes, and length penalties independently while working in parallel.

We then distilled all three teachers into Nibbling with multi-teacher on-policy distillation (MOPD). The student (Nibbling) generates rollouts across all domains, and each domain's teacher scores every token (within its domain) in a single forward pass. This gives the student token-level feedback on its own trajectories without needing a task grader.

Running long-context, multi-turn agentic RL on a 594B model is difficult on a single colocated cluster. We split training, rollout serving, and environment execution into three independent pools connected asynchronously on Baseten:

- **Training Jobs and Workstations:** Interactive B200 workstations for kernel iteration and parity checks, scaling to multi-node training jobs supporting 256K to 1M context.
- **RL Rollouts and the Baseten Inference Stack:** High-throughput serving with pause-in-place weight updates that keep in-flight requests and KV caches intact.
- **The Baseten Delivery Network:** Distributes compact quantized weight deltas across separate clusters and roughly 70 concurrent replicas in 23 seconds median, with only one-time blob storage egress costs and no cross-cluster NCCL.
- **Baseten Sandboxes:** Runs over 4,000 concurrent microVMs for multi-hour coding and scientific tasks, isolated from the GPU clusters.

Separating training from inference let us dynamically scale rollouts onto spot capacity across a global fleet, mix accelerator types, and reserve contiguous compute strictly for the trainer. It also kept long tool calls from leaving training GPUs idle and isolated failure domains.

One practical issue in async coding RL is staleness: the model keeps updating while rollouts are still running. Because task lengths ranged from a few hundred tokens to over 2 million, long episodes often fell behind before they finished, and unsplit runs wasted 34% to 48% of generated tokens. Splitting tasks into short and long pools and routing long episodes to a dedicated low-latency serving lane brought wasted tokens down to 0.2% to 1.1%.

For full details on quantization-aware training, memory layouts, and throughput numbers, read the Base Labs [technical report](https://labs.baseten.co/articles/nibbling-open-source-post-training).

Nibbling was our attempt to see how much we could improve an already strong open-weight model using mostly open-source data, and how much of the efficiency gain would carry over to tasks we never trained on. Token savings held up well on unseen benchmarks, while accuracy gains showed up mainly on tasks similar to the ones we trained on.

Next, we'd like to train on considerably more environments. We've been generating software engineering tasks from our internal repositories, and to do this at a much larger scale we'd like to improve our auditing process and run it as part of the pipeline that generates the tasks. As part of this, we'd look to build our own versions of benchmarks such as Frontier Code 2 to better reflect the skills we're trying to teach the model.

Post-training a 594B model across long-horizon agentic tasks does not require a private single-cluster monolith. With clean environments and disaggregated infrastructure, smaller teams can train and evaluate their own models (and hopefully share the recipes when they do).

We hope the Nibbling [weights](https://huggingface.co/baselabs/nibbling) and [environments](https://huggingface.co/datasets/baselabs/nibbling-environments) are useful to anyone working on efficient RL. You can read the full report on Base Labs and [get started with Baseten's RL stack today](https://docs.baseten.co/training).
