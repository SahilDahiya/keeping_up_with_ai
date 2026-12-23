---
title: How we build (and build for) internal agents at Baseten
kind: blog
topic: product-engineering
subtopic: case-studies
secondary_topics:
- agents/harness
- evals-observability/evaluation
summary: 'Baseten''s lessons from building internal, event-driven agents for its sales/FDE
  org: ETL unstructured Slack/incident.io data into BigQuery before agents query it,
  layer Data -> Reporting/Evaluation agents behind a shared least-privilege API (via
  an MCP gateway), and treat prompts and evals as the product with golden examples
  and regression suites.'
triage: null
skip_reason: null
source: baseten
url: https://www.baseten.co/blog/how-we-build-and-build-for-internal-agents-at-baseten/
author: Alex Ker; Ben Levitt; Zak Keener
published: '2026-12-22'
fetched: '2026-12-23T06:06:06Z'
classifier: claude
taxonomy_rev: 2
words: 2048
content_sha256: d043c38b07d6bcf415232d51bc4fa980e24cb9bf8e4def6508c953dbc684350d
---

# How we build (and build for) internal agents at Baseten

# How we build (and build for) internal agents at Baseten

How we build proactive, event-driven internal agents for operations, and lessons for building yours.

- Authors
- Published

![How we build (and build for) internal agents](https://www.datocms-assets.com/104802/1797953800-title-with-art-blog-1600x840-6.png?auto=format&w=1600)

We’ve all embraced a new token diet. When we use agents, our attention is filled with unfiltered tokens that aren't well suited to human processing. This explosion of output demands a new way of working and a new system to support it.

This focus on high-quality, relevant tokens is already happening in code. Because the bottleneck is no longer mass code generation but effective code verification, teams are building agent orchestration systems to solve this.

We previously discussed this change, which we called a “[depot](https://x.com/thealexker/status/2085808354660647405)”: an interface that helps denoise pings and directs your attention where it is most needed. Engineers also predicted that an interesting question now is how to create great [workspaces for collaborating with agents](https://x.com/trq212/status/2122438326431154210). But in addition to engineering, there’s an emerging need to create general agent factories. Specifically, factories for non-engineering internal agents will become ubiquitous as teams make their operations efficient at scale.

We’ve been actively building internal agents that fit this bill for our sales and forward-deployed engineering teams, covering all parts of the sales and customer lifecycle. Over the last few months, we created an internal software product that both uses agents and is designed to be used by agents to help us stay on top of ongoing projects, surface telemetry, and scope new features. In this series, we'll share lessons and general principles we’re learning along the way on building event-driven, proactive agents that deliver the highest information density to our team. We hope they inspire you to think more critically about agents when building your own.

## Lesson 1: Organize your data pipeline and own your source of truth

A big part of the job for account executives, solutions architects, and forward-deployed engineers at Baseten is staying on top of what’s happening across their customer accounts. However, staying attuned to everything in Slack, Notion, and other data sources plus holding it all in your head as a background process is very costly. You can spend all day reading Slack threads only to uncover a few actionable bits of information that you then still need to prioritize yourself. Without the proper agent infrastructure, you're stuck in reactive mode hunting for what to do.

Our first step was to build traditional data pipelines to ingest this information into our own data warehouse in BigQuery. From there, we built our first category of agents, Data Agents, to distill unstructured information from Slack and incident.io into a structured timeline of meaningful events for each customer.

For unstructured data like this, you will always need an upstream agent that enriches information and deposits it into an intermediate store for the downstream agents to act on. LangChain calls this the [Knowledge Factory](https://x.com/hwchase17/status/2124181216719151585), transforming scattered documents and experiences into useful context for future retrieval. You can find a similar event-driven approach to create persistent, proactive agents discussed in [Mintlify’s Elo](https://x.com/handotdev/status/2132548815358149086) launch.

In addition to creating timelines, there are a couple of other reasons why the data warehouse is important from a technical perspective. First, with the emergence of MCPs connected to APIs, you might be tempted to call them directly whenever an agent needs data. But MCPs still depend on external factors, such as outages and rate limits, that affect your agents. For example, the Slack API rate-limits most methods to 20 or 50 calls per minute, a limit your agents would hit after fetching complete history for a single busy channel. After all, you're at the mercy of constraints set by someone else. The answer to this problem is to do the same thing companies have been doing for years—extract, transform, and load (ETL) data from these sources into your warehouse so you own the source of truth for agent queries that scale.

The second reason to invest in your warehouse is to enable better search for downstream agents. Rather than being restricted by the methods an API allows, agents can use exact SQL queries and semantic search over embeddings to retrieve precise information in the form you define. In particular, when we maintain a mapping between various data sources, agents can freely compose new artifacts by referencing the preexisting, well-defined schema rather than deriving it during execution.

Lastly, many data sources mean there is enough unstructured data to exhaust a model’s context window many times over. Even as context windows grow, the economics of repeatedly performing the same analysis across thousands of agent runs are difficult to justify. By maintaining a shared timeline of meaningful events for each customer, our Data Agents do much of that work once on behalf of every downstream agent. Future queries can pull from the previous results.

## Lesson 2: Build a shared API, but design different interfaces for human and agent interaction

Once Data Agents have distilled the raw information in BigQuery into an enriched and structured timeline of events for each customer, other agents can use that timeline to do higher-order tasks. We broadly group these downstream agents into two categories:

- Reporting Agents deliver high-level reports and summaries on a regular cadence to stakeholders who can't always dig into the details within the entire history and context.
- Evaluation Agents score accounts and notify AEs and FDEs about the specifics that need their attention.

We tend to think of the data pipeline around agents as an inverted pyramid. Data Agents compress the raw sources, which feed the Evaluation and Reporting layers. The subsequent layers produce a daily digest, overview dashboards, and feature key signals such as health scores that the humans monitor closely. The base volume of unstructured information condenses into successive layers after reasoning and logic are applied.

While we build this intelligence by working our way down the funnel, we generally consume it in the opposite direction. Generally, we found that sharing the best bits of information with the human context window and the agent's context window has quite a bit in common. Both benefit from being able to develop a high-level understanding of a customer’s engagement with Baseten and investigate the details as needed.

At every layer, provenance is critical. In other words, when humans use information from agents, they should be able to easily trace it back to the original message or event for debugging. Without grounding, users lose trust in agents, because it's hard to locate where things went wrong in a lengthy reasoning and tool-use chain. Traces also give our internal agents team a way to improve the harnesses themselves and avoid similar pitfalls in the future, for example by adding guidance to the system prompt.

The display of information, including metrics and failures, is a delicate balance. Because tokens are cheap to produce and render in a frontend interface or a many-page report, we advocate for the minimum set of actionable to-dos and metrics that tell our account and forward-deployed engineering team how to best allocate their time. It turns out to be remarkably easy to build a system that saves someone hours of work but hands them an hour of reading to make sense of what happened.

The distilled representation of our Internal Agents dashboard ultimately reduces context switching between different applications and time spent on information gathering. When creating your own dashboard for operating many agents, the heuristic is to build towards the highest signal-to-noise ratio interface *for your team*. This can be done by closely observing daily work or even electing the most agent-forward people on the team itself to spin up workflows that can be turned into simple agents.

In addition, to make these downstream agents effective at extracting precise and reliable information from the warehouse, we engineered every call to be made using an API, which enforces standardization and consistency across calls.

The API is flexible enough to accommodate different preferences. Some team members prefer a graphical interface, such as a web application, for a visual representation of the data. Others want to own the experience, using their agents and preferred tools to generate their own artifacts. Specifically, they could prefer to interrogate data sources directly through their own harness, like Pi or Deep Agents. In either case, the core principles of sound engineering have not changed. The way agents extract benefits from the consistency provided by an API is just like that of human developers. Most importantly, we believe in empowering everyone with the options to interact with agents the way they would like, either through the CLI or a predefined web interface.

Lastly, it is extremely important to create agents with distinct identities and explicit (least-privilege) permissions for security. Beyond the security case for giving agents the fewest tools and the least access possible, MCPs and tools can [contribute to higher costs and latency](https://www.baseten.co/blog/deferred-tool-loading-without-changing-model-harness/). We advise using the minimum set always and adding them as needed. We use an MCP gateway (Runlayer) to help manage this and maintain per-team controls.

## Lesson 3: Treat prompts and evals as the product

When building an agent, it’s worth taking inventory of all the places you’re giving it instructions. This includes your system and user prompts, skill files, tool descriptions, and even the descriptions of individual fields in your structured output schemas.

In software engineering, we've always been relying on deterministic guardrails like tests, type checking, automated code reviews, and our ability to verify that the software does what we intended, without necessarily reading every line of code ourselves. When building agents responsible for important business functions, however, we think you should personally read and review every word of every change to that agent-facing text as they encode the unique aspects of your company no system can validate for you.

When you’re starting out building agents, we recommend sitting down and doing *the job of the agent* yourself first. Write five to ten “golden examples” of the output you’d want from the agent. Alternatively, you can pull them from historical cases where someone at your company handled things particularly well. Use these examples to work backward through how you want to build your agent, what context and tools it needs, and how to give it the right judgment in specific situations.

As your agents evolve, evals become the most important lever for quality. We maintain a growing dataset of evaluation cases drawn from real usage, edge cases, and feedback from our teams. Wherever possible, we deconstruct complex expected behavior into simpler cases with binary answers that can be evaluated programmatically or by an LLM judge. In addition, when updating our agents, we built regression tests against this dataset to verify that we’re improving the behavior we set out to change while preserving the behavior we’ve come to rely on to the maximum extent. Everything around the model—the initial prompt and final verification—is how you can exercise your domain knowledge to steer and improve the agent consistently. We’ll go deeper on how we do this in a later blog.

## Takeaway

Every company is now building a [verification factory](https://x.com/ccatalini/status/2123426576197149105), not just for engineering. Building internal agents is no different. Creating a robust set of well-adopted and frictionless agent teammates is difficult. Increased production usage means better signals around your agents to improve. [Deterministic tools](https://x.com/poteto/status/2130046873268334977) that run pre- and post-production further smooth out the edge cases of your agent. Your role is largely creating evals around what good looks like for your business, and refining your prompts or models via fine-tuning to reach that bar.

For an agent to actually be well-liked and used, find the most tedious, repetitive actions for specific roles and encapsulate them in workflows. These actions often involve information gathering and heavy context switching. A unified dashboard gives your team one place to make decisions and act on them more efficiently.

Building internal agents will be necessary for any company. We are at the beginning of creating proactive dashboards and depots for agent collaboration, built around a meaningful abstraction defined by real work, which can also surface granularity when required. What is not going away is the fact that orchestrating intelligence effectively will always involve the wrangling and organization of messy data, and an interface to deliver the right information to humans and other agents.
