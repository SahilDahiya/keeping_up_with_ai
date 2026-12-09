---
title: Durable Pydantic AI agents with Hatchet
kind: blog
topic: agents
subtopic: harness
secondary_topics:
- infra-platform/deployment
summary: Pydantic AI 2.78 adds HatchetDurability, a durable-execution backend where
  each model request, MCP call, and tool call runs as a Hatchet child task logged
  to Postgres, so a crashed worker's run resumes on another worker and replays finished
  steps from the log instead of re-running them; a demo SIGKILLs a worker mid-refund
  to show the customer isn't charged twice.
triage: null
skip_reason: null
source: pydantic
url: https://pydantic.dev/articles/hatchet-pydantic-ai
author: Laís Carvalho
published: '2026-12-08'
fetched: '2026-12-09T06:14:26Z'
classifier: claude
taxonomy_rev: 2
words: 1997
content_sha256: f9f225dd42302827bc407ba28cf0c7270fa83bf4fa4c3373d3834b19c8e742e2
---

# Durable Pydantic AI agents with Hatchet

![Hatchet and Pydantic](https://pydantic.dev/assets/blog/hatchet-pydantic-ai/hatchet-pydantic.png)


[Pydantic AI](https://pydantic.dev/pydantic-ai) 2.78 ships `HatchetDurability`, a durable execution backend for [Hatchet](https://hatchet.run/?utm_source=pydantic&utm_medium=partnership&utm_campaign=hatchet-pydantic-ai). Attach it to an agent, call the agent from a Hatchet durable task, and each model request, MCP call, and tool call runs as a child task whose result Hatchet writes to the durable task's event log. When the worker dies mid-run, the run moves to another worker and replays from that log. Steps that already finished hand back their recorded results instead of running again.

Matt Kaye from Hatchet built the backend ([#13776](https://github.com/pydantic/pydantic-ai/pull/13776)), and it landed in [#15743](https://github.com/pydantic/pydantic-ai/pull/15743). Hatchet joins [Temporal](https://pydantic.dev/docs/ai/capabilities/durable_execution/temporal/), [DBOS](https://pydantic.dev/docs/ai/capabilities/durable_execution/dbos/), [Prefect](https://pydantic.dev/docs/ai/capabilities/durable_execution/prefect/), [Restate](https://pydantic.dev/docs/ai/capabilities/durable_execution/restate/), and the other [durable execution engines](https://pydantic.dev/docs/ai/capabilities/durable_execution/overview/) Pydantic AI supports.

Hatchet is an MIT-licensed orchestration engine for background tasks, agents, and durable workflows. It keeps its state in Postgres, runs your code on your own workers, and adds queues, retries, rate limits, and worker routing on top. You can self-host it, use Hatchet Cloud, or, for local development, let the Python SDK download the engine and start it as a subprocess of your script.

## Kill the worker halfway through

Durability is easiest to judge by breaking something. The agent below handles a refund: it looks up an order, refunds it through a payment provider, and emails the customer a confirmation. The dangerous moment is between the refund and the email. If the process dies there and the run starts over, the customer gets refunded twice.

The demo kills the worker at exactly that moment, with `SIGKILL`, the first time the email tool runs. Then it runs again and checks the ledger.

The full code is in [a gist](https://gist.github.com/laisbsc/90c3f0ecce5b0a275089ac5b82678d0e). It needs nothing beyond `uv` and a model key: Hatchet's [embedded mode](https://docs.hatchet.run/v1/embedded?utm_source=pydantic&utm_medium=partnership&utm_campaign=hatchet-pydantic-ai) downloads the engine and a bundled Postgres on first run, with no account and no Docker.

```bash
uv add 'pydantic-ai-slim[hatchet,logfire,openai]' 'hatchet-sdk[otel]'
export PYDANTIC_AI_GATEWAY_API_KEY='your-gateway-api-key'
```
In this example, the model goes through [Pydantic AI Gateway](https://pydantic.dev/ai-gateway), so swapping providers is a change to the model string. To call a provider directly with its own key, drop the `gateway/` prefix from the model string and set that provider's key instead, such as `OPENAI_API_KEY`.

The tools are async, as real payment and email calls would be. `issue_refund` appends to a ledger file in place of the payment provider, and `send_confirmation_email` kills its own process the first time it is called:

```python
async def issue_refund(order_id: str, amount: float, reason: str) -> str:
    """Refund an order through the payment provider. Returns the refund ID."""
    refund_id = f'rf_{order_id}_{len(read_lines(LEDGER)) + 1}'
    append_line(LEDGER, {
        'refund_id': refund_id,
        'order_id': order_id,
        'amount': amount,
        'reason': reason,
    })
    print(f'  ran issue_refund: {refund_id} for ${amount:.2f}')
    return refund_id
async def send_confirmation_email(to: str, subject: str, body: str) -> str:
    """Email the customer."""
    if not KILLED.exists():
        KILLED.touch()
        print('  worker killed (SIGKILL) before the email went out', flush=True)
        logfire.force_flush()
        os.kill(os.getpid(), signal.SIGKILL)
    append_line(OUTBOX, {'to': to, 'subject': subject})
    print(f'  ran send_confirmation_email to {to}')
    return 'sent'
```
Making the agent durable is one capability and one task:

```python
from datetime import timedelta
from hatchet_sdk import (
    ClientConfig,
    DurableContext,
    EmbeddedHatchetConfig,
    Hatchet,
)
from pydantic_ai import Agent
from pydantic_ai.durable_exec.hatchet import HatchetDurability
hatchet = Hatchet.from_embedded(
    ClientConfig(embedded=EmbeddedHatchetConfig(version='v0.123.2'))
)
durability = HatchetDurability(
    hatchet, task_config={'execution_timeout': timedelta(minutes=10)}
)
agent = Agent(
    'gateway/openai:gpt-6.1-sol',
    name='refund_desk',
    instructions=(
        'You handle refund requests. Look up the order first. '
        'Refund damaged items in full, then email the customer a confirmation '
        'with the refund ID. Refund an order at most once.'
    ),
    tools=[look_up_order, issue_refund, send_confirmation_email],
    output_type=RefundOutcome,
    capabilities=[durability],
)
@hatchet.durable_task(
    name='handle_refund_request',
    input_validator=RefundRequest,
    execution_timeout=timedelta(minutes=10),
)
async def handle_refund_request(
    input: RefundRequest, ctx: DurableContext
) -> RefundOutcome:
    result = await agent.run(f'Order {input.order_id}: {input.message}')
    return result.output
worker = hatchet.worker(
    'refund-worker', workflows=[handle_refund_request, *durability.workflows]
)
```
The agent's `name` goes into every task name Hatchet registers, so it has to be unique on the tenant and stay the same across deploys. `durability.workflows` holds the child tasks the capability registered, model requests and tool calls among them. Any worker on the tenant that registers them can run them, so the durable task and its child tasks don't have to share a machine.

Outside a durable task, `HatchetDurability` does nothing, and the agent runs in-process as usual. That keeps unit tests free of a running engine.

The script starts a run the first time and saves its ID. The second time, it starts a worker and waits for that same run to finish:

```text
$ uv run main.py --reset
Started run b9f6771a-e36c-446e-b664-7dc0b0d8a5dc
  ran look_up_order('1042')
  ran issue_refund: rf_1042_1 for $249.00
  worker killed (SIGKILL) before the email went out
$ uv run main.py
Resuming run b9f6771a-e36c-446e-b664-7dc0b0d8a5dc from Hatchet's event log
  ran send_confirmation_email to sam@example.com
Reply to customer: Full refund of 249 issued for order 1042. Refund ID: rf_1042_1. Confirmation emailed to sam@example.com.
Refunds issued: 1   Emails sent: 1
```
The second run never prints `ran issue_refund`. About a minute after it started, Hatchet gave the run to the new worker and ran the durable task's code from the top. The agent loop called the model three times and two tools again, and each of those calls came straight back from the event log with its recorded result. The email task was still unfinished, so it ran for real, and so did the final model request that wrote the reply.

Replays are strict. Hatchet compares each child task the durable task spawns against the one it recorded, input included, and fails the run with a `NonDeterminismError` if they differ. `HatchetDurability` records the run's start time in the event log and stamps every message from that clock, so the timestamps in the message history a replay rebuilds match the original's.

## Tracing the crash in Pydantic Logfire

A crash and a replay are two processes, possibly on two machines. In [Pydantic Logfire](https://pydantic.dev/logfire) they show up as one trace, as long as the trace context travels with each task. Hatchet's OpenTelemetry instrumentor does that: it writes the context into the metadata of every task it spawns and reads it back when the task starts.

```python
import logfire
from hatchet_sdk.opentelemetry.instrumentor import HatchetInstrumentor
from opentelemetry.trace import get_tracer_provider
logfire.configure(service_name='refund-desk', send_to_logfire='if-token-present')
logfire.instrument_pydantic_ai()
HatchetInstrumentor(
    tracer_provider=get_tracer_provider(),
    config=hatchet.config,
    enable_hatchet_otel_collector=False,
).instrument()
```
`hatchet-sdk[otel]` provides the instrumentor. Passing [Logfire](https://pydantic.dev/logfire)'s tracer provider sends Hatchet's spans, task starts and child runs, to the same place as the agent's. With `send_to_logfire='if-token-present'`, the demo still runs on a machine with no Logfire project and sends nothing.

The first half of the trace is the run that died. Its durable task span never closes, because the process that held it was killed, so the model requests and tool calls under it sit there without an end. The second half hangs off the same trace under a fresh `refund_desk run`. Four model request spans appear in it. The three that came from the event log finish in milliseconds. The last one waits on the model.

That contrast is the quickest way to check that a replay did what you expected. A replayed span that takes seconds means a step ran again when it should have come from the log.

The demo calls `logfire.force_flush()` before it kills itself, so the spans of the first run reach Logfire. A real `SIGKILL` loses whatever spans were still waiting in the export buffer.

## Workers, retries, and rate limits

Hatchet registers each child task once, with its own retries, timeout, and rate limits. `task_config` is the base for all of them: by default a 60-second `execution_timeout` and no retries. `model_task_config` and `toolset_task_config` (keyed by toolset ID) merge on top. The capability registers its tasks with these settings when it is attached to the agent, so they go in the `HatchetDurability(...)` call the agent is built with. For an agent with a `search` toolset, that call could look like this:

```python
from datetime import timedelta
from hatchet_sdk import RateLimit
durability = HatchetDurability(
    hatchet,
    task_config={'execution_timeout': timedelta(minutes=2)},
    model_task_config={'retries': 3, 'backoff_factor': 2},
    toolset_task_config={
        'search': {'rate_limits': [RateLimit(static_key='search-api', units=1)]},
    },
)
```
Errors another attempt cannot fix, such as a rejected request or an exhausted quota, fail the task without a retry. Retried or not, the durable task gets the same Pydantic AI exception the model raised, so `ModelFallback` and your error hooks behave as they do outside Hatchet.

A rate limit keyed on `search-api` holds across every agent and worker on the tenant. That is a limit on the API's quota rather than on one process's enthusiasm.

Run options apply each time a task is spawned, and a tool's `'hatchet'` metadata can set them. This sends one tool from an `audio` toolset to workers labeled for it. Pass the toolset to the agent with `toolsets=[audio]` when you build it, so `HatchetDurability` registers a task for it:

```python
from hatchet_sdk import DesiredWorkerLabel
from pydantic_ai import FunctionToolset
audio = FunctionToolset(id='audio')
gpu_only = [DesiredWorkerLabel(key='gpu', value='true')]
@audio.tool_plain(metadata={'hatchet': {'desired_worker_labels': gpu_only}})
async def transcribe(audio_url: str) -> str: ...
```
## Watching a run from outside the task

A durable task runs on a worker, but the person waiting for its answer is usually somewhere else, behind an API. `event_stream=True` publishes the run's events to a Hatchet [durable stream](https://docs.hatchet.run/home/durable-streams?utm_source=pydantic&utm_medium=partnership&utm_campaign=hatchet-pydantic-ai), and `stream_agent_events()` reads them back typed and in order. The capability attached to the agent is the one that publishes, so add `event_stream=True` to the `HatchetDurability(...)` call in the first example rather than creating a second one. The caller then starts the run without waiting for its result and reads the events as they arrive:

```python
request = RefundRequest(
    order_id='1042',
    message='My espresso grinder arrived with a cracked hopper.',
)
ref = await handle_refund_request.aio_run(request, wait_for_result=False)
async for event in durability.stream_agent_events(ref.workflow_run_id):
    print(event)
```
Model events are published from the model request task as the model produces them, so tokens stream through mid-run. A replayed durable task publishes its events again, and the iterator yields each one once. The stream ends with an `AgentRunResultEvent` carrying the result. Durable streams have to be turned on for the Hatchet tenant first.

## Before you ship

- **Everything crossing a task boundary is JSON.** `deps`, `model_settings`, and run metadata have to serialize with Pydantic's `TypeAdapter`. A `Model` instance cannot cross, so register the models a run may switch to with `models=` and refer to them by key.
- **The event log keeps everything.** Prompts, model responses, tool arguments and results, and `deps` are all stored. Read credentials from the worker's environment, not from `deps`.
- **API tokens can call the agent's tasks directly.** The model, tool, and MCP tasks are ordinary Hatchet tasks, so anyone with a tenant API token allowed to trigger runs can start one with input of their choosing, skipping the checks in your durable task. Give each token only the [capabilities](https://docs.hatchet.run/v1/api-tokens?utm_source=pydantic&utm_medium=partnership&utm_campaign=hatchet-pydantic-ai) it needs.
- **Build the agent at module level.** Its tasks have to be registered with the worker before a durable task runs, so attaching `HatchetDurability` inside one raises a `UserError`.
- **The step that was running when the worker died runs again.** Hatchet only has results for the child tasks that finished. If a tool dies after its side effect lands but before Hatchet records the result, the new worker repeats the side effect. Send the payment provider an idempotency key, such as the order ID, so a repeated refund call returns the first refund instead of issuing a second.

## Try it

Run the demo twice and check the ledger, then point `Hatchet()` at a real engine: [Hatchet Cloud](https://cloud.hatchet.run/?utm_source=pydantic&utm_medium=partnership&utm_campaign=hatchet-pydantic-ai) or a [self-hosted](https://docs.hatchet.run/self-hosting?utm_source=pydantic&utm_medium=partnership&utm_campaign=hatchet-pydantic-ai) one. The agent code does not change.

- The [Hatchet durable execution docs](https://pydantic.dev/docs/ai/capabilities/durable_execution/hatchet/) cover every option above, plus parallel tool calls, run timeouts, and running an async tool inside the durable task with `durable=False`.
- The [durable execution overview](https://pydantic.dev/docs/ai/capabilities/durable_execution/overview/) compares Hatchet with the other engines, for when you are choosing one.
- [Hatchet's docs](https://docs.hatchet.run/?utm_source=pydantic&utm_medium=partnership&utm_campaign=hatchet-pydantic-ai) explain durable tasks, the event log, and what a replay checks.
- [Pydantic Logfire](https://pydantic.dev/logfire) turns each run, replays included, into a trace you can query with SQL. The [Logfire MCP server](https://pydantic.dev/docs/logfire/guides/mcp-server/) lets your coding agent read those traces back while you debug a replay.

Thanks to Matt and the Hatchet team for building this, and for sticking with it through their 2.0 SDK. If you run agents on Hatchet, tell us how it goes in the [Pydantic Slack](https://pydantic.dev/docs/logfire/join-slack/) or on [GitHub](https://github.com/pydantic/pydantic-ai).
