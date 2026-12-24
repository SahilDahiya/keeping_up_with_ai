---
title: LLM access for every team without sharing API keys
kind: blog
topic: product-engineering
subtopic: security
secondary_topics:
- infra-platform/cost
summary: Shows how to give each team its own Pydantic AI Gateway key, so provider
  API keys are never shared, with stacking daily/weekly/monthly/total dollar spending
  limits per key, project, member and organization that return a 403 once exceeded;
  demonstrated with a 3-team test where a $1 lifetime cap on one key stopped it at
  $1.03.
triage: null
skip_reason: null
source: pydantic
url: https://pydantic.dev/articles/llm-access-without-shared-api-keys
author: Laís Carvalho
published: '2026-12-22'
fetched: '2026-12-24T06:12:19Z'
classifier: claude
taxonomy_rev: 2
words: 2050
content_sha256: 3595152c35462c84c3cd8d1bb674f48963f394cdf82b0daa034604029a521c70
---

# LLM access for every team without sharing API keys

This post shows how to let every team in a company call LLMs without handing any of them a provider key. It also covers capping what each team spends, charging that spend back to the team, and keeping one busy application from using up a provider quota the others share.

To give every team access to LLMs without sharing API keys, keep the provider keys in Pydantic AI Gateway and issue each team its own Gateway API key in a Pydantic [Logfire](https://pydantic.dev/logfire) project. Each key can carry a daily, weekly, monthly, or total limit in dollars. Revoking or capping one team's key leaves the provider keys and other teams untouched.

I tested it with three invented teams, support, research, and growth, each holding its own Pydantic AI Gateway key in one Logfire project, with a $1 lifetime limit on the growth key. The request that took growth's recorded spend from $0.99 to $1.03 was answered, and the Gateway refused every growth request after it with a 403. Support and research kept getting answers the whole time, and none of the three services ever held an OpenAI or Anthropic key.

The limits only count requests routed through the Gateway, and a request already in flight when a team crosses its limit still completes.

## One Gateway API key per team

[Pydantic AI Gateway](https://pydantic.dev/logfire/ai-gateway) is part of Pydantic Logfire and is managed in your Logfire organization. The organization holds the provider credentials: built-in providers, billed from a prepaid Logfire balance, or your own provider keys. Teams get Gateway keys, which start with `pylf_`. The Gateway removes the team's key from each request before forwarding it, so the provider only ever sees the organization's credential.

Every Gateway key belongs to a Logfire project, and every Logfire object has a job in this setup:

| Logfire object | What it holds in this setup | 
|---|---|
| Organization | The provider credentials, and an optional organization-wide limit | 
| Project, one per team | The team's traces and Gateway spans, and an optional project limit | 
| Project key, one per service | One service's access, with its own limits and expiry | 
| Personal key, one per developer | One developer's access for local work, under the member's limit | 

Admins manage providers, project keys, and the organization, project, and member limits. Members create, reveal, and manage their own personal keys.

The Gateway writes each request's span to the project its key belongs to, so the project layout decides who sees what:

- **One project per team.** The team's traces and its Gateway spans sit together, the project limit is the team's budget, and **Spending → Projects** shows the per-team total.
- **One shared project, one key per team.** All the Gateway spans are in one place, so one SQL query groups spend by key. My demo uses this layout.

To set it up, open **AI Inference → Gateway** in Logfire and click **Enable recommended setup**, which turns the Gateway on, checks the built-in providers, enables telemetry for a project, and creates a first key. Then create a key for each team on the **API keys** page, and set its limits in the same form. The [AI Gateway docs](https://pydantic.dev/docs/logfire/manage/ai-gateway/) cover each step. For coding agents on developer laptops, where a long-lived key on disk is the risk, [Launch AI tools without storing API keys](https://pydantic.dev/articles/logfire-gateway-launch) shows how to run them through the Gateway with a short-lived session instead.

## Point each team's code at the Gateway

A team's service needs two values: its own Gateway key, and a Logfire write token for its project. With [Pydantic AI](https://pydantic.dev/docs/ai/overview/), the `gateway/` prefix on the model name routes the request through the Gateway, and the base URL is inferred from the key's region.

```bash
uv add pydantic-ai logfire
```
```python
import logfire
from pydantic_ai import Agent
logfire.configure(service_name='support-bot')
logfire.instrument_pydantic_ai()
agent = Agent(
    'gateway/anthropic:claude-sonnet-5-5',
    instructions='You draft short, friendly replies to customer support emails.',
)
if __name__ == '__main__':
    result = agent.run_sync('My standing desk arrived with a bent leg. What can you do?')
    print(result.output)
```
Run it with `PYDANTIC_AI_GATEWAY_API_KEY` set to the support team's key and `LOGFIRE_TOKEN` set to a write token for the support project. The research team runs the same code with its own key, and so does growth. Nothing in the code names a provider key.

A team that uses the OpenAI SDK directly points the client at the Gateway's OpenAI route instead. The base URL is `https://gateway-us.pydantic.dev/proxy` for the US region and `https://gateway-eu.pydantic.dev/proxy` for the EU, followed by the route.

```bash
uv add openai logfire
```
```python
import os
import logfire
from openai import OpenAI
logfire.configure(service_name='research-notebooks')
logfire.instrument_openai()
client = OpenAI(
    api_key=os.environ['PYDANTIC_AI_GATEWAY_API_KEY'],
    base_url='https://gateway-us.pydantic.dev/proxy/openai',
)
if __name__ == '__main__':
    response = client.chat.completions.create(
        model='gpt-6-luna',
        messages=[{'role': 'user', 'content': 'Name one use for a per-team API key, in ten words.'}],
    )
    print(response.choices[0].message.content)
```
## Set a spending limit on each team's key

Open the key on the **API keys** page, click **Edit**, and enter a **Daily**, **Weekly**, **Monthly**, or **Total** limit under **Spending Limits**. Limits are whole US dollars. An empty field means no limit at that level, and `0` blocks every request. Daily limits reset at midnight UTC, weekly limits on Sunday, and monthly limits at the end of the month. A total limit covers the key's lifetime and never resets.

The same windows exist one level up. The **Spending** page sets daily, weekly, and monthly limits for each project, each member, and the whole organization, and every Gateway plan includes them, the free Personal plan too. Limits stack: with a $100 monthly organization limit and a $20 monthly limit on the support key, support stops at $20, and its spend also counts toward the shared $100. When a project limit is reached, every key in that project stops, which is how a team with several services gets one budget.

When any of those limits is reached, the Gateway refuses the key's requests with `403 Forbidden - Spending limit exceeded` until the window resets. A total limit has no window, so a key that reaches one stays refused until someone raises or clears the limit. The check runs before the Gateway calls the provider, so a refused request costs nothing. The Gateway records a request's cost only once its response is complete, so the request that takes a key over its limit still finishes and is billed, as does any request from that key already in flight. In my run, growth's $1 limit stopped at $1.03, 3 cents over.

Here is each key over the whole test, which ran on Claude Opus 5.5, Haiku 5.5, and Sonnet 5.5. Spend is what the Gateway recorded:

| Team and key limit | Requests answered, refused with 403 | Spend | 
|---|---|---|
| support, $20 a month | 83 answered, 0 refused | $0.50 | 
| research, $20 a month | 82 answered, 0 refused | $0.53 | 
| growth, $1 total | 75 answered, 4 refused | $1.03 | 

In the team's code, a spent budget is an exception like any other HTTP error from the model. Pydantic AI raises it as `ModelHTTPError` with the Gateway's status code and body, so a service can decide what to do instead of failing the request:

```python
import logfire
from pydantic_ai import Agent
from pydantic_ai.exceptions import ModelHTTPError
logfire.configure(service_name='support-bot')
logfire.instrument_pydantic_ai()
agent = Agent(
    'gateway/anthropic:claude-sonnet-5-5',
    instructions='You draft short, friendly replies to customer support emails.',
)
def draft_reply(email: str) -> str | None:
    try:
        return agent.run_sync(email).output
    except ModelHTTPError as e:
        if e.status_code == 403 and 'Spending limit exceeded' in str(e.body):
            # A key, project, member, or organization limit is spent.
            # Periodic limits reset with their window; a total limit stays spent until raised.
            logfire.warn('LLM budget spent, sending ticket to a person', error=str(e.body))
            return None
        if e.status_code == 402:
            # The organization's prepaid balance for built-in providers is empty.
            logfire.error('Gateway balance empty, sending ticket to a person', error=str(e.body))
            return None
        raise
if __name__ == '__main__':
    print(draft_reply('My standing desk arrived with a bent leg. What can you do?'))
```
The body check matters because an expired or disabled key also answers 403, with a different message. A 402 comes from the organization instead: built-in providers draw on its prepaid Gateway balance, and when that runs out with auto-recharge off, every key gets `402 Payment Required` with `error_code` set to `credits_exhausted`, whatever its own limit. Turning on auto-recharge in the Gateway settings keeps that from happening.

On Enterprise and self-hosted Logfire, [spending policies](https://pydantic.dev/docs/logfire/manage/ai-gateway/spending-policies/) add budgets scoped to one provider or one model, an alert-only mode that records an overage without blocking, and a split that gives every key or every member its own budget. They are experimental and turned on through Early Access. The included key, project, member, and organization limits above need neither.

## Charge back LLM costs to each team

Charging back LLM costs to business units starts with spend broken down by team, and the Gateway records it two ways from the same requests.

The **Spending** page in Logfire shows usage for the organization, broken down by project, member, and API key. With one project per team, **Spending → Projects** is the chargeback: one row per team, in dollars.

The Gateway also writes a span for every request into the key's project, with the key's ID in `gateway.api_key.id` and the billed cost in `gen_ai.usage.cost.amount`, in US dollars. With one shared project, this query is the chargeback for the period you select:

```sql
SELECT attributes->>'gateway.api_key.id' AS api_key_id,
       count(*) AS requests,
       round(sum((attributes->>'gen_ai.usage.cost.amount')::double)::numeric, 4) AS cost_usd
FROM records
WHERE attributes ? 'gateway.api_key.id'
  AND attributes ? 'gen_ai.usage.cost.amount'
GROUP BY api_key_id
ORDER BY cost_usd DESC
```
The span carries the key's ID, not its name, so keep the mapping from key ID to team next to whatever turns these totals into an invoice. For the three demo keys, the query returned this, with the team names added from that mapping:

| `api_key_id` | Team | `requests` | `cost_usd` | 
|---|---|---|---|
| `a9bb8ccb-…` | growth | 75 | 1.0321 | 
| `eda7efa7-…` | research | 82 | 0.5305 | 
| `26356d20-…` | support | 83 | 0.5013 | 

When a team needs to split its own spend, for example between cost centers, send the split as OpenTelemetry baggage. The Gateway copies each baggage entry onto its span as an attribute, and the `gateway/` provider in Pydantic AI sends the baggage for you:

```python
with logfire.set_baggage(cost_center='support-europe'):
    result = agent.run_sync('My standing desk arrived with a bent leg. What can you do?')
```
Then group by `attributes->>'cost_center'` instead of the key ID. The Gateway does not send baggage to the model provider, and everyone with access to the project can read it, so keep personal data and secrets out of it. Cost per customer works the same way, and [LLM cost tracking and latency in one trace](https://pydantic.dev/articles/llm-cost-tracking-latency-one-trace) has the queries for it.

## Rate limits per application and provider quotas

Pydantic AI Gateway limits each key by dollars spent, not by requests per minute. To protect a provider quota per application, give each application its own key with a daily limit sized to its share, and route it through a Gateway endpoint with a second provider, so a 429 from the first provider sends the request on to the next.

A daily dollar limit caps the most quota one application can take in a day: once its key passes the limit, its requests stop at the Gateway and never reach the provider. It does not smooth a burst inside that day. If an application needs a requests-per-minute ceiling, for example because a batch job would otherwise fire a thousand requests at once, keep that ceiling in the application, with a semaphore or a queue that holds requests back.

A [Gateway endpoint](https://pydantic.dev/docs/logfire/manage/ai-gateway/endpoints/) gives an application one route in front of several providers. Providers with a higher priority are tried first, and weights split traffic within a priority group. When a provider answers 429 or a 5xx error, the Gateway retries the request on the next provider, so one provider's rate limit does not become an outage for every application behind it. Both providers must accept the model name and request format the application sends, because failover does not translate one into the other.

The Gateway's other controls, guardrails for sensitive data in prompts and per-provider lists of allowed and blocked models, are on [the AI Gateway page](https://pydantic.dev/logfire/ai-gateway).
