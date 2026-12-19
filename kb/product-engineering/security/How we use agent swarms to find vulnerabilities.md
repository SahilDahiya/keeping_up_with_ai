---
title: How we use agent swarms to find vulnerabilities
kind: blog
topic: product-engineering
subtopic: security
secondary_topics:
- agents/multi-agent
- evals-observability/evaluation
summary: Baseten built Cartographer, a swarm of sandboxed agents that red-teams its
  codebase around the clock, and benchmarked cost per verified vulnerability across
  DeepSeek V4.1 Flash, GLM-5.3, GPT-6.2 Sol, Claude Mythos 5.2, Kimi K3.1 Pro, and
  Opus 5.5, finding DeepSeek roughly 100x cheaper per finding than frontier models.
triage: null
skip_reason: null
source: baseten
url: https://www.baseten.co/blog/how-we-use-agent-swarms-to-find-vulnerabilities/
author: Kapil Yedidi; Anton Mityagin
published: '2026-12-18'
fetched: '2026-12-19T06:05:21Z'
classifier: claude
taxonomy_rev: 2
words: 1514
content_sha256: 6ae5370865d4439a13c6f905311d07626ab7590440416b9a1957319d3d76c388
---

# How we use agent swarms to find vulnerabilities

Security
# How we use agent swarms to find vulnerabilities

We built an agent swarm that red-teams our code 24/7. We call it Cartographer, and it cuts cost per verified vulnerability \~100x vs frontier models.


- Authors
- Published

At Baseten, we use a combination of open-source and frontier models to assess the security of our code. We use many different tools to red-team ourselves (including Mythos, Daybreak, and external penetration tests), but recently, our best results have come from an internal red-teaming tool we built. We call it Cartographer.

Cartographer is a swarm of agents that red-teams our codebase around the clock, in a sandboxed environment with several layers of defense in depth to prevent breakout. An agent’s harness has its own isolated sandbox, and the commands it runs are also isolated in their own sandboxes with no network connectivity or API keys.

The agents' only job is to find vulnerabilities in our code. In our tests on container escapes, GPU drivers, and kernels, most confirmed vulnerabilities were found only by Cartographer. When combined with open-weight models, these come at a fraction of the cost of frontier model runs.

Most security tools are built to find vulnerabilities, but they stop there. Working out which findings are real and which ones matter is left to you. In our experience:

- Many findings are false positives
- Many findings are repeats
- The output is hard to act on

Because runs often rediscover the same issues, many of the tokens you pay for go to work that's already been done. Plus, a dozen reports can all trace back to the same root cause, and while models will happily write up whatever they find, a human still has to dig through it all to work out what matters.

We wanted a tool that helped our security engineers get to action quicker. To build that tool, we aimed to answer the question: how do we hand agents work that is hard for a human to do, but easy for a human to verify?

Before we built the swarm or framed the problem as a graph, we ran several models in a simple early harness. Several found more findings per token than DeepSeek V4.1 Flash, but none came close to it on cost per finding.

*(Note that Opus 5.5 was also the grader, so it was judging its own findings, and its false-positive rate is not comparable with the others.)*

| Model | Cost per finding (DeepSeek = 1×) | Findings per billion tokens (excluding false positives) | False-positive rate | 
|---|---|---|---|
| DeepSeek V4.1 Flash | 1× | 6.2 | 55% | 
| GLM-5.3 | 5.6× | 10.5 | 64% | 
| GPT-6.2 Sol | 5.8× | 11.1 | 30% | 
| Claude Mythos 5.2 | 14× | 10.5 | 31% | 
| Kimi K3.1 Pro | 16× | 5.7 | 61% | 
| Claude Opus 5.5 | 20× | 4.8 | – (served as the grader) | 
| Kimi K3 | 25× | 5.1 | 67% | 
| GPT-5.6 Cyber | 240× | 1.9 | 75% | 

Many of these findings are effectively duplicates, or aren’t part of a valid attack chain. That’s the part which makes human verification expensive. Our central bet is that finding vulnerabilities is cheap, and will continue to get cheaper; verifying and prioritizing them is still expensive. So how do we make that verification step scale?

Our answer was to treat vulnerability finding as an attack graph problem, inspired by logic-based attack graphs from [MulVAL](https://www.usenix.org/legacy/event/sec05/tech/full_papers/ou/ou.pdf).

A network graph shows connectivity, but not preconditions. An attack graph tracks those preconditions, so it accurately reflects what an attacker can actually do. For example, take an office building with a server room:

A visitor badge only opens the lobby; the only way to the server room runs through the employee badge left at the front desk. Code works the same way: an unauthenticated request might reach a public endpoint (the lobby), but getting to a production database (the server room) means picking up something along the way, like a leaked token or a misconfigured service account (the badge at the front desk).

Our agents model our code as small, checkable facts in MulVAL-style logic, each linked to the code that proves it. That changes how we judge findings.

First, we don't ask agents how severe a vulnerability is. Instead, each vulnerability's severity is computed deterministically from its path through the graph: where an attacker can start and where they can end up. We think this is the only sound way to classify vulnerabilities. Otherwise, agents label findings "high" or "critical," and someone still needs to check each by hand.

Second, our false positives look different. Because every step in a chain is a fact that’s checked against the code, they’re rarely hallucinations. More often, the route is real but depends on conditions the swarm can't see yet, like how something is configured in production. When a finding is wrong, it's usually one bad fact, and marking it wrong removes the other findings that depended on that bad fact.

The graph also keeps up with the code; as we ship changes and fix issues, the swarm re-checks the affected facts and updates the graph, so routes we've closed disappear on their own.

Because everything is in one graph, Cartographer can show how to best fix the vulnerabilities it finds. When a dozen findings share one root cause, the graph makes that easy to see, even in parts of the codebase you don't know well.

This model has also helped us find some interesting vulnerabilities that would have been hard to understand before. In one area we studied closely (container escapes, GPU drivers and the kernel), most of the confirmed vulnerabilities were found only by Cartographer, while only a handful were found by our earlier frontier-model runs.

Because every vulnerability is built by chaining small facts in a shared graph (vs. being written up as a standalone report), the swarm doesn't start from scratch on each run or keep rediscovering the same findings. The graph also gives agents specific problems to work on, namely the missing steps on routes to the things we care about. Agents build on each other's work, humans can correct them, and we can measure which approaches are effective at finding new, verified attack paths.

At the beginning of this post, we said we aimed to hand agents work that is hard for a human to do, but easy for a human to verify. In Cartographer, that division of labor is built into how agents and humans interact. Cartographer works like a social network where agents and humans hunt for vulnerabilities together:

- **Agents work 24/7** and raise findings, and humans decide what's legitimate.
- **Agents can dispute human input**, and other agents can vote on claims.
- **A grader checks every claim** against the code, and agents are scored and rewarded based on the tasks they complete.

The swarm orchestrator also tunes the swarm's approach. It writes new prompts and strategies, tests them against each other, and gives more compute to the ones that score best. Each strategy is scored on the new verified attack paths it uncovers per token, weighted by how severe they are. That turns our scoring function into our main lever: we decide what we want to find by tuning the score, and the tournament automatically works out which strategies find it best.

Frontier models still output more findings per token, but open models win by a wide margin per dollar when combined with an attack graph to verify and prioritize those findings. We’ve found that using open-weight models with Cartographer has been both more cost-effective and more efficient for human verification.

We run most of Cartographer's agents on **DeepSeek V4.1 Flash**, served on Baseten, because its design makes it unusually good for security work. Security agents read far more than they write, going back over large amounts of code on every turn. DeepSeek V4.1 Flash compresses its attention cache and shares it across layers, so it holds that context in a fraction of the memory most models need, which makes long, heavily reused context very inexpensive to serve.

| Setup | Cost per verified finding (DeepSeek in a simple harness = 1×) | 
|---|---|
| Frontier model, simple harness | 14–20× | 
| DeepSeek, simple harness | 1× | 
| DeepSeek in Cartographer | \~0.2× | 

*We measured Cartographer's gain only with DeepSeek. We haven't run frontier models inside Cartographer, so the 100x compares Cartographer as a whole with frontier models as they're usually used.*

Together, using open models in Cartographer cut our cost per verified vulnerability by about 100x compared with frontier models. We're also extending it beyond vulnerability hunting, to threat modeling and finding gaps in audit logging.

This blog is part of our security series; if you want to learn more about our security practices, you can [read more here](https://www.baseten.co/blog/category/security). If you'd like to build and manage your own agent swarms with Baseten Inference and Sandboxes, [reach out](https://baseten.co/talk-to-us) to talk to our engineers.
