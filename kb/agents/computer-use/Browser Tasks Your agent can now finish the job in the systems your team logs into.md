---
title: 'Browser Tasks: Your agent can now finish the job in the systems your team
  logs into'
kind: blog
topic: agents
subtopic: computer-use
secondary_topics:
- product-engineering/security
- product-engineering/case-studies
summary: Sierra's Browser Tasks let agents complete work in UI-only systems (internal
  admin tools, partner portals) by running scripted or agentic browser automation
  in an isolated per-task cloud browser, invoked as a regular tool call; access is
  scoped to an approved site list and allowed actions, every step is audited, and
  Ghostwriter builds/maintains tasks from an SOP, screen recording, or short description.
triage: null
skip_reason: null
source: sierra
url: https://sierra.ai/blog/browser-tasks
author: Raymond Mo; Elaine Tran
published: '2026-12-15'
fetched: '2026-12-16T06:05:49Z'
classifier: claude
taxonomy_rev: 2
words: 693
content_sha256: 68ee14c37639189005e299f75dcd87986130fc0374fb96dbf8038c4fd65ffea5
---

# Browser Tasks: Your agent can now finish the job in the systems your team logs into

# Browser Tasks: Your agent can now finish the job in the systems your team logs into

The best agents finish the job themselves. But much of that job is done in software built only for people, like internal admin tools, partner websites, and old billing systems. Connecting an agent to them usually takes a project of weeks or months, if the company that owns them allows it at all. With Browser Tasks, agents built on Sierra can log in and do the work the way your team does.

## **What it does**

Take a patient who calls their clinic to ask whether a procedure is covered. Today, that typically means a long hold while someone checks the insurer’s website, or a callback hours or days later. With Browser Tasks, the clinic’s agent checks the insurer’s website while the patient is still on the line, gives them the answer, and starts the request for the insurer’s approval before the call ends.

A Browser Task can range from a single lookup to a complex job across several systems. It can run while a customer waits on the line, or as part of a Horizon agent working a case over days. Where a system has an API, your agent should use it. Where it doesn’t, your team no longer has to choose between a long integration project and doing the work by hand.

## **How it works**

Ideally, software would be built so agents never have to click through screens. That’s the argument we make in Unity: bring your own harness. But most of the systems your team relies on weren’t built that way, and you don’t control when they will be.

So your agent uses a Browser Task like any other tool: it decides when the task is needed, passes in details from the conversation, and gets back results it can act on, similar to calling an API. Each task runs in its own cloud browser.

Browser Tasks run in one of two modes:

- Scripted: each step is written in code, so the task runs in seconds, does the same thing every time, and is released with your agent.
- Agentic: your agent reads each screen and decides what to click or type on next, so it can handle pages that differ from case to case or change without warning.

Most agents use both: scripted for routine tasks on pages that rarely change, agentic for pages that vary.

## **Built for regulated industries**

Acting on a customer’s behalf requires trust, especially in healthcare, insurance, and financial services. Every Browser Task, scripted or agentic, runs within guardrails that Sierra enforces and your team sets.

- Scoped access. Every task runs in its own separate browser, in the same geographic region as the rest of your agent, so customer data doesn’t leave that region. A task can only reach the websites you approve. That list is part of your agent, so any change to it goes through the same review as everything else.
- Controlled actions. Agents complete tasks on their own, but can only take the actions you allow. For example, an agent set up to check coverage can look up a patient’s plan but can’t change their details.
- Full audit trail. Every step of every task is recorded alongside the rest of your agent’s conversations, so your team can see exactly what the agent did and when. Personal information in those records is hidden under the same privacy rules as everything else in Sierra, so sensitive data stays protected.

## **Build and maintain with Ghostwriter**

Start from an SOP, a screen recording, or a few sentences, and Ghostwriter maps the flow and builds the task. When a page changes, Ghostwriter catches the change and updates the task with human approval.

Build a task once and it works on every channel your agent does, from voice and chat to email, SMS, and WhatsApp, and in Horizon agents that work a case over days.

Browser Tasks are live today, handling real work in some of the most complex workflows our customers run. To get started, reach out to your account team or contact us.
