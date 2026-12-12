---
title: LLM cost tracking and latency in one trace
kind: blog
topic: evals-observability
subtopic: tracing
secondary_topics:
- infra-platform/cost
summary: Shows how to record token count, cost, and duration on the same OpenTelemetry
  span per model call with Pydantic Logfire, then roll spans up by ticket/customer
  so cost-per-ticket and time-to-first-token become single SQL queries, demonstrated
  on a support-triage agent mixing Claude Sonnet 5.5 and Haiku 5.5 calls.
triage: null
skip_reason: null
source: pydantic
url: https://pydantic.dev/articles/llm-cost-tracking-latency-one-trace
author: Samuel Colvin
published: '2026-12-08'
fetched: '2026-12-12T06:13:10Z'
classifier: claude
taxonomy_rev: 2
words: 2349
content_sha256: b4d62c8eba30304d6519b0d89fbf59e74d2500ea0e9ee923361708d5d7019f5e
---

# LLM cost tracking and latency in one trace

Most teams I talk to track LLM cost on the provider's billing page and latency on an APM dashboard. The billing page says which model is expensive. The dashboard says p95 is 16 seconds. Neither says which line of code to change, because the two numbers are never attached to the same thing.

I built a small support agent to show what you get when they are. In one trace, three calls to Claude Sonnet 5.5 made up 95% of the cost. The slowest model call in the same trace was Claude Haiku 5.5, which cost $0.0008. And 1.5 seconds went on a vector search that used no tokens at all. If I had tried to fix latency by looking at the bill, I'd have changed the wrong span.

The fix is to record tokens, cost, and duration on the same OpenTelemetry span for every model request. Then wrap each unit of work, such as a ticket, in a span of your own, and tag the spans inside it with the customer. [Pydantic Logfire](https://pydantic.dev/logfire) totals the cost of everything inside your span onto it, so cost per ticket, cost per customer, and time to first token are each one SQL query. The rest of this post is the code, the trace, and those queries.

## Instrumenting a support agent with Logfire

A support-triage agent built with [Pydantic AI](https://pydantic.dev/docs/ai/overview/). It looks up the order, searches a knowledge base for the refund policy, then delegates the customer reply to a cheaper drafting agent. The order lookup and vector search are `asyncio.sleep` stand-ins. The model calls are real, routed through the Pydantic AI Gateway.

```python
import asyncio
import logfire
from pydantic import BaseModel
from pydantic_ai import Agent, RunContext
logfire.configure(service_name='support-agent')
logfire.instrument_pydantic_ai()
class Triage(BaseModel):
    order_id: str
    refund_eligible: bool
    reply: str
drafter = Agent(
    'gateway/anthropic:claude-haiku-5-5',
    name='reply_drafter',
    instructions='Write a short, friendly customer support reply (max 80 words) from the facts given.',
)
support = Agent(
    name='support_triage',
    output_type=Triage,
    instructions=(
        'You triage customer support emails. Look up the order, check the knowledge base for the relevant policy, '
        'decide whether a refund applies, then have the drafter write the reply.'
    ),
)
@support.tool_plain
async def lookup_order(order_id: str) -> dict[str, object]:
    """Fetch an order from the order service."""
    await asyncio.sleep(0.2)  # stand-in for an HTTP call
    return {'status': 'delayed', 'carrier': 'UPS', 'eta': '2026-12-19', 'items': ['Standing desk', 'Monitor arm']}
@support.tool_plain
async def search_knowledge_base(query: str) -> list[str]:
    """Search the support knowledge base."""
    with logfire.span('vector search {query}', query=query):
        await asyncio.sleep(1.5)  # stand-in for a slow vector search
    return ['Refunds: orders delayed by more than 7 days past the original ETA qualify for a 10% refund on request.']
@support.tool
async def draft_reply(ctx: RunContext[None], facts: str) -> str:
    """Ask the drafting agent to write the customer reply from the facts."""
    result = await drafter.run(facts, usage=ctx.usage)
    return result.output
async def handle_ticket(model: str, ticket_id: str, customer: str, email: str) -> Triage:
    with logfire.set_baggage(customer=customer):
        with logfire.span('support ticket {model}', model=model, ticket_id=ticket_id):
            result = await support.run(email, model=model)
    print(result.usage)
    return result.output
if __name__ == '__main__':
    email = (
        'Hi, my order A-1043 was supposed to arrive last week and now it says December 19th. '
        'This is really frustrating, can I get some money back? - Priya'
    )
    asyncio.run(handle_ticket('gateway/anthropic:claude-sonnet-5-5', 'T-88123', 'Priya', email))
```
Three lines matter for this post:

- `logfire.instrument_pydantic_ai()` records a span for every agent run, model request, and tool call, with token counts and cost on the model requests.
- `logfire.span('support ticket {model}', ...)` is my own span around the unit of work I care about. Cost gets totaled onto it, which I'll use below.
- `logfire.set_baggage(customer=customer)` copies `customer` onto every span opened inside the block, including the model requests.

Install the dependencies with `uv add pydantic-ai logfire`, set `PYDANTIC_AI_GATEWAY_API_KEY`, and run `uvx logfire auth` once to connect the project. Then run the script. The model in its last line is the triage model, which is what the comparison below changes.

## Where the cost and the latency went in one trace

Here is the Sonnet run. Hover the token badge on any row to see tokens, speed, and cost for that span.

Explore the spans above, or [open the full trace](https://logfire-eu.pydantic.dev/public-trace/510581e9-35b8-413b-8215-a6a97672034c?spanId=9b4fd9059a488338). If you haven't used spans before, Marcelo Trylesinski explains what they record that log lines don't in [Why do you need traces if you already have logs?](https://pydantic.dev/articles/why-traces-when-you-have-logs)

The same trace as a table, in the order the spans ran:

| Span | Time | Tokens in / out | Cost | 
|---|---|---|---|
| `support ticket` (my span) | 16.56s |  | $0.01689 | 
| `invoke_agent support_triage` | 16.54s |  |  | 
| `chat claude-sonnet-5-5` | 2.08s | 912 / 112 | $0.00294 | 
| `execute_tool lookup_order` | 0.27s |  |  | 
| `execute_tool search_knowledge_base` | 1.47s |  |  | 
| `chat claude-sonnet-5-5` | 5.49s | 1,233 / 511 | $0.00758 | 
| `execute_tool draft_reply` | 5.87s |  |  | 
| `chat claude-haiku-5-5` (the drafter) | 5.86s | 294 / 1,483 | $0.00077 | 
| `chat claude-sonnet-5-5` | 1.62s | 1,900 / 180 | $0.00560 | 

The whole ticket cost $0.0169 and took 16.5 seconds: 4 model requests, 4,339 input tokens, 2,286 output tokens. Reading down the rows:

**Cost.** The three Sonnet requests cost $0.0161, which is 95% of the total. The Haiku drafter cost $0.0008. If the bill is the problem, the place to look is the second Sonnet request, which carries the tool results and costs $0.0076 on its own.

**Latency.** The slowest model request is the Haiku drafter at 5.86 seconds, 35% of the wall time for 5% of the cost. The tooltip on that span says why:

![Logfire trace with the reply drafter's chat claude-haiku-5-5 span selected. The LLM Tokens tooltip shows 1 request, 294 input tokens, 1,483 output tokens, speed 253 tok/s, and cost $0.0008. The span took 5.9 seconds.](https://pydantic.dev/assets/blog/llm-cost-tracking-latency-one-trace/haiku-drafter-tokens.webp)


Haiku generated at 253 tokens per second. The slowest Sonnet request ran at 93. Haiku was still slower because it wrote 1,483 output tokens for an 80-word reply, and 1,330 of them were thinking tokens (`gen_ai.usage.details.thinking_tokens` on the span). So the fix for a third of this trace's latency is to limit thinking on the drafter. Changing the model wouldn't help, and nothing on a billing page or a per-model latency chart points there.

**The part that isn't a model.** `search_knowledge_base` took 1.47 seconds and has no token badge. An LLM-only tool would not show this span. It's on the critical path of every ticket, and it's a normal database-tuning problem. Bill Easton wrote more about this case in [When the slow thing is not the model](https://pydantic.dev/articles/logfire-services-view).

## Same ticket, three models

I ran the same email through Claude Haiku 5.5 and GPT-6 Luna as the triage model. The drafter stayed on Haiku. This query reads the cost that [Logfire](https://pydantic.dev/logfire) totaled onto my `support ticket` span, then joins the model request spans to get the time spent waiting on models:

```sql
SELECT r.attributes->>'model' AS model,
       r.duration AS wall_s,
       sum(c.duration) AS llm_s,
       (r.attributes->'logfire.metrics'->'operation.cost'->>'total')::double AS cost_usd
FROM records r
JOIN records c ON c.trace_id = r.trace_id AND c.attributes ? 'operation.cost'
WHERE r.span_name = 'support ticket {model}'
GROUP BY r.attributes, r.duration
ORDER BY cost_usd DESC
```
Each `handle_ticket` call starts its own trace, so joining on `trace_id` picks up only that ticket's model requests. If one trace handles several tickets, `llm_s` adds up the model time of all of them.

| Triage model | Cost per ticket | Wall time | Time in model requests | 
|---|---|---|---|
| Claude Sonnet 5.5 | $0.01689 | 16.56s | 15.04s | 
| Claude Haiku 5.5 | $0.00127 | 14.71s | 13.24s | 
| GPT-6 Luna | $0.00100 | 12.47s | 10.40s | 

This is one run per model, so it's an illustration and not a benchmark. Haiku was 13x cheaper per ticket than Sonnet and 1.85 seconds faster. Swapping the model changed the cost a lot and the latency very little, because the drafter and the vector search are in all three runs.

Here is the Haiku run, to compare with the Sonnet tree above:

Explore the spans above, or [open the full trace](https://logfire-eu.pydantic.dev/public-trace/b03f3ded-f4fe-490c-b44f-cdaf9c2e2f83?spanId=a9878f42b8f77ffa).

## Cost per ticket, per customer, per feature

"Which model is expensive" is the question a billing page answers. The questions I get asked are "what does a ticket cost" and "which customer is expensive", and the provider has no idea what a ticket or a customer is.

Two things in Logfire make these one query each.

**Cost is totaled onto every parent span.** The cost of each model request is added to all of its ancestors in a `logfire.metrics` attribute, including spans you open yourself. So the `support ticket` span has the cost of everything beneath it, sub-agent included:

```sql
SELECT attributes->>'ticket_id' AS ticket,
       attributes->>'model' AS model,
       duration AS wall_s,
       (attributes->'logfire.metrics'->'operation.cost'->>'total')::double AS cost_usd
FROM records
WHERE span_name = 'support ticket {model}'
ORDER BY cost_usd DESC
```
For the Sonnet run this returns 0.0168909, the same value as `result.usage.cost` in Python. Name the span after a feature instead of a ticket and you have cost per feature. Two caveats: [metrics in spans](https://pydantic.dev/docs/logfire/reference/metrics-in-spans/) is marked experimental, and the totals only include spans from the same process. Across services, join on `trace_id` as in the query above.

**Baggage puts the customer on every model request.** With `logfire.set_baggage(customer=...)` around the request, each `chat` span has a `customer` attribute, so cost per customer is a `GROUP BY`:

```sql
SELECT attributes->>'customer' AS customer,
       sum((attributes->>'operation.cost')::double) AS cost_usd,
       count(*) AS model_calls
FROM records
WHERE attributes ? 'operation.cost' AND attributes ? 'customer'
GROUP BY customer
ORDER BY cost_usd DESC
```
Running the code above for two more tickets gave:

| customer | cost\_usd | model\_calls | 
|---|---|---|
| Priya | 0.016498 | 4 | 
| Tomasz | 0.001021 | 4 | 

Priya's ticket went to Sonnet and Tomasz's to Haiku. Put a user ID or a tenant ID in the baggage instead and the same query gives cost per user or per tenant.

One thing to copy from these queries: filter on `attributes ? 'operation.cost'` and not on `gen_ai.request.model`. In my runs the Anthropic SDK emitted its own `anthropic.messages.create` span under each `chat` span, with the same token counts and no cost. Filtering on the model attribute counts every token twice.

`operation.cost` itself is an estimate. Pydantic AI calculates it in your process from the token counts using [genai-prices](https://github.com/pydantic/genai-prices), or takes the cost reported by the Pydantic AI Gateway when the request goes through it. It won't match your invoice to the cent if you have negotiated or batch pricing.

## Latency: averages, and time to first token

Latency is the `duration` column, on every span. Cost and latency per model is one query:

```sql
SELECT attributes->>'gen_ai.request.model' AS model,
       count(*) AS calls,
       sum((attributes->>'operation.cost')::double) AS cost_usd,
       avg(duration) AS avg_s,
       approx_percentile_cont(0.95) WITHIN GROUP (ORDER BY duration) AS p95_s
FROM records
WHERE attributes ? 'operation.cost'
GROUP BY model
ORDER BY cost_usd DESC
```
| model | calls | cost\_usd | avg\_s | p95\_s | 
|---|---|---|---|---|
| claude-sonnet-5-5 | 3 | 0.01612 | 3.06 | 5.15 | 
| claude-haiku-5-5 | 7 | 0.00263 | 3.50 | 5.43 | 
| gpt-6-luna | 4 | 0.00064 | 2.05 | 3.73 | 

Across my demo runs Haiku has a higher average latency than Sonnet. That's the drafter's thinking tokens again. With a handful of calls this proves nothing about the models, but it shows how little a per-model average says about where the time goes. Bill Easton covered the aggregate view in [The average run is lying to you](https://pydantic.dev/articles/logfire-agents-llms-view).

For anything a user watches stream in, duration is the wrong number. What they feel is the wait before the first token. Pydantic AI records this on the `chat` span for streamed runs:

Open the **Details** tab on the `chat` span above, or [open the full trace](https://logfire-eu.pydantic.dev/public-trace/2486de8c-46cf-4c11-95be-1ae0cf4e6b4c?spanId=bc2d30898d4a61bf). The request took 1.87 seconds and the first token arrived after 0.68. A streamed GPT-6 Luna request finished sooner, in 1.33 seconds, but its first token took 1.00.

The attribute name is changing. Pydantic AI 2.66 writes `gen_ai.client.operation.time_to_first_chunk`, and newer versions write `gen_ai.response.time_to_first_chunk` following the OpenTelemetry GenAI conventions, so read both:

```sql
SELECT attributes->>'gen_ai.request.model' AS model,
       duration AS duration_s,
       coalesce(
         (attributes->>'gen_ai.response.time_to_first_chunk')::double,
         (attributes->>'gen_ai.client.operation.time_to_first_chunk')::double
       ) AS ttft_s
FROM records
WHERE span_name LIKE 'chat %'
  AND (attributes ? 'gen_ai.response.time_to_first_chunk'
    OR attributes ? 'gen_ai.client.operation.time_to_first_chunk')
```
Non-streamed runs have no time to first token on the `chat` span. The `span_name` filter is there because the Anthropic SDK's own span sets the attribute on every request, streamed or not.

## LLM cost alerts and spend limits

Once cost is a column you can alert on it. This query returns a row when the total passes $50, and a Logfire alert can fire when a query starts returning rows. The alert's **Look at rows from** setting decides which window the total covers: set it to the last 24 hours for a rolling daily cap. The docs have a [cost tracking cookbook](https://pydantic.dev/docs/logfire/cookbook/track-llm-cost/) with the full setup.

```sql
SELECT sum((attributes->>'operation.cost')::double) AS cost_usd
FROM records
WHERE attributes ? 'operation.cost'
HAVING sum((attributes->>'operation.cost')::double) > 50
```
An alert tells you afterwards. To stop a run, Pydantic AI takes a cost limit:

```python
from decimal import Decimal
from pydantic_ai import UsageLimits
await support.run(email, model=model, usage_limits=UsageLimits(request_limit=10, cost_limit=Decimal('0.005')))
```
The limit is checked after each response, so the request that crosses it has already been paid for. When I ran this, `UsageLimitExceeded` was raised at $0.0106 against the $0.005 limit. Treat it as a stop for runaway loops and keep `request_limit` alongside it. For a limit enforced outside the application, the [Pydantic AI Gateway](https://pydantic.dev/articles/logfire-ai-gateway) has daily, weekly, and monthly spend limits per key, project, and member.

## Cost tracking with OpenAI, Anthropic, and other SDKs

Everything above uses Pydantic AI, where `operation.cost` is always set. With `logfire.instrument_openai()` or `logfire.instrument_anthropic()` it's set once you run `uv add genai-prices`. Any other library or language that emits OpenTelemetry `gen_ai.*` spans gets token badges and a cost estimate in the trace view. That estimate is calculated in the browser, so it isn't available to SQL unless the code sets `operation.cost` itself.

The [LLM observability page](https://pydantic.dev/logfire/llm-observability) covers the rest of what Logfire does with these spans, and the three traces in this post are public if you want to click through them.
