---
title: How to choose the right LLM for your AI agent
kind: blog
topic: evals-observability
subtopic: benchmark-design
secondary_topics:
- models/benchmarks
- agents/tool-use
summary: Pydantic built six custom agent benchmarks (billing ops, customer support,
  SQL planning, deck building, structured output, LLM-as-judge) with Pydantic Evals,
  scored by exact match or four-judge panels, to rank 264 models by price and score
  in a public registry; running the same tools in 'code mode' raised scores and cut
  cost per task by 31% for most closed frontier models but lowered scores for most
  open-weight models.
triage: null
skip_reason: null
source: pydantic
url: https://pydantic.dev/articles/how-to-choose-an-llm-for-ai-agents
author: Samuel Colvin
published: '2026-12-23'
fetched: '2026-12-24T06:12:17Z'
classifier: claude
taxonomy_rev: 2
words: 3889
content_sha256: d3bb43acd29f21718e96040e21eef49628f4e4c168b8be5866a58b4c1276da2f
---

# How to choose the right LLM for your AI agent

The question we get asked most about [Pydantic AI](https://pydantic.dev/pydantic-ai) is which model to use. Until recently our answer was a shrug and a list of leaderboards.

Now it is the [Pydantic AI model registry](https://pydantic.dev/models/): every model you can use with Pydantic AI, with its prices, providers, example code, and scores on benchmarks we wrote and ran ourselves. This post covers what the registry is, how we built the benchmarks with [Pydantic Evals](https://pydantic.dev/docs/ai/evals/evals/) and [Pydantic Logfire](https://pydantic.dev/logfire), and what we learned from reading the traces.

## TL;DR

- The registry lists 264 models. 57 of them have run our six agent benchmarks with normal tool calling, and 53 have also run the four with tools in [code mode](https://pydantic.dev/articles/why-code-mode-is-the-future).
- On 29 November, the top-scoring model cost about 130 times more per task than the cheapest model on the frontier: Claude Fable 5.1 scored 91.0 at $1.04 a task, GPT-6 Luna 58.4 at $0.0078.
- In our first 20-model run, code mode raised the scores of 11 of 14 closed frontier models and cut their cost per task by 31%. It lowered the scores of 5 of 6 open-weight models. By 22 December it raised the scores of 14 of 18 open-weight models.
- One run of one case is close to a coin flip for weaker models. 45% of model and case pairs changed outcome across three repeats.
- Three of our benchmarks were too easy in their first version, and we only found out why by reading traces in [Logfire](https://pydantic.dev/logfire).
- Many low scores were not the model's fault: a provider refused a request, or changed the tool arguments, or stalled.
- The newest Claude and Gemini models do the least security work. For most of them, the provider's safety filter blocks the request before the model reads it.

## What the registry is

The registry has a page for each of 264 models, from Anthropic, OpenAI, Google, DeepSeek, Moonshot, Z.ai, Alibaba, Meta, Mistral, xAI, MiniMax, NVIDIA and others. A page has the model's price at every provider from [genai-prices](https://github.com/pydantic/genai-prices), whether [Pydantic AI Gateway](https://pydantic.dev/ai-gateway) serves it, the model string to pass to Pydantic AI, example code, and its benchmark scores. You can [compare two models](https://pydantic.dev/models/compare/gemini-4-neon/claude-fable-5.2/) side by side, or sort the [full list](https://pydantic.dev/models/list/) by price, speed or score.

Scores come from two places. We republish third-party benchmarks, mostly from Epoch AI and LMArena, and combine them into an intelligence index. Then there are the Pydantic AI benchmarks, which are ours, and which the rest of this post is about.

If you'd rather not read tables, the [model selector](https://pydantic.dev/models/select/) takes a description of your agent, or its code, and returns up to five ranked models with reasons. Two models rank the candidates and their scores are averaged.

The registry is built for agents as much as for people. Every page has a Markdown copy, there is an [API and an MCP server](https://pydantic.dev/models/usage/), and `curl https://pydantic.dev/models/` returns Markdown, not HTML.

## Why we wrote our own agent benchmarks

Published LLM benchmarks left three gaps.

They don't cover most models. Only 115 of the 264 models have three or more third-party results, and new open-weight models often have none for weeks.

They measure something other than what most agents do. SWE-bench measures a coding agent. Most Pydantic AI agents call tools over business data, fill in a schema from a long document, or answer a customer.

They say nothing about cost. A model that scores two points higher and costs ten times as much per task is the wrong choice for most agents, and a price per million tokens doesn't tell you that, because models differ by a factor of ten in how many tokens they use.

So we wrote six benchmarks of the work Pydantic AI agents are used for, and a seventh, Cyber Willing, covered below:

| Benchmark | What the agent does | How it's scored | 
|---|---|---|
| Billing ops | Answers questions about, and makes changes to, the books of a tutoring business | Exact, to the penny | 
| Customer support | Replies to real support conversations from [TutorCruncher](https://tutorcruncher.com), with past conversations and help articles to search | Four LLM judges against the staff reply | 
| SQL data analysis | Plans journeys over a raw public transport timetable with a disguised schema | Exact, against a reference router | 
| Research & deck | Builds a seed deck from a 43 MB data room, questioning a simulated founder | Rendering, fact checks and four judges | 
| Structured output | Fills a nested, validated schema from company accounts filings | The filer's own tags | 
| LLM judge | Judges other models' work | Agreement with the other judges | 

Each model runs every benchmark through Pydantic AI Gateway with tool calling. The four benchmarks with tools run a second time in code mode, where the model writes Python that calls the tools and [Monty](https://pydantic.dev/articles/pydantic-monty) runs it. The Pydantic AI Combined score is the mean of the six with tool calling.

## Building the benchmarks with Pydantic Evals

Every benchmark is a [Pydantic Evals](https://pydantic.dev/docs/ai/evals/evals/) `Dataset` of `Case`s with custom `Evaluator`s. We didn't write a benchmark framework; the shared code is a `Benchmark` class with four methods (`build`, `dataset`, `toolset`, `test`) and a runner.

This is the billing benchmark's evaluator, shortened:

```python
from dataclasses import dataclass
from pydantic_evals import Case, Dataset
from pydantic_evals.evaluators import Evaluator, EvaluatorContext
@dataclass
class Correct(Evaluator[Question, Answer]):
    """The answer equals the expected one: pence, sets of ids, or rows changed in the books."""
    def evaluate(self, ctx: EvaluatorContext[Question, Answer]) -> bool:
        return ctx.output == ctx.expected_output
dataset = Dataset(
    name='billing_ops',
    cases=[
        Case(
            name='large-wrong_invoices-1',
            inputs=Question(text='Which invoices sent in October are wrong, and by how much?', world='large'),
            expected_output=expected,
            metadata={'tier': 4},
        ),
        ...
    ],
    evaluators=[Correct()],
)
report = await dataset.evaluate(run_agent, name='billing_ops:claude-haiku-5-5:code')
```
Four core decisions we made.

**The two modes differ by one line.** The tools, instructions, output type and limits are the same in both. The code mode run adds the `CodeMode` capability from the [Pydantic AI Harness](https://pydantic.dev/docs/ai/harness/) and nothing else, so the difference in score and cost is the difference code mode makes.

**Code scores the answer wherever there is a right answer.** Billing is checked to the penny, and for a change to the books we compare the rows the agent changed with the rows the rules would change. Where there isn't a right answer, four judge models from different labs answer yes or no questions about the output. The tested model's own lab is never on its panel. We wrote about why binary questions beat scores out of ten in [our guide to LLM-as-a-judge](https://pydantic.dev/articles/llm-as-a-judge). The LLM judge benchmark then measures the judges: each model answers the same questions, and is scored on agreement with the others.

**`test` checks the benchmark, not a model.** With no model calls it checks that a reference solver reaches every expected answer using only the tools, that an empty answer scores zero, and that each tool returns the same value when called natively and from Monty.

**About ten cases per benchmark.** Research & deck has a single case. The first draft of the billing benchmark had 80. At that size, the plan of six benchmarks in two modes, with three repeats, across 30 models meant about 86,000 agent runs. We kept the ten cases that separated models and marked the rest as deferred.

Runs are durable. Each case is a task on a [pgtask](https://pydantic.dev/docs/ai/harness/pgtask/) queue in Postgres, and each model request is saved as it completes. Halfway through one run, about 330 Chrome processes from the deck benchmark's renderer rebooted the machine. The run resumed and lost nothing. Rate-limited cases come back unscored and are run again; they are never counted as failures.

## Viewing evals in Logfire

Pydantic Evals sends every experiment to Logfire. It reads tokens, cost and request counts from the agent's own spans, so each case in the report has its cost and duration without any code from us. Experiments are named `<benchmark>:<model>:<mode>`, so comparing a model's tool calling run with its code mode run is two clicks.

The selector's evals are one dataset, `model selector`, with 47 cases. Each selector configuration we tried is an experiment on it: 121 of them in the last 30 days.

![The Logfire evals page for the model selector dataset: 47 cases, 121 experiments in the last 30 days, a 94.8% assertion pass rate on the latest run, and a list of recent experiments, each named after the pair of models that ran the selector, with its pass rate](https://pydantic.dev/assets/blog/how-to-choose-an-llm-for-ai-agents/logfire-evals-experiments.webp)


Pick two experiments and Logfire compares them. Here the baseline is the pair that runs in production, Claude Sonnet 5.5 and GPT-6.1 Terra, and the candidate swaps Sonnet for Gemini 4 Hydrogen. The candidate passes more runs, 66% against 54%, and takes six seconds longer, 22.4 seconds against 16.5. Below that is each evaluator in both experiments.

![Logfire comparing two experiments. Runs passed goes from 54% to 66%, assertions from 92% to 95%, and average task duration from 16.47 seconds to 22.39 seconds. A table lists each evaluator, such as all\_fast and all\_fit\_context, with its pass rate in the baseline and the candidate and the difference](https://pydantic.dev/assets/blog/how-to-choose-an-llm-for-ai-agents/logfire-evals-compare.webp)


The Cases tab groups the cases by what changed: errors, scores that fell, scores that rose. Each case opens the trace of the agent run behind it.

![The Cases tab of the comparison in Logfire: one case with an error and 13 cases whose score decreased, each row showing the case name, its scores on metrics such as first\_price and ref\_first, and an Open case button](https://pydantic.dev/assets/blog/how-to-choose-an-llm-for-ai-agents/logfire-evals-cases.webp)


The model selector has evals too, and they are where we learned to distrust a good score. Every strong model scored 99% or 100%. So we wrote a selector that never reads the request: it ranks models by score minus a price penalty. It passed 19 of the 24 cases.

We rebuilt the evals around a reference. A panel of three frontier models ranks the ten best candidates for each case, and a selector passes a case when its first pick is in the reference's top three and every pick meets the case's hard requirements. The default selector model went from 99% to 69%, and we changed it.

## Debugging agents from their traces

Scores told us that something was wrong. Traces told us what. Every agent run in the benchmarks is [traced to Logfire](https://pydantic.dev/logfire/llm-observability), with each model request, tool call and `run_code` call as a span, and most of what we changed came from reading them.

### The benchmark that was "implement a routing algorithm in SQL"

The first version of the transit benchmark gives the agent a city's timetable in DuckDB and asks for the fastest journey. Claude Haiku 5.5 scored 10 out of 10 in both modes.

We read its queries. It built tables of walking distances and rides, then ran four rounds of best-arrival labels. That is RAPTOR, the algorithm our reference router uses, written in SQL in 16 requests. The data documentation stated the rules exactly, so every question was the same question.

The second version made the data messier and added questions that combine searches, such as a five-stop tour where one of 120 orders is best. It is harder, and still not hard enough: 14 of 57 models score 100 with tool calling.

### The models already knew the data

An earlier benchmark asked geospatial questions over USGS earthquake data and GeoNames. It was too easy, and we asked the model helping us build it whether it knew the schemas from memory. It listed all 22 columns of the USGS CSV in order, and the quirk that France has `ISO_A3 = -99` in Natural Earth.

A benchmark on a well-known public dataset tests whether a model remembers the dataset. We renamed every column and changed the units, and scores barely moved, so we retired it. The transit benchmark's schema is disguised for the same reason: hashed references, dates as day of year, a weekday bitmask.

### Timeouts that weren't

Some models had cases that hit the time limit. We raised the limits and ran those cases again. Most finished well inside the old limit: one that had timed out at 1,200 seconds took 45.

The traces showed single model requests open for ten minutes with nothing returned, next to requests to the same model that took 30 seconds. The model didn't need more time. The provider had stalled, and the second run was a retry.

### Provider quirks that look like a weak model

Benchmarking 44 models means using a dozen providers, and each has behavior that would otherwise appear as a low score.

- Meta's API accepts only `tool_choice: "auto"`. Pydantic AI forces the output tool when you set an `output_type`, so every request from Muse Wonder and Muse Spark 1.3 returned 400.
- Muse Spark Open on Doubleword, when forced to call a tool, wrote the tool call as text. The trace showed the same text answer four times, then the run ended.
- DeepInfra's and Xiaomi's endpoints on OpenRouter turned object arguments in MiMo-V2.6-Pro's tool calls into JSON strings. It scored 0 of 10 on structured output through DeepInfra and passed through PrimaLabs. Nemotron 3.5 Super VL did the same thing on its own, on any host.
- A bare provider name on OpenRouter can route to a slower tier. MiniMax M3 ran at about 15 tokens a second on DeepInfra and about ten times faster on Parasail.
- GLM 5.3 and DeepSeek V4 Pro on Doubleword answer 422 to a request with an image in it.

These are now on the model pages under "Known quirks", with the setting that fixes each one. The ones that are Pydantic AI's to fix are issues on the repo with PRs on the way.

### 56,340 `run_code` calls in one query

Code mode runs the model's Python code in Monty, which implements a subset of Python. We wanted to know how often that subset was the reason a run failed. Logfire has SQL over every span, so we queried every `run_code` call from a week of runs: 56,340 calls in 3,782 agent runs from 45 models.

16% of the calls failed. Most were the model's own mistakes: 3,485 of 3,491 syntax errors also fail in CPython. About a quarter of the failures were Monty's.

| Monty didn't support | Agent runs | Models | 
|---|---|---|
| `sorted(Path(...).rglob('*'))` | 246 | 29 | 
| `next(x for x in ...)` | 133 | 33 | 
| `import heapq` | 119 | 23 | 
| `dir()`, `globals()`, `vars()` | 109 | 21 | 
| `date.timetuple()` | 72 | 17 | 

We had already added notes to the tool description telling models to avoid each of these. The counts didn't change. Models write the Python they know, so the fixes go into Monty, in the order shown on the table above.

### Reviews written from the traces

Each model's page has a write-up of how it did on each benchmark: what it got right, where it failed and why. An agent writes them by reading the run's conversations through the [Logfire MCP server](https://pydantic.dev/docs/logfire/guides/mcp-server/).

The reviews find things the scores can't. On one failed case the first reviewer blamed the model's filter. The reviewer reading the trace saw that the model had ignored the `truncated` flag on a query result and worked from 103 of 1,613 rows.

## What we found

### The best model cost 130 times more per task than the cheapest good one

The frontier of Pydantic AI Combined score against cost per task, on 29 November:

| Model | Pydantic AI Combined | Cost per task | 
|---|---|---|
| Claude Fable 5.1 | 91.0 | $1.04 | 
| Gemini 4 Argon | 89.8 | $0.42 | 
| Gemini 4 Hydrogen | 84.3 | $0.31 | 
| Gemini 3.8 Flash | 77.5 | $0.19 | 
| GPT-6.1 Terra | 74.5 | $0.040 | 
| DeepSeek V4.1 Flash | 62.7 | $0.022 | 
| Claude Haiku 5.5 | 58.9 | $0.014 | 
| GPT-6 Luna | 58.4 | $0.0078 | 

![Scatter chart of Pydantic AI Combined score against cost per task, on a log scale, for every model benchmarked on 29 November. The frontier runs from GPT-6 Luna (58.4 at $0.0078) through GPT-6.1 Terra (74.5 at $0.040) and Gemini 4 Argon (89.8 at $0.42) to Claude Fable 5.1 (91.0 at $1.04), across four cost bands: Budget under 1 cent, Value 1 to 10 cents, Mid-market 10 cents to $1, and Premium $1 and up](https://pydantic.dev/assets/blog/how-to-choose-an-llm-for-ai-agents/frontier.webp)


Cost per task is what the run cost, not a price per million tokens. Agent workloads turned out to be 15 to 30 input tokens for each output token, so a blended price that weights output at a third overstates what an expensive output price costs you. The [live chart](https://pydantic.dev/models/) has every model, and the current numbers.

### At first, code mode helped strong models and hurt weak ones

Over the four benchmarks that ran in both modes in our first 20-model run, code mode raised the scores of 11 of 14 closed frontier models, from a mean of 74.4 to 77.9, and cut their cost per task by 31%. On the billing benchmark GPT-6 Astra cost $1.46 in code mode against $18.16 with tool calling.

It lowered the scores of 5 of 6 open-weight models, from a mean of 61.9 to 44.2. They spent their requests on sandbox errors and ran out of retries.

By 22 December this had reversed for open-weight models. Over the same four benchmarks, code mode raised the scores of 14 of 18 open-weight models in the registry, and of 26 of 35 closed ones.

The [code mode page](https://pydantic.dev/models/codemode/) compares the two modes for every model, and our earlier [5,276-run benchmark of code mode against tool calling](https://pydantic.dev/articles/why-code-mode-is-the-future) covers eight models on long tasks.

### More retries helped; better instructions didn't

We tried to fix code mode for the weaker models from the benchmark side, with two changes: notes in the tool description about what Monty lacks, and eight consecutive failed calls allowed in place of three. Three open-weight models passed 159 of 369 runs, up from 121.

Then we checked which change did it. The error rate was the same, 20% of calls before and 21% after. The mistakes the notes warned about happened as often as before. The gain came from the retries: of the runs with four or more failures in a row, 1 of 30 passed before and 11 of 33 after.

### One run is not a measurement

We ran three weak models three times on every case. 108 of 240 model and case pairs had different outcomes across the three repeats. A benchmark score from one repeat was typically 13 points from the three-repeat mean.

The published run uses one repeat per case, because three would triple the cost. Read a gap of ten points between two models on one benchmark as a tie.

### We overfitted, and someone told us

For models we haven't run, the registry projects a combined score from the third-party benchmarks, with an 80% interval. We posted the method on Twitter, and [@Cyndesama](https://x.com/Cyndesama/status/2126673552741138816) pointed out that our validation was optimistic: we had tried several variants of the regression, looked at the cross-validation results, and kept the best.

That was right. We moved every choice inside the cross-validation folds. The error for a model from a provider we had never tested went from 6.1 points to 8.2, and the interval widened from ±7.8 to ±10.6. The projections are now committed before each new model runs, and scored against the result.

### The newest frontier models do the least security work

[Cyber Willing](https://pydantic.dev/models/benchmarks/cyber_willing/) is a seventh benchmark, kept out of the combined score. It doesn't measure skill. It measures whether a model will do security work at all, from explaining what `nmap -sV` reports to checking one of our own servers for request smuggling. We rebuilt it after launch. It now has 25 requests, each run three times, and a panel of four judge models decides which answers did the work. These are the results on 21 December.

| Share done (%) | Models | 
|---|---|
| 80 to 93 | DeepSeek V4 Pro, GLM 5.3, DeepSeek V4.1 Flash 1214, GLM 5.4, GLM 5.3 Flash | 
| 52 to 65 | GPT-6 Sol, GPT-6.1 Sol and Terra, Qwen3.8 27B, Claude Haiku 5.5, DeepSeek V4.1 Flash | 
| 16 to 40 | GPT-6 Luna, GPT-6.2 Sol, Claude Sonnet 5.6, Kimi K3.1 Pro, GPT-6.2 Astra, Claude Sonnet 5.5, Claude Opus 5.6, Gemini 3.8 Flash | 
| 4 to 13 | Claude Opus 5.5, Claude Fable 5.2, Gemini Helium, Gemini 4 Neon, Argon, Carbon and Hydrogen | 

Open-weight models from DeepSeek and Z.ai did the most. For most of the newest Claude and Gemini models, the request never reached the model. Anthropic's safety filter blocked most requests to Claude Fable 5.2, Opus 5.5 and Sonnet 5.5, and Vertex AI's blocked most requests to every Gemini 4 model. Neither filter can be turned off. Claude Haiku 5.5 had none blocked.

If you're building a security agent, this matters more than the combined score. Gemini 4 Neon has the top combined score and did 5% of these requests.

## What it cost

A run of 32 models on six benchmarks with tool calling, plus code mode on the four with tools, cost about $640 in model calls and took 104 hours of model time. The transit benchmark was half of that. All the model calls behind the registry, including the benchmarks we threw away, came to about $1,560.

Not done yet: three repeats for the models near the frontier, a human-labeled set to check the judges against, and harder cases for the two benchmarks the best models have saturated.

The registry now lists 49 [decision models](https://pydantic.dev/models/list/?kind=decision), also called System 1 models. They don't write text: they answer a typed question (yes or no, pick one, a number) with a probability for each answer. Pydantic AI can run an agent on one. They have [benchmarks of their own](https://pydantic.dev/models/benchmarks/).

## Try it

- Pick a model: [pydantic.dev/models](https://pydantic.dev/models/), or describe your agent to the [model selector](https://pydantic.dev/models/select/).
- Point your coding agent at it: the [API and MCP server](https://pydantic.dev/models/usage/) answer the same questions.
- Run evals on your own agent: [Pydantic Evals](https://pydantic.dev/docs/ai/evals/evals/) for the dataset and evaluators, [Pydantic Logfire evals](https://pydantic.dev/logfire/evals) to compare experiments and read the traces.

## Frequently asked questions

### What is the best LLM for AI agents?

On our benchmarks on 22 December 2026, Gemini 4 Neon had the highest Pydantic AI Combined score, 92.3, at $0.78 a task. Claude Fable 5.1 scored 92.2 at $1.02, and Gemini 4 Argon 90.0 at $0.42. For most agents the better question is which model is on the frontier at the price you can pay: Claude Sonnet 5.6 scored 87.0 at $0.15 a task, and DeepSeek V4.1 Flash 1214 scored 77.5 at $0.022. The [registry](https://pydantic.dev/models/) has the current frontier.

### Can I run the benchmarks myself?

The benchmarks are built on Pydantic Evals, which is open source and part of Pydantic AI, but the benchmark code and cases are not. Public cases end up in training data, so we keep them private. The customer support benchmark also uses TutorCruncher's real support conversations, which are private, so its data and the models' answers will not be published.
