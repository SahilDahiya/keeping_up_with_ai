---
title: How many GPUs does reinforcement learning take?
kind: blog
topic: models
subtopic: reinforcement-learning
secondary_topics:
- infra-platform/gpu-clusters
- infra-platform/cost
summary: Walks through napkin-math GPU fleet sizing for RL post-training (trainer/orchestrator/inference/sandbox
  rollout loop, GRPO over 1024 rollouts), then shows how switching a GLM 5.3 full
  fine-tune from synchronous to async RL cuts the required fleet from 536 to 224 B200s
  (-58%) by trading rollout latency for decode throughput.
triage: null
skip_reason: null
source: baseten
url: https://www.baseten.co/blog/how-many-gpus-does-reinforcement-learning-take/
author: Philip Kiely; Paras Stefanopoulos
published: '2026-12-22'
fetched: '2026-12-23T06:06:03Z'
classifier: claude
taxonomy_rev: 2
words: 1722
content_sha256: 70c27d00e7e6b5ec00acb3b5fc1be923d10ec66a4c3d21e269f849e915574f80
---

# How many GPUs does reinforcement learning take?

# How many GPUs does reinforcement learning take?

Learn how to estimate the GPU fleet size for a post-training run with napkin math to build intuition for order of magnitude costs and sizing.

- Authors
- Published

![How many GPUs does reinforcement learning take?](https://www.datocms-assets.com/104802/1797973060-title-with-art-blog-1600x840.png?auto=format&w=1600)

Post-training a model takes a lot of GPUs. Figuring out roughly how many GPUs depends on a number of factors including:

- **Model size:** The parameter count of the foundation model being post-trained.
- **Task complexity:** The input and output sequence lengths, number of turns, and number of tool calls to complete a task in the RL environment.
- **Step time:** How often the trainer generates a new policy (an update to the model weights).
- **Batch size:** The number of tasks and the number of rollouts per task required for each step.

The total cost of an RL run, measured in GPU-hours, is the number of GPUs in the fleet multiplied by the amount of time the post-training job runs.

A full fine-tune of a model can take thousands of steps end-to-end, though as a researcher you generally want to see about fifty steps before you can understand whether or not a given run is moving in a productive direction. Step time and batch size vary run-to-run to strike the right balance between throughput and interactivity.

This post is designed to give you a conceptual framework for understanding how to estimate the size of a GPU fleet required for a post-training run. We’re doing napkin math for order of magnitude estimation and building intuition, not rigorously sizing runs. This article covers the math behind figuring out how many GPUs you’ll need for a large-scale RL run, presents calculators for sizing your own fleet, and explains how async RL dramatically reduces fleet size and improves post-training economics.

## Mapping a single rollout

An RL environment contains thousands of tasks. For each step, a small subset of tasks are selected, and each task is run through multiple trials. For example, one step could be 64 tasks with 16 attempts at each task for a total of 1024 rollouts. Using an algorithm like GRPO, the range of outcomes across these tasks informs the next policy, or version of model weights.

This process relies on four components:

- **Trainer:** Updates the model weights from scored rollouts, producing the next policy.
- **Orchestrator:** Runs the harness and operates the RL environment.
- **Inference:** Produces tokens using a given policy of the model.
- **Sandbox:** Execution environment for tool calls.

A single rollout moves between the orchestrator, inference, and sandbox in a loop before reporting results to the trainer.

Note that the tool calls do not go from the inference directly to the sandbox, instead taking a round trip through the orchestrator. Using the orchestrator as an intermediary is important to protect against reward hacking. The sandbox only receives a single tool call, the inference layer only receives the response, and the harness gets to check the data flowing in each direction.

In our synchronous RL paradigm, under our current assumptions, we need every rollout to finish in ten minutes, with 1024 rollouts running in parallel for a single step.

## Estimating the GPU fleet

Both the trainer and the inference system require GPUs. To figure out roughly how many, run small-scale jobs and tests to observe hardware capabilities for your specific workload.

To estimate required compute, we compare the hardware capabilities to the demands of the RL run. You can plug numbers for your run into this calculator.

Below, we’ll walk through the math from the video which uses the following assumptions:

- **Model:** GLM 5.3
- **Tasks:** 200K tokens on average with a 4:1 input:output split and \~100 tool calls per task that take \~5 seconds per tool call
- **Batch:** 64 tasks with 16 rollouts each, GRPO
- **Step time:** 10 minutes
- **Hardware:** NVIDIA B200 GPUs in DGX-style 8-GPU nodes

This is illustrative data for a full fine tune for a generalized computer use agent. In practice, you’d derive these numbers by experimentation on smaller training runs and inference benchmarks.

### Trainer GPU count

We’ll assume that, from experimentation, we determined that each B200 chip can process around 4,000 tokens per second for training.

```text
1024 rollouts * 200K tokens/task = ~204.8M tokens
204.8M tokens / 10 minutes = ~341.3K tokens/second
341.3K tokens/s / 4k tokens/s/chip = ~85.3 chips
```
While we’re doing napkin math by the chip, infrastructure is allocated by the node, so we’d expect to use 88 chips (11 nodes) for training based on this estimate. In practice, it’s more likely to be 12 or 13 nodes to give some extra headroom.

Before we can confidently accept this estimate, we have to make sure that we have enough memory, not just enough token throughput. Full fine-tuning with Adam optimizer in mixed precision takes \~16 bytes per parameter of memory, meaning we’d need:

```text
750B parameters * 16 bytes/param = ~12 TB
12 TB / 180 GB/chip = ~67 chips
67 < 88, no memory issues expected
```
Again, we’d need some headroom for storing things like activations, and this doesn’t account for optimizations like offloading certain data to CPU memory. What’s important is that the original throughput-based GPU estimate covers the required memory.

### Prefill GPU count

Let’s assume that we can reach 10,000 tokens per second per chip effective throughput on prefill, which we would verify by experimentation. This number seems remarkably high, but as we are running RL we have complete information about the KV cache and routing to achieve near-perfect KV cache hit rates.

```text
1024 tasks * 160K input tokens/task = ~163.84M tokens
163.84M tokens / 600 seconds = ~273K tokens/second throughput
273K tokens/s / 10k tokens/s/chip = ~27.3 → 32 chips
```
Assume a disaggregated inference setup, and prefill consumes a relatively small percentage of the total compute.

### Decode GPU count

Decode is the primary limitation on overall rollout speed.

To finish in ten minutes we need to run both inference and sandboxes. Computer use tasks like running code or rendering an object in Blender can take a long time in a sandbox. In our example, we’re doing 100 calls at 5 seconds each, taking 500 of the 600 seconds allocated to the rollout. Discounting prefill time as negligible due to caching and disaggregation, we have 100 seconds for decode. This means decode must be extremely fast.

`40k output tokens / 100 seconds = 400 tok/sec`
Let’s assume we got a per-chip throughput of 165 tokens/sec at this speed from experimentation.

```text
1024 tasks * 40K tokens/task = ~40.96M tokens
40.96M tokens / 10 minutes = ~68.27K tokens/second throughput
68.27K tokens/s / 165 tokens/s/chip = ~413.7 → 416 chips
```
Decode is by far the dominant factor in our compute needs. But the reason we need so many chips is we are running extremely latency-tuned deployments to hit the rollout time limit of ten minutes. This means that each chip gets poor throughput and we are using extremely expensive tokens for what should be a throughput-first batch job.

## Saving money with Async RL

So far, our training run requires a lot of GPUs because of the decode phase. Finishing each step in just 10 minutes requires a high degree of interactivity, sacrificing throughput to get low-latency output tokens.

Let’s revisit our initial assumption of a ten-minute step time. Based on this, we concluded that each rollout must also run in ten minutes or less. This synchronous paradigm locked us into expensive tokens.

Async RL reorients the thinking around rollout time. Instead of thinking about the latency of each rollout, we think about the total throughput of rollouts. By running more, slower rollouts, we’re still able to deliver a thousand rollouts in ten minutes for each step, but each rollout runs with more efficient high-throughput tokens.

The tradeoff is that async RL requires off policy learning. The policy updates multiple times during the rollout, and the inference picks up the new weights via a fast delta weight sync. While the signal from the rollout spans multiple policies, it is still useful for training.

This is in almost all cases a worthwhile tradeoff due to savings. With each GPU achieving a higher throughput, we complete a training run in the same wall clock time with a substantially smaller compute fleet.

In our example, the compute savings are around 60%.

| Value | Sync | Async | 
|---|---|---|
| Decode speed per rollout | \~400 tok/s | \~25 tok/s | 
| Decode throughput per chip | \~165 tok/s | \~700 tok/s | 
| Decode chips | 416 | 104 | 
| Total B200s | 536 | 224 (−58%) | 

The median rollout would now span around four policies and take about 35 minutes each, but with nearly four times as many rollouts in flight, the throughput stays constant.

Async RL is even more effective in the real world than modeled here. All of our math has been on a P50 basis, while real RL runs have long-tail rollouts that take far longer than the median. With Async RL, these long rollouts don’t hold up batches. And over the course of a full RL run with thousands of steps, we can accept a decent degree of off-policy learning without losing quality.

## Frontier-grade post-training on Baseten

Traditional training infrastructure looks like a single large cluster of GPU nodes with InfiniBand interconnect. RL benefits from a more distributed setup, allowing greater scale and flexibility in post-training infrastructure.

Baseten’s infrastructure platform includes every primitive for operating large-scale post-training runs:

- **Training Jobs:** Dedicated clusters for running the trainer and orchestrator.
- **Managed Rollouts:** Complete [rollout infrastructure](https://docs.baseten.co/rl-rollouts/overview) including scalable multi-cloud inference for policies, [fast delta weight syncs](https://www.baseten.co/blog/the-fastest-delta-weight-syncs-in-the-world/) with 50-1000X compression using XOR, policy updates over [BDN](https://docs.baseten.co/development/model/bdn), and support for custom architectures with SGLang.
- **Baseten Sandboxes:** Execution environments with strong hardware isolation, managed networking, and \~25ms resume times, massively improving utilization.
- **Baseten Environment Network:** A group of [highly vetted RL environment companies](https://www.baseten.co/blog/introducing-the-baseten-environment-network/).

At Baseten, we have the privilege to operate post-training infrastructure for a number of leading labs and AI-native product teams. Our Base Labs team recently demonstrated this infrastructure in action with [Nibbling](https://www.baseten.co/blog/nibbling-open-source-post-training-of-inkling-2-small/), a full fine-tune of Inkling 2 Small. If you’re working on post-training, [contact us to get access to our post-training infrastructure](https://www.baseten.co/talk-to-us/).
