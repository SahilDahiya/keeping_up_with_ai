---
title: Audited zero data retention for inference
kind: blog
topic: product-engineering
subtopic: security
secondary_topics:
- inference/serving
summary: 'Details Baseten''s zero-data-retention posture for inference, independently
  audited by Armadin: no persistent storage of prompts/outputs, KV cache held only
  in volatile LRU memory (with optional encrypted disk offload), and model weights
  cached via BDN and deleted after 24 hours or on request.'
triage: null
skip_reason: null
source: baseten
url: https://www.baseten.co/blog/audited-zero-data-retention-for-inference/
author: Kabir Sikand; Amir Haghighat
published: '2026-12-10'
fetched: '2026-12-11T06:08:16Z'
classifier: claude
taxonomy_rev: 2
words: 1279
content_sha256: 4bc56be0b14865ed9e2915cf9a199f4af4b20f1b0e67be055b7f22c0cc7cfb89
---

# Audited zero data retention for inference

Security
# Audited zero data retention for inference

Baseten's inference products are ZDR by default.


- Authors
- Published

Zero data retention (ZDR) is the hot topic in inference right now, and rightfully so. Customers send inference providers some of their most sensitive data and workloads. Often, this includes data from their own end-users. With agent-led attacks increasing the volume of breaches in the past months, companies have turned their attention towards exactly what data providers are processing, where it goes, and why.

At Baseten, we’re focused on providing inference that’s fast, reliable, and secure; we are not in the business of using customer data for anything beyond serving our customers’ workloads. That said, many of the performance optimizations customers have come to expect rely on data caching, particularly for reducing response latency and cold start time.

We’re committed to giving our customers control and transparency around our data practices, including what data could get cached, what purpose that caching serves, and how that data is protected. As part of that commitment, [Armadin](https://www.armadin.com/) completed an independent audit of our Model APIs product on December 9th, spanning serving path mapping, source code and infrastructure review, and live testing with marked prompts. You can access the full report [here](https://trust.baseten.co/resources?s=j9ay384dh5bk2157l0ev2&name=baseten-zdr-audit-report-2026-.pdf#6ae4d627c03d63e5c0cee4e2).  Our Dedicated Inference product is next, and we'll share the report as soon as we have it. This blog outlines our data retention policies and configurations.

Simply put, ZDR means the provider doesn’t write your data to persistent storage after necessary processing. For inference, that data could include inference inputs and outputs (or their derivatives), as well as model weights. The reasoning for ZDR is simple: a provider shouldn’t need your sensitive data for anything beyond serving the request quickly and efficiently.

That last point is where debate surfaces. What exactly is needed for fast and efficient inference, and what data retention does that include?

Three essential kinds of data pass through an inference platform:

- **Model inputs and outputs.** Your prompts and the model's responses, including files, images, audio, embeddings, and tool calls.
- **KV cache.** The key and value tensors a model computes as it reads a series of tokens. They’re derived from the input prompt and previous outputs (in the case of multi-turn conversations).
- **Model weights.** The parameters of a model. For custom and fine-tuned models, this is considered sensitive customer data.

Accordingly, across the industry you’ll see features like:

- [Prompt caching](https://docs.baseten.co/inference/model-apis/pricing-and-limits#cached-input-tokens), so you don’t pay for tokens that have already been computed.
- [Weight caching](https://docs.baseten.co/development/model/bdn), so deployments can cold start faster on fresh capacity.
- [Deployment logging](https://docs.baseten.co/observability/logs), so deployment failures can be debugged.

While the KV cache holds no actual prompt text, someone with both the KV tensors and the model weights could conceivably reconstruct the prompt tokens.

We take a careful stance toward working with each of these types of data to minimize storage and handling while preserving inference speed and efficiency.

| Data | Default | Details | 
|---|---|---|
| Model inputs and outputs | No retention | Baseten routes prompts to a deployment and routes outputs back to the caller. | 
| KV cache | Temporarily held in volatile LRU memory | LRU-based eviction scheme for optional disk offload. | 
| Model weights | Loaded on demand for each deployment | Optionally enable Baseten Delivery Network to cache weights and speed up cold starts. Encrypted at rest and deleted after 24 hours or upon request. | 
| Deployment logs | Stored for 30 days (no model input/output or weights) | Logs hold request metadata, plus anything the model code prints to stdout. Logs can be exported to customer infra. | 

For standard (synchronous) inference, Baseten does not log, record, or store your model inputs or outputs to persistent storage once the processing needed to serve your request is complete. Your prompt is processed in memory, the response streams back, and the payload is gone when the response completes. Our request and response path is designed not to write prompt data to a database, queue, or log line.

Baseten does temporarily cache KV state derived from your inputs in volatile memory on the serving node to make repeat requests faster and cheaper.

Customers using Dedicated Inference can choose to enable disk offload to increase hit rates. Disk offload allows the KV cache to store more intermediate state, increasing effective cache hit rates to lower latency and [decrease costs](https://docs.baseten.co/inference/model-apis/pricing-and-limits#cached-input-tokens). All disk offload entries are subject to a least-recently-used (LRU) based eviction pattern and are removed when the replica is torn down.

Model weights are loaded on demand from the target storage location (usually, a registry like Hugging Face or your storage buckets) during a replica’s cold start for any given deployment. Optionally, we can cache model weights if you turn on the [Baseten Delivery Network](https://docs.baseten.co/development/model/bdn) (BDN), which can significantly speed up cold start times for most deployments.

With BDN, weights are mirrored and encrypted in Baseten’s secure storage, and BDN’s caches also remove copies automatically after 24 hours without use. You can keep weights unreadable at rest with [“bring your own key](https://docs.baseten.co/organization/oidc#encrypt-weights-and-payloads-with-your-own-keys-byok)”, so your weights stay encrypted under a key in your key management service and are decrypted only on compute nodes.

We keep deployment logs for 30 days by default. They hold operational metadata like request IDs, timing, and status codes. Our serving code is designed not to log prompts or outputs (note: a customer’s own model code could feasibly print a request body, in which case it would end up in their logs). You can [export logs](https://docs.baseten.co/observability/logs) to your own backend over OTLP.

The KV cache makes inference faster and cheaper. Agent loops, for example, resend the same 50k to 100k tokens of context every turn. Instead of recomputing those tokens, a KV cache can reuse the attention state and free up compute capacity for only the bits that haven’t yet been processed. On a cache hit, you pay the [discounted cached-input rate](https://docs.baseten.co/inference/model-apis/pricing-and-limits#cached-input-tokens) on Model APIs, and your dedicated deployments achieve higher throughput.

Weight caching makes cold starts faster. Weights are large artifacts, and without a cache every cold start downloads them from the source again. Fast cold starts matter during scale-up: capacity catches up to traffic sooner, and you spend less time (and money) waiting on downloads.

At Baseten, weight caching is an opt-in behavior, because BDN is a setting in your deployment configuration. When disabled, we load weights at runtime from Hugging Face, your storage buckets, or [Baseten Training](https://www.baseten.co/products/training/). When enabled, BDN will store AES-256 content-key-encrypted copies of your weights (in our secure storage or your VPC) and stream them to the node on every cold start.

There’s more to Baseten than inference: [Training](https://www.baseten.co/products/training/), [Grid](https://www.baseten.co/products/grid/), [Sandboxes](https://www.baseten.co/products/sandboxes/), and everything needed to support your intelligence. Many of our customers train their models on Baseten, and in addition to helping them fine-tune models, we can train custom speculators to increase token throughput. We’ll have more information coming out on our data retention policies for these offerings and our other products in the coming weeks as well.

The defaults, configurations, and choices described in this post are captured as contractual commitments in our [Security Practices](https://www.baseten.co/security-practices/), which are incorporated into our customer agreements. ZDR now has its own home there: a dedicated [ZDR Policy](http://www.baseten.co/zdr-policy) that lays out what ZDR means, the features that retain data for a bounded time, and the choices you can make. The ZDR Policy forms part of the Security Practices and carries the same contractual weight.

You can find more of our security work [on our blog](https://www.baseten.co/blog/category/security) and in our [Security Center](https://www.baseten.co/security/). If your requirements are tighter than our defaults, or you have any feedback on our security practices, please [reach out](https://www.baseten.co/talk-to-us/).
