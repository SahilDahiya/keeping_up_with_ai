---
title: Run Kimi K3.1 Pro with inline safety monitoring
kind: blog
topic: evals-observability
subtopic: monitoring
secondary_topics:
- product-engineering/security
summary: 'Baseten deployed Goodfire''s activation-probe safety monitors for Kimi K3.1
  Pro: 10 probes screen model activations during inference and escalate flagged cases
  to a judge model, cutting FAR.AI''s universal jailbreaks from 138/1500 to 0 and
  flagging 99.9% of successful jailbreaks at only 1.2% compute overhead.'
triage: null
skip_reason: null
source: baseten
url: https://www.baseten.co/blog/run-kimi-k31-pro-with-inline-safety-monitoring/
author: Sai Maddali
published: '2026-12-07'
fetched: '2026-12-08T06:07:11Z'
classifier: claude
taxonomy_rev: 2
words: 598
content_sha256: e5e1f205ae37d3a5a5bf9d9d4c00efe47ac7eeaa4f700f7af86a4d256a9621ec
---

# Run Kimi K3.1 Pro with inline safety monitoring

Security
# Run Kimi K3.1 Pro with inline safety monitoring

We're bringing Goodfire's safety monitoring to Kimi K3.1 Pro, flagging unintended behaviors from model activations with minimal compute overhead.


- Authors
- Last updated
- Originally published

Open-weight models have reached frontier-level capabilities, but a lack of equally capable safety controls has prevented many enterprises from adopting them. Model safety depends on everything from [the hardware you run on](https://www.baseten.co/blog/how-we-secure-100-clusters-across-20-clouds/) to decisions made during inference, and we’ve been working with the team at [Goodfire](https://www.goodfire.com/) on [Project Beacon](https://www.baseten.co/blog/safe-open-models-baseten-goodfire/) to bring frontier-level safety monitors to open-weight models so any company can run them in production.

Today, we’re making [Kimi K3.1 Pro](https://www.baseten.co/library/kimi-k31-pro/) with Goodfire’s safety monitors available to deploy through the Baseten Model Library. This includes 10 monitors that detect misuse, unauthorized actions, misaligned behavior, and user safety by monitoring Kimi K3.1 Pro’s activations during inference, showing significant improvements over its built-in refusals (>99.9% of jailbreaks flagged, and universal jailbreaks cut from 138 to 0 in external red-teaming).

The engineering and AI leaders we talk to can usually name the behaviors they want to prevent. The harder question is how to recognize those behaviors across the range of requests their applications will see. For example, in a customer-facing app, that might mean understanding how the model responds to harmful requests. For an internal agent with access to company systems, it might mean assessing whether the agent stays within the authority it was given.

Goodfire’s probes assess and score these behaviors from the model’s internal activations during inference, giving teams a signal without having to enumerate the ways each behavior might show up in text or tool calls. That view into the model’s internal state can surface signs of harmful or unauthorized behavior before they become apparent in the outputs that conventional guardrails inspect. Teams can evaluate those scores alongside existing guardrails to decide where human oversight is warranted and what to monitor as usage grows.

Goodfire developed 10 frontier-level monitors for Kimi K3.1 Pro covering misuse, unauthorized actions, model misalignment, and user safety. In its internal evaluations, the monitors flagged more than 95% of violations across the tested misuse categories.

In a separate exercise, [FAR.AI](https://www.far.ai/programs#farlabs) conducted an external red team on the monitors. It initially tested 1,500 attack variants, finding 138 variants that met the criteria for a universal jailbreak. The Goodfire monitors reduced the number of universal jailbreaks from 138 to 0, and flagged 99.9% of all successful jailbreaks (missing only 33 out of 89,348). Goodfire's monitors perform as well as top frontier model safeguards under FAR.AI's leaderboard method (counting flagged responses as blocked).

Running a judge model on every request can make broad monitoring expensive. Goodfire’s cascade uses probes to screen traffic and reserves judge calls for cases that warrant a closer look. That gives teams a practical way to evaluate monitoring across a workload, including how much it catches, how much legitimate activity it flags, and how much it costs to run.

Goodfire measured running overhead of the monitoring system on ordinary traffic. Because the probes screen requests during inference and only escalate flagged cases to a larger judge model, the full misuse monitoring pipeline, including judge calls, added 1.2% compute overhead in Goodfire’s evaluation ([see the methods and results in Goodfire’s monitor card](https://static.goodfire.ai/kimi-monitors/goodfire_kimi_monitor_card.pdf)).

Existing Baseten customers can deploy monitored Kimi K3.1 Pro in one click [from the Model Library.](https://www.baseten.co/library/kimi-k31-pro/) If you’re new to Baseten and want to try activation monitoring on your workload, [talk to our engineers](https://www.baseten.co/talk-to-us/).

We are actively exploring bringing these capabilities to other model families like GLM and DeepSeek. If you’re interested, please [reach out](https://www.baseten.co/talk-to-us/).
