---
title: From Claude Code skills to domain-specific agents with Pax
kind: blog
topic: agents
subtopic: harness
secondary_topics:
- evals-observability/tracing
summary: Walks through porting a Claude Code 'staff-lifecycle' skill into a Pydantic
  AI agent using Harness's Skills loader, sandboxed CodeMode tool-calling, and ToolOutputLimits,
  run interactively via the Pax terminal and traced end-to-end in Logfire for cost,
  latency, and tool-call visibility.
triage: null
skip_reason: null
source: pydantic
url: https://pydantic.dev/articles/domain-specific-agents-pax-claude-skills
author: Matt Franz
published: '2026-12-10'
fetched: '2026-12-12T06:13:08Z'
classifier: claude
taxonomy_rev: 2
words: 2280
content_sha256: a895fd0c31e34f5fe3fea7043c8b9bbba9abe99900c6058a794d43008c95eb69
---

# From Claude Code skills to domain-specific agents with Pax

At Pydantic, our security team treats compliance as code. We use the Pydantic stack to build and run agents that support that work.

When someone joins Pydantic, starts a recruiting trial, or leaves, our team follows a runbook. We might need to find an onboarding ticket, check the status of a trial, or verify that someone's GitHub access was removed.

To automate this, we built a domain-specific agent with Pydantic AI around the `staff-lifecycle` Claude Code skill our team already uses. It follows the relevant steps, checks records across GitHub, Slack, Google Workspace, and [Oneleet](https://www.oneleet.com/), and reports what still needs attention. When a gap needs action, it messages the person responsible.

## Building blocks

We were able to move our existing workflows from Claude Code without rewriting them:

- **[Pydantic AI Harness](https://pydantic.dev/docs/ai/harness/)** supplies capabilities we attach to the agent. `Skills` loads the existing runbook instructions, `CodeMode` makes selected tools callable from Python through `run_code`, and [`ToolOutputLimits`](https://pydantic.dev/docs/ai/harness/tool-output-limits/) keeps oversized results out of the conversation.
- **[Pydantic AI](https://pydantic.dev/docs/ai/overview/)** runs the agent loop. It sends the workflow instructions to the model, handles tool calls, and lets us choose among supported models. Its [`Caching`](https://pydantic.dev/docs/ai/capabilities/caching/) capability marks where the model provider can cache the prompt.
- **[Pydantic Monty](https://pydantic.dev/docs/monty/)** runs the model's Python in a sandbox. A single snippet can call several read tools, compare their results, and return just the records relevant to the question. Any access beyond the sandbox goes through tools or host functions we explicitly expose.
- **[Pax](https://pydantic.dev/articles/pax-harness-beta)** gives our agent an interactive terminal with saved sessions and model switching. We use [plugins](https://pydantic.dev/docs/ai/pax/#plugins) to bring the integrations this workflow needs into the terminal. We turn off Pax's own code mode, so Harness `CodeMode` is the only sandbox.
- **[Pydantic Logfire](https://pydantic.dev/logfire)** receives a [trace](https://pydantic.dev/docs/ai/integrations/logfire/) for every session: token use, cost, latency, tool names, and errors. We instrument Pydantic AI with [`include_content=False`](https://pydantic.dev/docs/logfire/instrument/python/llm-content-capture/), so prompts, completions, and tool results stay out of it. The one exception is the Python code from each `run_code` call, which we keep so a failing sandbox program can be diagnosed.
- **[Pydantic AI Gateway](https://pydantic.dev/ai-gateway)** routes requests to other model providers through one API key. We used it to run the same agent on open-weights models without adding a provider account for each.

Every building block above comes from Pydantic, so the same agent runs in a terminal on a laptop or headless in the cloud. [Logfire](https://pydantic.dev/logfire) traced every run, so we could measure each code change, bug fix, and enhancement along the way.

See [What the traces changed](https://pydantic.dev/articles/domain-specific-agents-pax-claude-skills#what-the-traces-changed) below.

## Reuse a Claude Code skill in Pydantic AI

Our `staff-lifecycle` skill lives in `.claude/skills`. It links to the staff runbooks and tells the agent which systems to check and how to report a gap. The `Skills` capability in [Pydantic AI Harness](https://pydantic.dev/docs/ai/harness/skills/) makes the same `SKILL.md` available on demand.

```python
from pathlib import Path
from pydantic_ai.workspaces import LocalWorkspaceBackend
from pydantic_ai_harness import Skills
repo_root = Path.cwd()  # the repository that holds .claude/skills
Skills(
    '.claude/skills',
    include=('staff-lifecycle',),
    workspace=LocalWorkspaceBackend(repo_root),
    read_files=True,
)
```
The Markdown instructions carry over from Claude Code. The skill links to our issue-writing guide and the onboarding and offboarding runbooks, which the agent reads from the repository checkout with a read-only file tool. The agent still needs tools for the actions those instructions describe, such as searching GitHub issues or checking access. We register those tools in Python, so the same skill and tool set can run with any model that Pydantic AI supports.

## What a sweep looks like

A typical request is: "Sweep open onboarding and offboarding issues, Oneleet People, and the recruiting channels. What needs to be done? Who needs to know?"

In its first step, the agent loads the skill along with the Oneleet, Slack, and Google Workspace capabilities. Loading them together is deliberate. Each capability adds tools, and when the tool list changes partway through a turn, the next request misses the prompt cache. In one trace, a single late load resent 82,900 tokens uncached.

The rest is a series of `run_code` programs that join records across systems, such as matching open issues against the GitHub access file. Across three days of traces, 83% of input tokens on our default model came from the cache. The agent ends with the gaps, ranked by priority, each with its issue link, owner, and evidence.

## Check tickets and access in Monty

[Code Mode](https://pydantic.dev/docs/ai/harness/code-mode/) exposes selected tools to the model through `run_code`. The model writes a short Python program, and Monty runs it in a sandbox. When the program calls a tool, the agent runs that tool on the host and passes the result back into the sandbox.

For a known GitHub handle, the model can look up open offboarding tickets and check the access record in one `run_code` call. This example uses a fictional handle.

```python
import json
handle = 'alex-example'
issues = json.loads(await github_issue_search(query=handle, state='open', label='offboarding'))
access = await github_access(handle=handle)
{'issues': [issue['number'] for issue in issues], 'access': access}
```
`github_access` already narrows the access record to entries for that handle. The code reduces the issue search to issue numbers before its last expression goes back to the model. When the agent needs a broader comparison, it can fetch the full YAML access file, filter it in Monty, and return just the relevant entries. The access file is about 80,000 characters, so keeping the raw file out of the conversation saves context on later turns. In our traces, the median `run_code` program made four tool calls, and one in ten made 17 or more.

### Parsing YAML from Monty

Monty is a Python interpreter written in Rust, not CPython, and it runs a [growing subset of the language](https://pydantic.dev/docs/monty/limitations/). The model can write functions, classes, and dataclasses, and use `json`, `re`, `datetime`, `math`, `collections`, and `asyncio.gather` for concurrent tool calls. It cannot reach the file system or the network, and it cannot install packages. Monty also [type-checks](https://pydantic.dev/docs/monty/concepts/type-checking/) each program before running it, so an unknown import or a wrong type fails before any tool runs, with an error the model can read and fix.

The gaps the model hit most often were small. In the version we run, [`datetime.now()` reads a clock only when the host grants one](https://pydantic.dev/docs/monty/limitations/datetime/#reading-the-clock) and Code Mode does not, [`re.sub` does not take a function](https://pydantic.dev/docs/monty/limitations/re/) as the replacement, and `next()` on a generator expression fails. Our instructions name each one, and we cover the clock with a host tool that returns today's date.

PyYAML is the larger gap, since the access file is YAML and Monty cannot import third-party packages. We keep PyYAML on the host and register a Monty [`ExternalModule`](https://pydantic.dev/docs/monty/limitations/modules/#host-modules) named `yaml` with one function, `safe_load`. The snippet can then use `import yaml` and call `yaml.safe_load(text)`. A type stub describes the function to Monty's type checker. On the host, we parse the YAML, cap how large it can grow when aliases expand, and pass plain data back to the sandbox for filtering. The same pattern works for any library the sandbox lacks: expose one narrow function, not the module.

### When a result is still too large

Whatever `run_code` returns stays in the history and is resent with every later request. `ToolOutputLimits` takes anything over 40,000 characters, saves the full result to disk, and gives the model a 2,000-character preview with a handle. The model can grep the saved result or read slices of up to 5,000 bytes.

Our first version refused oversized results and told the model to filter in code. The model did, by re-running the whole program and repeating every tool call in it. Paging through a saved result costs a few slices of context instead. Over three days, 75 results were saved this way rather than refused.

## Give reads and writes different tools

We expose selected read tools to Code Mode and cap each `run_code` call at 50 nested tool calls. Those reads can query GitHub, Slack, Google Workspace, or Oneleet. Oneleet comes through a small plugin of our own rather than Pax's generic MCP plugin, which would offer every Oneleet tool, including the ones that change records. Ours exposes only an allowlist of read tools. The Code Mode filter determines which tools the sandboxed Python can call, and no write tool is on that list.

Writes are separate, direct tool calls. The agent can comment on an issue in our governance, risk, and compliance (GRC) repository, open a new one there, comment on a pull request in that repository or the one that manages GitHub access, or send a Slack message. Every GitHub write tool checks its target against that short list of repositories. It cannot open or merge a pull request, or edit, label, or close an issue, and a test fails if the codebase ever gains a command that does. Slack's own send tools go through a capability that applies the same checks as ours.

## Run the agent in Pax

[Pax](https://pydantic.dev/docs/ai/pax/) gives a Pydantic AI agent an interactive terminal with session history and model switching. To try it with an importable agent, run `pax --agent my_module:agent`. For our staff agent, we call `pydantic_ai_pax.chat()` from Python so we can load our chosen integrations. A small `uv` launcher finds the repository from the script's location and forwards flags such as `--model` to the agent.

The same agent runs without the terminal UI. `-p "who joined this week?"` sends one prompt and prints the answer, and in that mode the agent ends on its findings instead of asking what to do next. A smoke script runs seven read-only staffing prompts this way and checks that each one answers without claiming to have posted a message or comment. Headless runs are how we will schedule sweeps.

Our default model is Gemini 4 Hydrogen on [Vertex AI](https://pydantic.dev/docs/ai/models/google-cloud/), and `--model` takes any [Pydantic AI model string](https://pydantic.dev/docs/ai/models/overview/), including models served through [Pydantic AI Gateway](https://pydantic.dev/docs/ai/overview/gateway/).

## What the traces changed

We built the agent over three days and checked Logfire after almost every change. The table follows our default model across the commits that changed its behavior. Each period ran different prompts, so treat it as directional, not as a benchmark. The figures in this section come from our own Logfire project for December 6 to 8, 2026. We counted each span once, and costs are the per-request estimates Logfire records.

| After | Prompts | `run_code` retried | Average input per request | Cost per prompt | 
|---|---|---|---|---|
| First traced runs | 18 | 14% | 117,000 tokens | $0.29 | 
| Instruction fixes for common sandbox errors | 16 | 8% | 70,000 tokens | $0.22 | 
| Loading capabilities together, compaction at 250K | 43 | 3% | 62,000 tokens | $0.18 | 
| Saving large results to disk instead of refusing them | 14 | 3% | 37,000 tokens | $0.17 | 

Most of these changes came from reading a trace:

- **Sandbox retries.** Monty type-checks code before running it, and most early retries were type errors. Each `run_code` span records the program and its error text, so we could group retries by cause, such as calling `.get` on a value the checker could not prove was a dict, and add a line to the instructions to prevent that error.
- **Compaction.** Pax [summarizes older history](https://pydantic.dev/docs/ai/harness/compaction/) at 85% of the model's context window by default, which never happened with Gemini's large window. One session passed 157,000 tokens. We set the trigger at 150,000 tokens, then raised it to 250,000 once traces showed that a compaction (a summarizer call, then a cold cache on the next request) cost about ten times as much as a cached request.
- **Model switching.** The prompt cache belongs to one model, so switching models partway through a session resent the whole history uncached: 97,000 tokens in one trace. We now start a new conversation to change models.

### Comparing models

Switching models only takes a flag. We ran the same skill, tools, and instructions on Gemini models through Vertex AI and on two open-weights models through Pydantic AI Gateway. Logfire records every request the same way, whichever route it takes.

| Model | Route | Requests | Cost per request | Median latency | Input from cache | `run_code` retried | 
|---|---|---|---|---|---|---|
| Gemini 4 Hydrogen | Vertex AI | 621 | $0.035 | 9.3 s | 83% | 6% | 
| Gemini 4 Argon | Vertex AI | 39 | $0.27 | 10.1 s | 85% | 0 of 7 | 
| DeepSeek V4 Pro | AI Gateway | 113 | $0.006 | 2.4 s | 94% | 19% | 
| GLM 5.3 | AI Gateway | 82 | $0.015 | 7.9 s | 88% | 21% | 

DeepSeek was the cheapest and fastest per request. Both open-weights models retried about one sandbox program in five, while Hydrogen retried 3% over those same runs. Our instructions were tuned against Gemini's mistakes, so part of that gap measures our instructions rather than the models. We did not score answer quality, so the table compares cost and how reliably each model wrote sandbox code, not which one found more gaps. Hydrogen stays the default, and the Gateway models give us a cheaper option to tune for next.

## Build your own agent with Pax

Install Pax with `uv tool install pydantic-ai-pax`. [hello-pax](https://github.com/mdfranz/pydantic-stuff/tree/main/pax/hello-pax) is a minimal starting point for your own runbook, and [partex](https://github.com/mdfranz/partex) applies the same pattern to web application penetration testing.

- [Pax documentation](https://pydantic.dev/docs/ai/pax/), including [plugins](https://pydantic.dev/docs/ai/pax/#plugins) and [Pax in your own code](https://pydantic.dev/docs/ai/pax/#pax-in-your-own-code)
- [Skills](https://pydantic.dev/docs/ai/harness/skills/) and [Code Mode](https://pydantic.dev/docs/ai/harness/code-mode/) in Pydantic AI Harness
- [Code mode is not a sandbox](https://pydantic.dev/articles/code-mode-vs-sandboxes), on when `CodeMode` is enough and when the agent needs a full sandbox
- [Pydantic Logfire](https://pydantic.dev/logfire), to trace your agent the way we traced this one
