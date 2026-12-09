---
title: 'When agents call agents: what we''ve learned since fleming-1'
kind: blog
topic: product-engineering
subtopic: case-studies
secondary_topics:
- industry/trends
summary: 'Sierra reports production results from customers using its fleming-1 AI-caller-detection
  model since October: healthcare companies get about 4x more AI-agent phone calls
  than other industries, and 6 of the 10 companies with the most AI callers are healthcare,
  as provider-side and payer-side agents increasingly call each other directly.'
triage: null
skip_reason: null
source: sierra
url: https://sierra.ai/blog/ai-agent-call-detection
author: Ben Hadden; Alexander Young; Swathi Subramanian
published: '2026-12-08'
fetched: '2026-12-09T06:08:15Z'
classifier: claude
taxonomy_rev: 2
words: 987
content_sha256: b6b7f656cffa1a0e67d75778f16384faa2d91f630f01cffea47dfa7054a13741
---

# When agents call agents: what we've learned since fleming-1

# When agents call agents: what we've learned since fleming-1

A medical office assistant calls a health insurer to get a procedure approved for a patient. A few minutes later, an AI agent working for a billing company calls the same insurer to check on a claim. The insurer’s phone line can’t tell which caller is a person and which is an AI agent, so both wait in the same queue for the same human rep.

Most phone lines work this way: every caller gets the same treatment. As more agents make calls, that gets expensive. Reps spend their time on routine lookups that a system could answer directly. Agents sit through menus and hold queues built for people. And the business can’t set separate rules for AI callers, such as which requests they’re allowed to make.

In October we introduced [fleming-1](https://sierra.ai/blog/ai-agent-call-detection), a model that tells a business when the voice on the line is an AI, so each company can decide how to handle those calls. Our customers have started making those decisions. Here’s what we’ve learned, starting with healthcare, the industry that gets more AI callers than any other.

## Where AI callers show up first

Healthcare is where agents started calling agents. Provider offices and billing companies use AI to check claims, eligibility, and prior authorizations with payers, and more payers now use AI to answer. Healthcare companies on Sierra get about 4x more AI calls than companies in other industries. And within Sierra customers, six of the ten companies with the most AI callers are in healthcare.

![Visual of trends in AI calling for healthcare](https://sierra.ai/-/cdn/image?src=https%3A%2F%2Fcdn.sanity.io%2Fimages%2Fca4jck6w%2Fproduction%2Ff4458f015f424a403a38edd84eae3091bdec0116-1600x1000.png&width=3840&quality=75)

Many of these callers do legitimate work for real patients and providers. We know because we build both sides: the agents that answer for payers and the agents that call them for providers. Calls from agents are fine, but what needs fixing is a phone line that can’t tell them apart from a person.

## Start with the front door

The best phone call between two agents is the one that never happens. Agents need a way in that’s built for them.

For personal agents acting for a consumer, whether a patient or a shopper, that’s [Personal Agent Protocol](https://sierra.ai/blog/introducing-personal-agent-protocol) (Poppy), which reached v1.0 in November. The agent says who it is, the consumer decides what it can access, and the company decides what it can do. Business agents, like a billing company’s agent checking a claim, need the same thing. Today that means dedicated lines for approved AI callers. Next, it means agents connecting directly, with no phone call at all.

Some agents will keep calling the main number because it has always worked. When an AI caller dials the main number instead of using a dedicated line, Sierra handles it in three steps during the call: detect it, confirm it, and act on the company’s rules.

## Detect, confirm, act

**Detect.** Sierra checks how the caller sounds and what it says. Our fleming-1 model scores the caller’s audio during the call. When our team reviewed about 1,300 production calls, it was right 99% of the time it flagged an AI caller, and it caught 95% of the AI callers in the sample. The agent also reads the transcript during the call for signs the caller is AI, and companies can add their own phrases. Companies that already use a detection vendor can plug it in instead.

**Confirm.** When one signal isn’t enough, the agent keeps talking until the signal is clear. On one payer’s provider line, more than a third of the AI callers caught in the first week were found from what they said. Audio alone would have missed them at this particular organization.

**Act.** The company picks what happens next: tag the call and continue, keep AI callers from reaching a human, or end the call. That payer chose to keep AI callers from transferring, and built its agent to give them the answer they came for. The share of AI calls reaching a rep fell from about 50% to under 20%, and many of those calls were resolved without the need to transfer or call back. Providers and billing companies get answers faster than they did waiting for a person, and reps spend that time on the people who need them.

Companies set this up by enabling the Voice Bot Detection [Accelerator](https://sierra.ai/blog/accelerators) in Agent Studio. They choose how to detect AI callers, whether the agent asks a caller to confirm before acting, and what happens next. They can run detection in shadow mode first to see how many AI callers they get before changing anything, and [Ghostwriter](https://sierra.ai/product/ghostwriter) can connect the transfer rules across the agent.

![Image of bot detection Accelerator in Agent Studio](https://sierra.ai/-/cdn/image?src=https%3A%2F%2Fcdn.sanity.io%2Fimages%2Fca4jck6w%2Fproduction%2Fb8a9972fdb183d22146c3f6a8cd0340bb7441ed8-1920x1920.webp&width=3840&quality=75)

## When it’s our agent calling

Because Sierra’s own agents call payers on behalf of providers, they meet the same rules. Some payers prevent AI callers from reaching a human. Others accept AI calls only from approved callers and help them get what they need.

We think that’s right. So we’re working with payers, providers, and revenue cycle management companies to make sure that when a Sierra agent calls, it identifies itself and is recognized as an approved caller. One major national payer has already approved Sierra as a vendor on its dedicated line for AI callers. We hold our agents to the rule we recommend to every company: say what you are, and use the front door.

## What comes next

AI callers aren’t going away, and neither are phone lines. Companies that give agents a front door, and set clear rules for the ones that still call, will serve both people and agents better. This way, the medical office assistant doesn’t have to wait in the same line as the billing company’s AI agent.

To learn more about what we’re seeing with personal agents and how to best position your company, [contact us](https://sierra.ai/learn-more).

![Diagram of AI calling in Sierra](https://sierra.ai/-/cdn/image?src=https%3A%2F%2Fcdn.sanity.io%2Fimages%2Fca4jck6w%2Fproduction%2F9a4e0ace11823cebee513166b36b2a83339c5661-1600x1000.png&width=3840&quality=75)
