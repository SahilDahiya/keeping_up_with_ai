---
title: 'How We Built Deputy Agent: Cresta''s Long-Running AI Agent for CX Operations'
kind: blog
topic: agents
subtopic: harness
secondary_topics:
- product-engineering/case-studies
summary: Cresta describes the architecture behind Deputy Agent, a long-running back-office
  agent that pauses and resumes across async, multi-day workflows triggered by conversations,
  human agents, or system events. It covers human-in-the-loop approval design, splitting
  work between deterministic code and LLM reasoning, and building workflows via Cresta's
  internal Conductor tool from discovery notes, SOPs, and system inventories.
triage: null
skip_reason: null
source: cresta
url: https://cresta.com/blog/how-we-built-deputy-agent
author: Demi-Shay Baker
published: '2026-12-01'
fetched: '2026-12-02T06:08:22Z'
classifier: claude
taxonomy_rev: 2
words: 1962
content_sha256: 56550006a1b373e84a41b2f87dc4ad57ad5605981b92222feb7fe9c27eba2cf2
---

# How We Built Deputy Agent: Cresta's Long-Running AI Agent for CX Operations

At some point, every frontline agent, human or AI, says the same thing: "I've opened a case for you. Someone will follow up in three to five business days."

For most CX automations, that sentence is the finish line. For the customer, it's the start of the wait.

Take a billing complaint where a customer calls their internet provider because their current month's bill is three times last month's. The frontline agent captures the details, opens a case, reads back a reference number, and the call ends well. Then the case goes somewhere. Account history has to be pulled from one system and the charge reviewed in another, a credit needs approval, the system of record needs updating, and someone has to tell the customer the outcome.

Each step belongs to a different team, on a different system, on a different timeline, and the customer sees none of it.

We call this stretch a big black hole, where you as a consumer no longer have visibility.

Cresta has spent years on the first half of that story with [AI Agent](https://cresta.com/ai-agent) and [Agentic Assist](https://cresta.com/agentic-assist).

AI Agent talks directly with customers over voice and chat and resolves requests on its own, while Agentic Assist works alongside human agents, listening to the live conversation and giving real-time guidance and next-step help. Either way, the conversation happens on Cresta, so we already know a complaint happened, who raised it, and what was said.

[Deputy Agent](https://cresta.com/deputy-agent) is built to take the second half: pick the work up out of the conversation and carry it to completion through the back office. That meant building an agent whose unit of work is a case rather than a session, something that can run for minutes or weeks, reach into the customer's systems, and bring a person in at the points the business chooses.

Making an agent like this dependable at scale and useful across different back office workflows took a lot of deliberate design. Here’s how we navigated it.

## **Built for the Three Ways Work Starts**

Every AI agent we built before Deputy starts when the customer reaches out and ends when they hang up or close the chat. Everything it needs is in the transcript or one system call away.

Back-office work doesn’t behave like that.

The back office is typically where long-running tasks start and end, and they often sit waiting on a document, another team, an approval, or a date.

So the first design decision was that Deputy wouldn’t be tied to a conversation at all. It can start from one, but it doesn’t need to.

Deputy intakes a workflow in one of three ways:

1\. **A workflow kickstarts automatically during a live conversation.** Deputy works alongside a human agent through Agentic Assist; it listens ambiently to the conversation, and when it detects a condition the business has defined, it triggers the right workflow.

Those conditions are evaluated by an orchestration engine built on LLM intent recognition, and it works in two modes. Deterministically, where the business defines the intents in Opera, Cresta's AI workflow orchestration engine, and a matched intent starts the workflow. And probabilistically, where open intent detection listens to the conversation and recognizes a triggering condition that no one defined ahead of time.

Either way, the same engine that already evaluates every Cresta conversation decides when Deputy starts in a call.

**2. A human agent  launches a workflow from their Agentic Assist panel.** Deputy then gathers what it needs and carries out the operational steps while the agent stays focused on the customer.

**3.  The workflow gets triggered by a system event, a queue item, a document, or a schedule.** No conversation is needed to start the work or finish it.

![How Deputy works](https://cdn.prod.website-files.com/67feba4d16c14d85f1696c4f/6b0f11273deb8e41a9345114_45c51f01.png)

In every case, the workflow has to keep going after the trigger is gone. Deputy runs synchronously inside a conversation when the work can be done in the moment, and asynchronously when it can't.

Deputy will wait and pause, because it's waiting for inputs from some other place for it to then continue towards the next step within the workflow. When the information arrives, the approval is given, or the condition is met, Deputy resumes from where it left off. If a required record is missing, it completes the steps it can and picks up the rest once the requirement is satisfied.

The test of all of this is whether the customer ever has to come back; historically, people have had to call a second time because they don’t know where their request stands.

Deputy removes that reason by making the customer update part of the workflow itself. It already knows who asked and what was promised, so when the work is done, the outcome goes back to the customer without anyone having to remember to send it.

## **Where People Fit in the Workflow**

The second decision was deciding when and how people fit into a workflow.

That's a design-time choice, made step by step for each workflow and each customer.

When we co-design a Deputy use case, we begin by proposing the fully-automated version: "Here's how we think that this Deputy use case should work if you were to take humans out of the loop." Starting from full automation means every human touchpoint then becomes a choice someone made on purpose.

We then walk through the workflow step by step and decide where Deputy acts on its own and where it routes a decision to a person.

The human-in-the-loop design for each workflow specifies the approval points, who reviews, what the reviewer sees and provides, and what Deputy does after each decision.

The business defines the boundaries with rules to decide which actions happen automatically, which wait for review, and who can intervene along the way. When a decision does need a person, Deputy brings them the case details and supporting evidence in one place, so they can decide without reconstructing the case across systems. Their approval is recorded as a step in the workflow, and a person can be brought in at any step without the whole process falling back to manual.

Everything Deputy does, and every approval it waits on, is recorded in an audit trail. Operators can see which workflows are running, what step each one is on, what actions Deputy has taken, and where someone needs to step in.

## **Open to Every System Where the Work Lives**

Back-office work lives in systems of record, ticketing tools, payment processors, document stores, spreadsheets, and inboxes. Deputy has to work across all of it, so it’s CCaaS-neutral and software-agnostic.

![How Deputy works with different tools](https://cdn.prod.website-files.com/67feba4d16c14d85f1696c4f/6b0f11273deb8e41a9345117_6139bb52.png)

Deputy performs the reads, calculations, decisions, communications, approvals, and write-backs a workflow requires inside the customer's own environment, without forcing the business to rebuild its operations around a single application ecosystem.

Getting there starts with understanding the operation as it actually runs. Before a workflow is built, we inventory every system it touches and map the current state: where the work starts, which teams and tools it passes through, where it waits, and where people are manually carrying information from one screen to another.

Then we work with the customer to rethink the workflow, not just automate it. Many back-office processes have run the same way for years, and nobody chose the current version so much as inherited it.

Legacy systems, exceptions that quietly became permanent, and manual steps that were only meant to be temporary pile up until the complexity stops being visible to the people living with it. A workflow that has been stable for years isn’t necessarily the best way to do the work.

Before Deputy runs an SOP, we walk through it with the people who do the job, ask why each step exists, and take out the handoffs and re-keying that were only there to bridge gaps between systems and teams. Deputy then runs the workflow the business wishes it had, not the one it inherited.

Connecting Deputy to those systems is the part of the build we're pushing hardest to make faster. Today, Deputy works through the connections a business opens to it, and a workflow can go live on the systems that are reachable now and expand as more of the stack comes online, at whatever pace the business sets. Each system that opens up extends what Deputy can take on.

Looking ahead, we’re experimenting with computer-using agents: models that can operate an application through the same interface an employee uses, so Deputy can work in systems that were never built to connect to anything else. Every back office has a few of those, and they are usually where the most manual work hides. As that capability matures, the distance between agreeing on a workflow and running it in production gets shorter, and the question of which systems Deputy can reach becomes a question of which systems the business wants it in.

## **Built With Conductor**

Deputy workflows are built by our engineers with [Conductor](https://cresta.com/blog/cresta-conductor-the-agent-for-ai-agent-development), the developer-native environment we use to build, test, and evaluate Cresta AI Agents. Conductor encodes what we have learned from hundreds of enterprise agent deployments, and building Deputy there means every Deputy workflow starts with that.

It’s also easy to discover where Deputy should start.

Because Cresta already sits on every conversation and every agent desktop, the signals that point to a broken back-office process show up before anyone files a request for automation. For example, [AI Analyst](https://cresta.com/cresta-ai-analyst) can surface customers who had to contact the business twice about the same issue because a promised callback never happened. Desktop Analytics can show agents spending an unreasonable share of their day inside one application, which usually means a process is being carried by hand between systems.

From there, we work with the customer to design the workflow. That produces what Conductor needs: discovery notes, standard operating procedures, business rules, and a system inventory. These become an approved blueprint that defines the workflow’s goal, steps, human touchpoints, systems, and completion criteria. Conductor then generates the prompts, configuration, tools, and code to run it, and the workflow is tested and evaluated there before it goes live, with the engineer in control of the final implementation.

The prompt-versus-code question is sharper for a long-running agent than for a conversational one.

For example, looking up an account, applying an approval threshold, or writing to a system of record has to happen the same way every time, across a workflow that might pause for a week in the middle. Those steps belong in code. But interpreting a customer's document, recognizing which workflow a conversation calls for, or drafting the outcome message is work for the model.

Conductor helps our teams make that split on purpose, putting each part of the workflow in the layer where it’s most reliable.

## **One Platform, One Context**

Deputy can carry a request from the conversation to completion because it sits on a platform that already understands the customer.

Cresta AI Agent handles customer conversations, Agentic Assist supports human agents in real time, and Conversation Intelligence understands what customers want and why. Deputy sits on that same foundation, so when it picks up a workflow, it already knows what the customer asked for, what was promised, and what happens next.

That shared context closes the loop. The complaint captured on the call becomes the case Deputy carries through the back office, and the outcome Deputy produces becomes the update the customer receives, without anyone re-keying details between systems or chasing a status.

As a result, customers stop calling back to ask what happened, teams get capacity back, and every workflow Deputy completes is traceable from the conversation that started it to the write-back that finished it.

Learn how Deputy Agent can transform your CX operations by [requesting a demo](https://cresta.com/request-a-demo).
