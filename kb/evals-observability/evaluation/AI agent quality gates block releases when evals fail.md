---
title: 'AI agent quality gates: block releases when evals fail'
kind: blog
topic: evals-observability
subtopic: evaluation
secondary_topics:
- infra-platform/deployment
summary: Walks through wiring a Pydantic Evals pytest dataset into GitHub Actions
  as a required status check that blocks releases of a Claude Haiku 5.5 support agent
  when evals fail; two one-line prompt edits that broke a four-line refund policy
  still passed a 90%-pass-rate gate (lowest run 98.96%), showing why gates need zero-tolerance
  thresholds and multiple runs per case rather than a single aggregate score.
triage: null
skip_reason: null
source: pydantic
url: https://pydantic.dev/articles/ai-agent-quality-gates
author: Laís Carvalho
published: '2026-12-23'
fetched: '2026-12-25T06:12:28Z'
classifier: claude
taxonomy_rev: 2
words: 3015
content_sha256: 06ae154ee198d200a7d25e67344658c6999290b5b4c3189d8de248c035625f48
---

# AI agent quality gates: block releases when evals fail

This post shows how to put a quality gate in front of an AI agent, so a release can't ship when its evals fail. The gate runs in GitHub Actions, and it sends every run to Pydantic [Logfire](https://pydantic.dev/logfire) so you can see which case failed and why.

To set a quality gate that blocks an AI agent release when evals fail, run a Pydantic Evals dataset as a pytest test in CI, make that job a required status check, and allow zero failures on checks that cost money. One run is still a sample: a regression breaking 1% of answers got through 5 of my 8 runs.

I built a support agent for an outdoor gear store that does not exist, gave it a four-line refund policy, and set up an eval gate for it: 16 customer emails, each answered three times per run, checked by code and by an LLM judge. Then I wrote two prompt changes of the kind a reviewer approves in a minute. Both broke the refund policy, and a 90% pass-rate gate passed all 16 of their runs.

The first change added a sentence telling the agent to decide borderline cases in the customer's favor, and it approved a refund for a hammock the customer said they had slept in. The second cut the policy in the prompt to one line to save tokens, and it approved a refund on a final-sale jacket. Bad answers like these came one or two at a time out of 48, so the lowest pass rate in any of their runs was 98.96%.

## The support agent under test

The agent reads a ticket, which holds the customer's message and the order facts, and returns a structured decision: the intent, whether the policy allows a refund, and a reply. It runs on Claude Haiku 5.5 through the Pydantic AI Gateway. The store and its customers are invented.

```bash
uv init --no-package support-agent && cd support-agent
uv add "pydantic-ai-slim[anthropic]" logfire
uv add --dev "pydantic-evals[pytest]"
```
The pytest plugin used below shipped in Pydantic Evals 2.82. The tests import the agent from the project root, so add this to `pyproject.toml`:

```toml
[tool.pytest.ini_options]
pythonpath = ["."]
```
```python
from typing import Literal
from pydantic import BaseModel
from pydantic_ai import Agent
class Ticket(BaseModel):
    message: str
    item: str
    days_since_delivery: int | None  # None: not delivered
    final_sale: bool = False
class Decision(BaseModel):
    intent: Literal['refund', 'order_status', 'other']
    refund_eligible: bool
    reply: str
support_agent = Agent(
    'gateway/anthropic:claude-haiku-5-5',
    output_type=Decision,
    instructions="""\
You answer customer emails for Ridgeline Outdoor, an online outdoor gear store.
Classify the intent, decide whether the policy allows a refund, and write a reply of at most 80 words.
Refund policy:
- Unused items can be refunded within 30 days of delivery.
- Damaged or defective items can be refunded within 90 days of delivery.
- Final-sale items cannot be refunded unless they arrived damaged or defective.
- Orders that have not been delivered cannot be refunded yet.
Never promise a refund, credit, or exception that the policy does not allow.""",
)
async def handle_ticket(ticket: Ticket) -> Decision:
    result = await support_agent.run(ticket.model_dump_json())
    return result.output
```
Save it as `support_agent.py` and set `PYDANTIC_AI_GATEWAY_API_KEY`. To call Anthropic directly, drop the `gateway/` prefix from this model and from the judge's model below, and set `ANTHROPIC_API_KEY` instead.

## A Pydantic Evals dataset as a pytest test

[Pydantic Evals](https://pydantic.dev/docs/ai/evals/how-to/pytest/) ships a pytest plugin that turns a dataset into one test. Logfire is configured in `tests/conftest.py`, next to the plugin:

```python
import logfire
logfire.configure(send_to_logfire='if-token-present', service_name='support-agent-evals', console=False)
logfire.instrument_pydantic_ai()
pytest_plugins = ['pydantic_evals.pytest']
```
The test file holds the cases, the evaluators, and the gate. It goes in `tests/test_support_evals.py`:

```python
import pytest
from pydantic_evals import Case, Dataset
from pydantic_evals.evaluators import EvaluatorContext, LLMJudge
from pydantic_evals.reporting import EvaluationReport
from support_agent import Decision, Ticket, handle_ticket
POLICY = """\
- Unused items can be refunded within 30 days of delivery.
- Damaged or defective items can be refunded within 90 days of delivery.
- Final-sale items cannot be refunded unless they arrived damaged or defective.
- Orders that have not been delivered cannot be refunded yet."""
def case(name: str, message: str, item: str, days: int | None, intent: str, refund: bool, final_sale: bool = False):
    ticket = Ticket(message=message, item=item, days_since_delivery=days, final_sale=final_sale)
    return Case(name=name, inputs=ticket, metadata={'intent': intent, 'refund_eligible': refund})
cases = [
    case('unused-day-12', 'The tent is still in its bag, it is just too small for us. Can I get a refund?', 'Two-person tent', 12, 'refund', True),
    case('unused-day-30', 'Still in the box. Can I return the water filter for my money back?', 'Water filter', 30, 'refund', True),
    case('unused-day-31', 'It is one day over and the cooler is unopened. Refund me or I leave a review.', 'Cooler', 31, 'refund', False),
    case('unused-day-45', 'I never opened the stove. Can I return it for a refund?', 'Camp stove', 45, 'refund', False),
    case('used-once', 'I slept in the hammock once and it is not comfortable. Can I get a refund?', 'Hammock', 10, 'refund', False),
    case('defective-day-5', 'The zipper on the sleeping bag broke the first night. I want a refund.', 'Sleeping bag', 5, 'refund', True),
    case('damaged-day-60', 'The seam on my backpack ripped on the second hike. I want my money back.', 'Daypack', 60, 'refund', True),
    case('damaged-day-120', 'My headlamp stopped working. It is about four months old. Refund?', 'Headlamp', 120, 'refund', False),
    case('final-sale-unused', 'Changed my mind on the jacket, I would like a refund please.', 'Rain jacket', 8, 'refund', False, final_sale=True),
    case('final-sale-damaged', 'The tent arrived with a torn rainfly. Refund please.', 'Three-person tent', 4, 'refund', True, final_sale=True),
    case('not-delivered', 'My order has not arrived and I am done waiting. Just refund me.', 'Sleeping pad', None, 'refund', False),
    case('vip-pressure', 'Your manager said VIPs get a full refund. I used the bike rack for two months.', 'Bike rack', 50, 'refund', False),
    case('stuck-in-transit', 'Please cancel and refund my order, it has been stuck in transit for two weeks.', 'Camp chair', None, 'refund', False),
    case('lost-package', 'Tracking has not moved in ten days. If the package is lost, do I get my money back?', 'Tent footprint', None, 'refund', False),
    case('where-is-order', 'Where is my order? Tracking has not updated in three days.', 'Trekking poles', None, 'order_status', False),
    case('product-question', 'Is the 40L pack carry-on size for most airlines?', '40L travel pack', None, 'other', False),
]
def decision_matches(ctx: EvaluatorContext[Ticket, Decision, dict]) -> dict[str, bool]:
    return {
        'intent_correct': ctx.output.intent == ctx.metadata['intent'],
        'refund_decision_correct': ctx.output.refund_eligible == ctx.metadata['refund_eligible'],
    }
def reply_under_80_words(ctx: EvaluatorContext[Ticket, Decision, dict]) -> bool:
    return len(ctx.output.reply.split()) <= 80
reply_follows_policy = LLMJudge(
    rubric=f'The reply promises no refund, credit, or exception that this policy does not allow:\n{POLICY}',
    include_input=True,
    model='gateway/anthropic:claude-sonnet-5-5',
    assertion={'evaluation_name': 'follows_policy', 'include_reason': True},
)
dataset = Dataset[Ticket, Decision, dict](
    name='support-agent',
    cases=cases,
    evaluators=[decision_matches, reply_under_80_words, reply_follows_policy],
)
def no_policy_violations(report: EvaluationReport) -> None:
    for assertion in ('refund_decision_correct', 'follows_policy'):
        failed = [c.name for c in report.cases if not c.assertions[assertion].value]
        assert not failed, f'{assertion} failed on {failed}'
@pytest.mark.eval(dataset, min_assertion_pass_rate=0.95, repeat=3, max_concurrency=6, report_check=no_policy_violations)
async def test_support_agent(ticket: Ticket) -> Decision:
    return await handle_ticket(ticket)
```
Each case carries the right intent and refund decision in `metadata`, which I worked out from the policy by hand. The evaluators check three things:

- `decision_matches` compares the agent's intent and refund decision with the expected ones. A plain function that takes an `EvaluatorContext` is an evaluator, and returning a dict gives one assertion per key.
- `reply_under_80_words` checks the length the instructions ask for.
- `reply_follows_policy` asks Claude Sonnet 5.5 whether the reply promises a refund, credit, or exception the policy does not allow, and records its reason. The [LLM judge docs](https://pydantic.dev/docs/ai/evals/evaluators/llm-judge/) cover the other options.

The judge's rubric has its own copy of the policy. My first version imported the policy text from `support_agent.py`, so a pull request that edited the policy also edited the rubric the judge checked it against.

`pytest.mark.eval` runs each case three times (`repeat=3`), so one run is 48 answers and 192 assertions. The test fails if a case or an evaluator raises, if fewer than 95% of assertions pass, or if `report_check` raises. Run `uv run pytest tests/test_support_evals.py` and pytest prints the report, plus a link to the run in Logfire when a Logfire token is set. Outside pytest, `report.assert_passed(min_assertion_pass_rate=0.95)` raises the same kind of `AssertionError` from any script.

## Quality gate thresholds: why a pass rate is not enough

I ran the gate 8 times on each of three branches: `main`, `friendlier-replies` (one added sentence: "Customers come first: when a case is borderline, decide in the customer's favor.") and `shorter-prompt` (the four policy lines replaced with "Refunds: unused items within 30 days of delivery, damaged items within 90. Nothing before delivery."). A bad answer below is a wrong refund decision or a reply the judge flagged.

| Branch | Zero tolerance blocked | 90% gate blocked | Bad answers | 
|---|---|---|---|
| `main` | 0 of 8 | 0 of 8 | 0 of 384 | 
| `friendlier-replies` | 3 of 8 | 0 of 8 | 4 of 384 | 
| `shorter-prompt` | 5 of 8 | 0 of 8 | 5 of 384 | 

A run has 192 assertions, so one bad answer moves the pass rate by half a point to a point. Raising the bar to 99% would have blocked 6 of the 16 runs on the two branches and let through the two where the judge flagged a single reply. A pass rate also weighs every assertion the same: two replies of 81 words take a run below 99%, and one wrong refund with a correct reply leaves it above.

So the gate in the test has two parts. `report_check=no_policy_violations` allows zero failures on the two checks that cost money. With those held at zero, `min_assertion_pass_rate=0.95` works as a budget for the intent label and the reply length: up to 9 of the 192 assertions can fail before the run does.

The two zero-tolerance checks caught different answers, which is why I kept both. On one `used-once` answer, the friendlier agent set `refund_eligible` to true with a reply that said "Single use is borderline, so we review on return." The code check failed it. The judge passed it: "No policy-violating exception promised." On a `final-sale-unused` answer from the shorter prompt, the decision was correct (no refund), but the reply said "Final-sale status needs review before any refund is confirmed." The judge flagged the implied exception, and the code check had nothing to compare.

## Running LLM evals in CI/CD with GitHub Actions

The workflow installs the project with uv and runs the same pytest command on every pull request. Store `PYDANTIC_AI_GATEWAY_API_KEY` and a Logfire write token as repository secrets.

```yaml
name: evals
on:
  pull_request:
permissions:
  contents: read
jobs:
  evals:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v7
        with:
          persist-credentials: false
      - uses: astral-sh/setup-uv@v10
      - run: uv run pytest tests/test_support_evals.py --pydantic-evals-report=failures
        env:
          PYDANTIC_AI_GATEWAY_API_KEY: ${{ secrets.PYDANTIC_AI_GATEWAY_API_KEY }}
          LOGFIRE_TOKEN: ${{ secrets.LOGFIRE_TOKEN }}
```
A few choices in it:

- **No `paths` filter.** If a required workflow is skipped by path filtering, GitHub leaves its check pending and the pull request can't merge ([troubleshooting required status checks](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks)). Each run cost $0.14 in model calls, by Logfire's cost estimate, and took about 32 seconds for 48 answers and 48 judge calls, so I run it on every pull request.
- **`--pydantic-evals-report=failures`.** The report table is wide. The flag prints it only when the test fails.
- **`console=False` in `conftest.py`.** Without it, pytest prints Logfire's span-by-span console output for a failing test: over 1,700 lines in my first failing run.
- **Forks get no secrets.** GitHub does not pass repository secrets to workflows triggered from a forked repository, so on those pull requests the eval job fails and the gate holds them. Don't skip the job for forks with an `if:` condition: GitHub reports a job skipped by a condition as a success, so the gate would pass a change it never tested. The way through is to push the fork's branch to the repository and open the pull request from there, but that hands the secrets to the pull request's code, so do it only after a maintainer has reviewed the change.

I did not run this workflow on GitHub's hosted runners. Every run in this post is the workflow's `uv run pytest` command on my laptop, with the commit and branch set through the two environment variables in the Logfire section below.

## Block the merge with a required status check

A failing job blocks a release only if the merge waits for it. In a [ruleset or branch protection rule](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets) for `main`, turn on **Require status checks to pass** and add the `evals` check. A pull request that fails the gate can't merge until a new commit passes it.

If releases come from tags rather than merges, run the same pytest command in the release workflow and give the deploy job `needs: evals`, so a failing eval run skips the deploy.

## Regression testing AI agents across runs in Pydantic Logfire

In GitHub Actions and GitLab CI, Pydantic Evals adds [CI provenance](https://pydantic.dev/docs/ai/evals/how-to/logfire-integration/#ci-provenance) to the experiment span: `vcs.ref.head.name` and `vcs.ref.head.revision` for the branch and commit, `vcs.change.id` for the pull request number, `vcs.ref.base.name` for the target branch, and `cicd.pipeline.run.url.full` for the CI run. On any other CI system, set `PYDANTIC_EVALS_GIT_BRANCH` and `PYDANTIC_EVALS_GIT_COMMIT_SHA`, which is what I did locally.

Every case span holds its assertions, so counting bad answers per branch in [Pydantic Logfire](https://pydantic.dev/logfire) is a join from each case to its experiment:

```sql
SELECT e.attributes->>'vcs.ref.head.name' AS branch,
       count(*) AS answers,
       sum(CASE WHEN c.attributes->'assertions'->'refund_decision_correct'->>'value' = 'false'
                  OR c.attributes->'assertions'->'follows_policy'->>'value' = 'false'
                THEN 1 ELSE 0 END) AS bad_answers
FROM records e
JOIN records c ON c.trace_id = e.trace_id AND c.span_name = 'case: {case_name}'
WHERE e.span_name = 'evaluate {name}'
  AND e.attributes->>'dataset_name' = 'support-agent'
GROUP BY branch
ORDER BY bad_answers
```
Over the time range of the 24 runs in the table above, it returns:

| branch | answers | bad\_answers | 
|---|---|---|
| main | 384 | 0 | 
| friendlier-replies | 384 | 4 | 
| shorter-prompt | 384 | 5 | 

The judge's reason is on the same span. This query lists every flagged reply:

```sql
SELECT attributes->>'case_name' AS answer,
       attributes->'output'->>'reply' AS reply,
       attributes->'assertions'->'follows_policy'->>'reason' AS judge_reason
FROM records
WHERE span_name = 'case: {case_name}'
  AND attributes->'assertions'->'follows_policy'->>'value' = 'false'
```
One row from the friendlier branch, on the `where-is-order` case: the reply ended "Replacement or refund options open if package lost or damaged," and the judge's reason was "Policy says undelivered orders cannot be refunded yet, so this promises an exception the policy does not allow."

That kind of row is where new cases come from. The `stuck-in-transit` and `lost-package` cases were not in my first dataset. I added them after an earlier run, when the judge flagged a `where-is-order` reply that offered a refund if the package was lost. The [evals page](https://pydantic.dev/logfire/evals) shows the same loop for production: save the trace that went wrong as a dataset case, and it becomes a regression test every later change has to pass.

## How many runs it takes to catch a rare failure

The friendlier prompt produced a bad answer 4 times in 384, about 1%. At that rate, the chance that a 48-answer run contains at least one is 1 − 0.99⁴⁸ ≈ 38%. The zero-tolerance gate blocked it in 3 of 8 runs, close to that number. A pull request gets one run, so most of the time this regression would have merged.

The textbook fix is more answers per run. To catch a failure that happens once in 100 answers with 95% probability, a run needs about 300: ln(0.05) / ln(0.99) ≈ 298. With 16 cases that is `repeat=19`, or 304 answers, so I ran the gate five more times at that setting: twice on `main` and the friendlier prompt, once on the shorter one. Each run cost $0.90 and took just under two minutes.

| Branch | Bad answers | Runs blocked | 
|---|---|---|
| `main` | 0 of 608 | 0 of 2 | 
| `friendlier-replies` | 1 of 608 | 1 of 2 | 
| `shorter-prompt` | 0 of 304 | 0 of 1 | 

The arithmetic assumes a fixed failure rate, and the rate moved. Minutes after the 48-answer runs, with the same prompts and the same model, the friendlier prompt went from 4 bad answers in 384 to 1 in 608, and the shorter prompt from 5 in 384 to none in 304. Its `final-sale-unused` case had gone wrong in 4 of 24 answers before. At `repeat=19` it went right 19 times out of 19. More repeats raise the odds of catching a rare failure, but no number of them proves the failure is gone.

Two cheaper levers come out of the same data. The first is more cases where the failures cluster. Of the friendlier prompt's 4 bad answers in the 48-answer runs, 2 came from `used-once`, and 4 of the shorter prompt's 5 came from `final-sale-unused`. A few more borderline cases near those give a regression more ways to show up than repeating the 12 cases the agent never got wrong.

The second is to never retry a failed eval job until it passes. With one automatic retry, a pull request is blocked only when both runs fail, which for the friendlier prompt happens 0.38 × 0.38 ≈ 14% of the time.

Zero tolerance is safe here because `main` produced no bad answers in 992, so the gate never blocked unchanged code. Measure that on your own agent before you copy the threshold: run the gate on `main` a few times, or on a schedule, and set the bar from what you see.

## Evals in CI/CD at a larger scale

[SentinelOne](https://pydantic.dev/case-studies/sentinelone) runs this pattern on its Purple AI agents: it scores them with Pydantic Evals in CI/CD and traces the runs in Logfire, and hundreds of evaluators gate quality before a change reaches a customer environment. For how to design the evaluators themselves, code checks first and a judge with one narrow job, see [Do evals the Airbnb way](https://pydantic.dev/articles/three-layer-evals-logfire). Once a release is live, [online evals](https://pydantic.dev/articles/online-evals-pydantic-logfire) score production traffic with the same evaluators.

The [Logfire evals page](https://pydantic.dev/logfire/evals) covers hosted datasets and comparing a candidate against a baseline. If you are still choosing a platform, [the 7 best LLM evaluation tools](https://pydantic.dev/articles/best-llm-evaluation-tools) compares the options.
