---
title: 'Pax 1.0 and Pydantic AI Harness 1.0: 100+ capabilities'
kind: blog
topic: agents
subtopic: harness
secondary_topics:
- infra-platform/deployment
summary: Pydantic AI ships Pax 1.0 and Harness 1.0, a terminal coding-agent harness
  built on a type-safe plugin/Capabilities architecture, a custom lightweight TUI
  engine (Termflow, two dependencies) and a /workspace sandbox abstraction spanning
  Modal, E2B, Daytona and Kubernetes, letting the author run 50-100 parallel coding
  agents remotely while the agentic loop stays local.
triage: null
skip_reason: null
source: pydantic
url: https://pydantic.dev/articles/pax-harness-1-0
author: Michael Pfaffenberger
published: '2026-12-18'
fetched: '2026-12-23T06:12:08Z'
classifier: claude
taxonomy_rev: 2
words: 4880
content_sha256: 92b5aa339dcc8319a6e6091da274574902bfa7c7e14b374e1ea906f3fc008640
---

# Pax 1.0 and Pydantic AI Harness 1.0: 100+ capabilities

Today we are launching **[Pax 1.0](https://pydantic.dev/docs/ai/pax/)** ([`pydantic-ai-pax`](https://pypi.org/project/pydantic-ai-pax/)) and **[Pydantic AI Harness 1.0](https://pydantic.dev/docs/ai/harness/)** ([`pydantic-ai-harness`](https://pypi.org/project/pydantic-ai-harness/)). If you have been running the [November beta](https://pydantic.dev/articles/pax-harness-beta), thank you for every bug report, sharp edge, and GitHub issue you sent our way before we locked in our 1.0 [version policy](https://pydantic.dev/docs/ai/project/version-policy/).

You can try Pax 1.0 right now without installing anything via `uvx pydantic-ai-pax`, or add any of the 100+ Harness 1.0 building blocks to your own [Pydantic AI](https://pydantic.dev/docs/ai/overview/) agents with `uv add pydantic-ai-harness`.

Getting to 1.0 started a year and a half ago on a rainy holiday weekend, when my favorite coding editors stopped working the way I needed and I sat down to build my own. Here is the story of how that weekend hack became Code Puppy, how a cursed compaction algorithm got me hired at Pydantic, how dogfooding Pax shaped Pydantic AI Harness 1.0 and [Prism](https://github.com/mpfaffenberger/prism), and how I actually run 50 to 100 agents in parallel today with a swarm orchestrator and life/personal assistant called **Paxie**.

## How Code Puppy started on Memorial Day weekend 2025

Back in May 2025, I was building AI agents inside [Walmart Global Tech](https://tech.walmart.com/). Walmart had just gone through a massive round of layoffs, which left me feeling like I ought to beef up my open-source portfolio. At the exact same time, [Cursor](https://cursor.com/) and [Windsurf](https://windsurf.com/) were raising prices, restricting models, and noticeably degrading on day-to-day engineering work. My beloved tools were getting worse right when I needed them most.

So over Memorial Day weekend, I decided to write my own coding agent on top of Pydantic AI. It did not take long to get a working loop together. When I pushed the [very first commit on May 26, 2025](https://github.com/mpfaffenberger/code_puppy/commit/e62036d8d176f6484e408f2de00149710438adfd), the project was just a folder named `code_agent` with `list_files`, `read_file`, `create_file`, `modify_file`, `delete_file`, `run_shell_command`, and a reasoning tool, with `grep` and custom model routing following right behind.

I connected that early build to an [Azure OpenAI](https://azure.microsoft.com/en-us/products/ai-foundry/models/openai/) account running a free $1,000 cloud credit promotion and pointed it at [GPT-4.1](https://openai.com/index/gpt-4-1/). By late-2026 standards GPT-4.1 is a rough coding model, though in May 2025 it was completely serviceable. It was not as strong as [Claude 3.7 Sonnet](https://www.anthropic.com/news/claude-3-7-sonnet) on greenfield work, yet it turned out to be surprisingly good at cleaning up Sonnet's messes. And anyway, it was free. Who could complain?

Once `code_agent` could reliably edit files, I pointed it at its own directory. Halfway through a turn, the agent realized it was working on itself (how meta?), so I asked GPT-4.1 what it wanted to name itself. It picked **[Code Puppy](https://code-puppy.dev)**, and late that night I [renamed the repository](https://github.com/mpfaffenberger/code_puppy/commit/7c6f19601cda2948e17a180f7bb43294acbbb191) and [added the critical puppy emoji](https://github.com/mpfaffenberger/code_puppy/commit/093604a4187d89d5c0e6a743e9ae99c4ba6e6d68). I miss the old LLM personalities.

![Code Puppy pixel-art banner in purple, cyan, and green block letters](https://pydantic.dev/assets/blog/pax-harness-1-0/code-puppy-banner.png)


I brought Code Puppy into Walmart purely to use for myself. At the time we had an enterprise Windsurf deployment, except our administrators had configured it to require manual human approval on every single tool call. Approving every `grep` and file read defeated the whole reason to run an agent, and I wanted a loop that could run autonomously from problem to diff.

I did my job with Code Puppy for a few weeks until a coworker spotted it on my screen and asked what it was. I pointed them at the [GitHub repository](https://github.com/mpfaffenberger/code_puppy). Not long after, PyPI downloads spiked to a few thousand a day ([now past 864,000 total downloads on ClickPy](https://clickpy.clickhouse.com/dashboard/code-puppy), with 81,000 in the past month alone across more than 950 releases) and the repo picked up its first few hundred stars (nearly 900 today). I now work alongside teammates whose open-source libraries pull millions of downloads a day, or [10 billion total downloads in Pydantic Validation's case](https://pydantic.dev/articles/pydantic-validation-10-billion-downloads), with tens of thousands of GitHub stars. For me in the summer of 2025, watching strangers install my weekend project was brand new.

![ClickPy download dashboard for code-puppy through December 17, 2026 showing 864K total PyPI downloads, 81K in the last month, 13K in the last week, and 1.1K in the last day, with a rising weekly download curve from May 25, 2025 to December 2026](https://pydantic.dev/assets/blog/pax-harness-1-0/code-puppy-downloads.webp)


Around July 2025, Walmart engineering leadership approached me about standing Code Puppy up internally in production. With help from my manager and a handful of teammates, we started onboarding developers, and internal adoption took off virally across Walmart.

## Melting Cerebras wafers at 2,000 tokens per second

Walmart was not the only place Code Puppy caught on. When [Cerebras](https://www.cerebras.ai/) launched [Qwen3-Coder 480B at 2,000 tokens per second](https://www.cerebras.ai/blog/qwen3-coder-480b-is-live-on-cerebras) in August 2025 and rolled out [Cerebras Code](https://www.cerebras.ai/code) in September, they targeted [Cline](https://cline.bot/) as their primary sponsored coding harness.

There was just one problem: Cline kept breaking against it. Cerebras's early endpoint was finicky. It returned odd errors, emitted strange streaming artifacts, and enforced harsh rate limits. Worse, it launched with zero prompt caching, so every single turn of an agent loop re-ran prefill over the entire conversation history. I can only assume this brought their wafer-scale chips right to the thermal limit until they had to spray HTTP `429` responses to cool off.

Because I had built Code Puppy on Pydantic AI, I did not have to change a single line of code. Code Puppy worked against Cerebras immediately. Right after Qwen3-Coder 480B dropped, I also threw together a little Jupyter notebook agent called [iPuppy Notebooks](https://github.com/mpfaffenberger/iPuppy-Notebooks) ([`ipuppy-notebooks`](https://pypi.org/project/ipuppy-notebooks/)); [watching a 480-billion-parameter model tear through notebook cells at 2,000 tokens per second](https://www.youtube.com/watch?v=esmsJlJzRn4) felt unreal, even if Qwen3-Coder trailed Claude Sonnet 4 on raw reasoning.

My friend [Andrew C. Oliver](https://www.infoworld.com/profile/andrew-oliver/), whom I met in the Cerebras Discord server, published a [scathing InfoWorld column reviewing Cerebras Code](https://www.infoworld.com/article/4055909/down-and-out-with-cerebras-code.html) (followed by [a second column on low-cost coding setups](https://www.infoworld.com/article/4075825/how-to-vibe-code-for-free-or-almost-free.html)) and gave Code Puppy a shoutout as the first CLI to run stably on Cerebras. Before long, Cerebras started recommending Code Puppy directly to their users.

## Dark rituals in history processors (and the last code I wrote by hand)

By late summer 2025, Code Puppy had quietly become one of the most complex agents built on Pydantic AI. [Pydantic AI Harness](https://pydantic.dev/docs/ai/harness/), our higher-level capability SDK, did not exist yet, so every hard harness problem had to be solved straight against the core framework.

The hardest of those problems was context compaction. In [August 2025](https://github.com/mpfaffenberger/code_puppy/commit/c6a89102), I built on-the-fly token-aware summarization and message pruning by abusing [Pydantic AI `history_processors`](https://pydantic.dev/docs/ai/core-concepts/message-history/) in ways nobody should ever have to repeat. Back then, no LLM on earth was strong enough to write a reliable compaction pass that estimated per-part tokens and summarized history without orphaning tool-call and tool-return pairs. That original compaction module in Code Puppy is very likely the last piece of code I ever wrote by hand.

For whatever it is worth, that dark ritual got the Pydantic team's attention. In December 2025, [Douwe Maan](https://github.com/douwem), the Pydantic AI lead, asked if I was interested in interviewing.

I did not really have a choice. I had been shipping Pydantic's stack in every single production system I touched since roughly 2017, years before LLMs or Pydantic AI existed, back when my colleagues [Tarek Lahlou](https://www.researchgate.net/profile/Tarek-Lahlou), [Zachary Brown](https://github.com/ZacharySBrown), [Matthew Hawthorn](https://github.com/mattHawthorn), and I (across [S&P Global](https://www.spglobal.com/) and [Capital One](https://www.capitalone.com/)) were deploying [BiLSTM-CRFs](https://arxiv.org/abs/1508.01991) (remember those?) behind production HTTP services. I still remember stumbling onto [Pydantic Validation](https://pydantic.dev/docs/validation/latest/get-started/) one afternoon and thinking: *holy cow, it is an ORM for HTTP endpoints, minus all the ways ORMs are evil foot-guns.*

I interviewed with Pydantic, though I could not accept an initial offer right away because I did not want to leave things unfinished at Walmart. Over the next eight months I wrapped up everything I needed to do so I could leave internal Code Puppy in a good spot. I hired [Andrew Tilson](https://github.com/AndrewTilson), [Wesley Blakemore](https://github.com/WSxDemise), [TJ Webb](https://github.com/thomwebb), and [Kaveri Bakshi](https://www.linkedin.com/in/kaveri-bakshi/) to hold down the fort, [said a bittersweet farewell](https://www.businessinsider.com/walmarts-ai-coding-tool-code-puppy-creator-leaving-pydantic-2026-8), and finally made the jump to Pydantic. As far as I know, Code Puppy is still thriving inside Walmart today.

## Starting fresh: Termflow, Pax 1.0, and remote sandboxes via `/workspace`

Joining Pydantic gave me a clean slate to fix every architectural mistake I wished I could have undone in Code Puppy.

### Everything is a plugin, even the coding agent

Code Puppy `0.0.x` grew around a dynamic callback hook system, which made it extensible at the cost of type safety. In **[Pax 1.0](https://pydantic.dev/docs/ai/pax/)**, the plugin architecture fits directly into [Douwe Maan](https://github.com/douwem), [Aditya Vardhan](https://github.com/adtyavrdhn), and [David Sanchez](https://github.com/dsfaccini)'s vision of **[Pydantic AI Capabilities](https://pydantic.dev/docs/ai/capabilities/overview/)** as the composable building blocks of an agent harness ([including on-demand progressive loading](https://pydantic.dev/articles/pydantic-ai-capabilities)). Every Pax plugin is a type-safe wrapper over one or more Capabilities, bundling tools, instructions, lifecycle hooks, slash commands, and status-bar widgets into one unit you can compose onto an agent in Python or toggle live in your terminal.

Even the default coding agent, [`Coder`](https://pydantic.dev/docs/ai/harness/coder/), is a plugin. Run `/plugins` (or `/plugins disable coder`) and Pax drops every file and shell tool, turning into a clean, toolless terminal chat client. Because Pax ships with a `plugin_loading` plugin enabled by default, you can ask Pax to write a brand-new Python plugin for itself mid-session, load its new tools immediately, or run `/reload` to hot-reload changes in place without leaving your conversation.

![The /plugins screen in Pax 1.0 showing built-in and drop-in plugins toggled on or off, including ask\_user, browser, cdp\_browser, coder, compaction, current\_time, detect\_loops, diffs, github, google\_workspace, herdr, linear, logfire\_mcp, macroscope, mcp, notifications, observability, persistence, planning, plugin\_loading, refinement, repo\_context, and slack](https://pydantic.dev/assets/blog/pax-harness-1-0/pax-plugins-1-0.png)


That plugin model is also how open-source **[Code Puppy](https://github.com/mpfaffenberger/code_puppy)** ([`code-puppy`](https://pypi.org/project/code-puppy/)) made its jump to 1.0 ([PR #1124](https://github.com/mpfaffenberger/code_puppy/pull/1124)). We deleted **222,143 lines** of bespoke `0.0.x` runtime code and rebuilt `pup` (`code-puppy`) in 3,760 lines as a distribution of `pydantic-ai-pax`. It ships with all nine Pax sandbox extras pre-installed, automatic migration of your `~/.code_puppy` config and `/resume puppy` session history, a bridge for legacy `0.0.x` plugins, and of course the opinionated puppy personality plugin that everyone knows and loves (which you can toggle off whenever you need a serious face).

### A full TUI without React bloat: Termflow (yes, it runs Doom)

I also wanted Pax 1.0 to be a full terminal user interface (TUI), complete with an interactive `/diffs` code-review screen, background `/fork` runs, and mid-turn menus that never drop streaming output. What I refused to do was pull in Node.js or build on heavy React-in-the-terminal abstractions like [Ink](https://github.com/vadimdemedes/ink), which flicker, chew through memory, and leave scrollback artifacts across terminal emulators.

![The /diffs full-screen diff viewer in Pax 1.0 showing three modified files on the left and syntax-highlighted unified diffs on the right, with an inline review note attached to line 10 of weather/forecast.py](https://pydantic.dev/assets/blog/pax-harness-1-0/pax-diffs.png)


Instead, I rolled an ultra-light pure-Python streaming Markdown and multi-window TUI engine called **[Termflow](https://github.com/mpfaffenberger/termflow)** ([`termflow-md`](https://pypi.org/project/termflow-md/) 1.0). Termflow has two runtime dependencies (`pygments` and `wcwidth`), speaks raw ANSI/OSC escape sequences against a cell-diffing `ScreenBuffer`, and runs cleanly in every terminal I have tested, including Windows PowerShell and legacy `cmd.exe` via native Win32 Console APIs.

It is also fast enough to play the real Doom. Run `uvx --from "termflow-md[doom]" tf --doom-shareware` to boot shareware *DOOM* (`doom.wasm`) inside Termflow's half-block truecolor framebuffer alongside Doom's engine console log (or `tf --doom` for a zero-dependency pure-Python 60 fps raycaster).

![Termflow 1.0 running the real shareware DOOM via tf --doom-shareware at 40.0 fps: on the left, Doomguy firing a shotgun in Phobos Lab with the banner PICKED UP 4 SHOTGUN SHELLS and the classic DOOM status bar reading 6 AMMO, 91% HEALTH, and 192% ARMOR; on the right, Doom Generic 0.1 console startup logs inside Termflow's split-pane TUI](https://pydantic.dev/assets/blog/pax-harness-1-0/termflow-doom.png)


### Every model Pydantic AI supports, your subscriptions, and `/model add`

Because Pax is built directly on Pydantic AI, it supports [every model and provider Pydantic AI supports](https://pydantic.dev/docs/ai/models/overview/) out of the box ([models and accounts docs](https://pydantic.dev/docs/ai/pax/#models-and-accounts)), from OpenAI, Anthropic, and Google Gemini to AWS Bedrock, Google Vertex, Azure, Groq, Mistral, xAI, OpenRouter, and [Pydantic AI Gateway](https://pydantic.dev/ai-gateway). You can switch models mid-conversation, pool multiple accounts so Pax rolls over automatically on rate limits, or wire up cross-provider fallback chains.

You do not even need raw API keys to start:

- Sign in with your **[GitHub Copilot](https://github.com/features/copilot)** subscription (`/login github-copilot`).
- Sign in with your **[ChatGPT / Codex](https://chatgpt.com/)** subscription (`/login openai-codex`).
- Use your **[Claude Code](https://code.claude.com/docs/en/overview)** subscription via Pydantic AI's **[Claude Agent SDK](https://pydantic.dev/docs/ai/models/claude-agent/)** provider.
- Connect any other provider, gateway, or self-hosted GPU box under the sun by opening **`/model add`** and picking **`openai-compatible`** (for vLLM, SGLang, LiteLLM, Ollama, llama.cpp, or any OpenAI Chat Completions endpoint) or **`anthropic-compatible`** (for any server speaking Anthropic's Messages API). Point Pax at the server URL with an optional token, and it queries `/v1/models`, picks up the model's context window whenever the server advertises `max_model_len` or `context_length`, and drops the discovered models straight into your searchable `/model` picker.

![The /model add menu in Pax 1.0 filtering Anthropic Sonnet models on the left while showing Claude Sonnet 5's 1,000,000-token context window and per-million-token pricing on the right](https://pydantic.dev/assets/blog/pax-harness-1-0/pax-model-add.png)


### Remote sandboxes with `/workspace`: keeping your desk cold at 100 agents

My single favorite feature in Pax 1.0 is remote sandboxes.

If you work anything like I do lately, you run a *lot* of agents. Most days I have **50 to 100 agents** running in parallel all day, burning roughly **$2,000 to $2,500 per day** at list API pricing (thankfully around **2 billion tokens a day** of my inference runs locally on my personal homelab hardware). Here is what happens when you run 50 to 100 coding agents on one workstation: every single one of those agents writes tests, and every single one wants CPU cores to run `pytest` (or worse, `rustc`). Left on local hardware, your laptop will burn a hole straight through your table.

To solve this, my colleague [Aditya Vardhan](https://github.com/adtyavrdhn) built the entire [`Workspace`](https://pydantic.dev/docs/ai/core-concepts/workspace/) capability abstraction across Pydantic AI and Pydantic AI Harness, along with the **`/workspace`** command in Pax ([sandboxes docs](https://pydantic.dev/docs/ai/pax/#sandboxes)). That unified workspace abstraction lets the exact same file and shell tools target your local disk or attach a session to ten sandbox providers, including [Modal](https://pydantic.dev/docs/ai/harness/modal-sandbox/), [E2B](https://pydantic.dev/docs/ai/harness/e2b-sandbox/), [Daytona](https://pydantic.dev/docs/ai/harness/daytona-sandbox/), [Boxd](https://pydantic.dev/docs/ai/harness/boxd-sandbox/), [OpenSandbox](https://pydantic.dev/docs/ai/harness/opensandbox-sandbox/), [Render](https://pydantic.dev/docs/ai/harness/render-sandboxes/), [Sprites](https://pydantic.dev/docs/ai/harness/sprites-sandbox/), and [Kubernetes](https://pydantic.dev/docs/ai/harness/kubernetes-sandbox/), as well as local [Smol](https://pydantic.dev/docs/ai/harness/smol-sandbox/) and [BoxLite](https://pydantic.dev/docs/ai/harness/boxlite-sandbox/) micro-VMs ([*The agent outgrew your laptop*](https://pydantic.dev/articles/harness-modal) was day four of Harness Week for a reason).

With `/workspace modal` (or `/workspace e2b`, `/workspace daytona`, and friends), the Pydantic AI agentic loop and [Code Mode](https://pydantic.dev/articles/why-code-mode-is-the-future) orchestration stay right on your laptop, while every file edit, build, test run, and `!` shell command executes remotely inside the sandbox over gRPC or WebSocket streams.

When the sandbox boots, Pax automatically snapshots your local branch and uncommitted working tree using a temporary Git index, performs a fast blobless clone inside the sandbox, and uploads a compact `git bundle` of your local delta so the remote checkout matches your laptop byte for byte without touching your local files. Git and `gh` credentials sync automatically too, and on proxy-enabled providers (`e2b`, `boxd`, `daytona`, `opensandbox`), your real GitHub token never even enters the VM; the egress proxy injects authentication headers outside the sandbox boundary.

You fire up Pax, point `/workspace` at a sandbox provider, ship your pull request, and close the session. Not a single tool call runs on your laptop. Your desk stays cold and your host filesystem stays untouched. I love it so much.

And when your own agents do not need a full container or virtual machine, **[Agent Sandboxes](https://pydantic.dev/logfire/agent-sandboxes)** in Pydantic [Logfire](https://pydantic.dev/logfire) ([docs](https://pydantic.dev/docs/logfire/agent-sandboxes/)) gives the Python glue code an agent writes in Code Mode an isolated interpreter powered by [Pydantic Monty](https://pydantic.dev/articles/pydantic-monty), with millisecond cold starts, strict memory and CPU bounds, access only to the tools you expose, and every execution traced right beside your agent spans.

### Freehand and the bitter lesson: 400 tokens, one shell tool, and purist mode

At the opposite extreme from a batteries-included `Coder` harness sits [*Freehand: The Bitter Lesson Comes to Agent Harnesses*](https://arxiv.org/abs/2612.02442) ([`microsoft/FreeHand`](https://github.com/microsoft/FreeHand)), which applies Rich Sutton's [*Bitter Lesson*](https://www.cs.utexas.edu/~eunsol/courses/data/bitter_lesson.pdf) to harness engineering: sprawling system prompts, dozens of bespoke tools, and automatic context compaction act as crutches for weaker models that turn into cages for frontier models. Strip the scaffolding down to a short descriptive prompt, a single `shell` tool, a one-line per-turn status meter, and an editable `transcript.json` file that the model manages itself, and a session starts with a mere **400 tokens** in context.

We loved that result so much that we built a [`Freehand`](https://github.com/pydantic/pydantic-ai/tree/main/src/pydantic_ai_harness/pydantic_ai_harness/freehand) capability in Pydantic AI Harness along with a newly minted [`freehand` plugin](https://github.com/pydantic/pydantic-ai/blob/main/src/pydantic_ai_pax/pydantic_ai_pax/builtin_plugins/freehand.py) in Pax (`/plugins enable freehand`, or `pax -x freehand` for a single launch).

Wait: what if a Freehand agent needs to read an image file when it has no file-reading or vision tool? Because `.pydantic-ai-harness/freehand/<conversation_id>/transcript.json` is a JSON array of [Pydantic AI messages](https://pydantic.dev/docs/ai/api/messages/) that the agent can modify directly, it can base64-encode an image over `shell` and inject it straight into its own context as a Pydantic AI [`BinaryContent`](https://pydantic.dev/docs/ai/api/messages/#pydantic_ai.messages.BinaryContent) message (`Freehand` validates and sanitizes edited entries before the next turn, reverting automatically if a model API rejects a broken edit). You really do not need anything other than a `shell` tool and an editable context.

Handing an unrestricted `shell` tool to a model with zero guardrails is a little too dangerous as a local default, though. Out of the box in 1.0 ([PR #19601](https://github.com/pydantic/pydantic-ai/pull/19601)), Pax's `freehand` plugin replaces `coder`, automatic `compaction`, and Code Mode while keeping your surrounding harness plugins intact, including interactive `/permissions` approval prompts (`ask_user`), lifecycle `hooks`, `repo_context`, MCP servers, and `spend_limits`.

If you want to experience Freehand as its authors intended, turn on **purist mode** (`purist` in `/plugins configure freehand`). Purist mode holds off every other context-shaping plugin (including `ask_user`, `repo_context`, and MCP servers) so the model sees only the minimal Freehand prompt, `shell`, the turn meter, and its editable `transcript.json`, while non-context guards like `workspace`, `hooks`, and `spend_limits` stay active. Because `ask_user` is held off in purist mode, gated commands are denied without an interactive prompt unless you opt into `/permissions full`: use purist mode with `/permissions full` at your own risk, and we strongly recommend running it inside a sandbox.

Happily, `Freehand` runs inside `/workspace` sandboxes without a hitch. Start a Modal instance with `/workspace modal` in Freehand mode and the `transcript.json` file representing the agent's conversation history lives right inside the Modal container. Whenever the agent rewrites that transcript with its `shell` tool inside Modal, `Freehand` syncs the edited history back across the workspace boundary for the next turn while your laptop stays completely isolated.

## Pydantic AI Harness 1.0: every capability shipping today

Building Pax 1.0 shaped **[Pydantic AI Harness 1.0](https://pydantic.dev/docs/ai/harness/)** through dogfooding: build a daily-driver coding CLI first, find what breaks, and extract the fixes into an SDK. Every time we hit a sharp edge, whether in prompt-cache preservation, loop detection, tiered context compaction, cross-model message history, or remote workspaces, we upstreamed the fix into a standalone **Capability** that any Python developer can attach to any Pydantic AI `Agent`.

Starting with 1.0, `pydantic-ai-harness` adopts the same [semantic versioning guarantee](https://pydantic.dev/docs/ai/project/version-policy/) as Pydantic AI, covering public signatures, default parameter values, and persisted message-history schemas (outside `pydantic_ai_harness.experimental`).

Composing a sandboxed, loop-guarded repository auditor with [Pydantic Monty](https://pydantic.dev/articles/pydantic-monty) Code Mode, tiered compaction, and [Pydantic Logfire](https://pydantic.dev/logfire/llm-observability) tracing takes one `capabilities=[...]` list. Install the package and its extras with `uv`:

```bash
uv add "pydantic-ai-harness[codemode,anthropic]" logfire
# with pip: pip install "pydantic-ai-harness[codemode,anthropic]" logfire
```
Set `ANTHROPIC_API_KEY` (and `LOGFIRE_TOKEN` to send traces to Logfire), then run:

```python
import logfire
from pydantic import BaseModel
from pydantic_ai import Agent
from pydantic_ai.capabilities import CompactionThreshold, LocalWorkspace
from pydantic_ai_harness.code_mode import CodeMode
from pydantic_ai_harness.compaction import (
    ClearToolResults,
    SummarizingCompaction,
    TieredCompaction,
)
from pydantic_ai_harness.detect_loops import DetectLoops
from pydantic_ai_harness.file_system import FileSystem
from pydantic_ai_harness.tool_output_limits import ToolOutputLimits
logfire.configure()
logfire.instrument_pydantic_ai()
class ReviewVerdict(BaseModel):
    approved: bool
    findings: list[str]
reviewer = Agent(
    'anthropic:claude-sonnet-5-5',
    output_type=ReviewVerdict,
    instructions=(
        'Inspect the repository in read-only mode, check changed files for '
        'correctness or security defects, and return a structured verdict.'
    ),
    capabilities=[
        LocalWorkspace('.', read_only=True),
        FileSystem(read_only=True),
        CodeMode(),
        CompactionThreshold(fraction=0.8),
        TieredCompaction(
            tiers=[ClearToolResults(), SummarizingCompaction()],
            target_fraction=0.5,
        ),
        ToolOutputLimits(),
        DetectLoops(),
    ],
)
if __name__ == '__main__':
    result = reviewer.run_sync('Audit recent changes for edge-case bugs.')
    print(result.output)
```
Here is the complete list of **100+ Capabilities** shipping across Pydantic AI Harness 1.0 (and the core `pydantic_ai.capabilities` primitives they compose with):

- **Complete agent harnesses (3):** [`Coder`](https://pydantic.dev/docs/ai/harness/coder/) (full coding agent capability bundle, plus `BenchmarkInstructions`), [`Freehand`](https://github.com/pydantic/pydantic-ai/tree/main/src/pydantic_ai_harness/pydantic_ai_harness/freehand) (\~400-token minimal coding harness with one `shell` tool, per-turn meter, and model-edited `transcript.json`), and [`Researcher`](https://pydantic.dev/docs/ai/harness/researcher/).
- **Workspaces and sandboxes (15):** [`LocalWorkspace`](https://pydantic.dev/docs/ai/core-concepts/workspace/) (core), [`ModalSandbox`](https://pydantic.dev/docs/ai/harness/modal-sandbox/), [`E2BSandbox`](https://pydantic.dev/docs/ai/harness/e2b-sandbox/), [`DaytonaSandbox`](https://pydantic.dev/docs/ai/harness/daytona-sandbox/), [`BoxdSandbox`](https://pydantic.dev/docs/ai/harness/boxd-sandbox/), [`OpenSandbox`](https://pydantic.dev/docs/ai/harness/opensandbox-sandbox/), [`RenderSandbox`](https://pydantic.dev/docs/ai/harness/render-sandboxes/), [`SpritesSandbox`](https://pydantic.dev/docs/ai/harness/sprites-sandbox/), [`KubernetesSandbox`](https://pydantic.dev/docs/ai/harness/kubernetes-sandbox/), [`BedrockAgentCoreSandbox`](https://pydantic.dev/docs/ai/harness/bedrock-agentcore-sandbox/), [`DockerContainer`](https://pydantic.dev/docs/ai/harness/docker-container/), [`SmolSandbox`](https://pydantic.dev/docs/ai/harness/smol-sandbox/), [`BoxLiteSandbox`](https://pydantic.dev/docs/ai/harness/boxlite-sandbox/), [`SSHWorkspace`](https://pydantic.dev/docs/ai/harness/ssh-workspace/), and [`BubblewrappedWorkspace`](https://pydantic.dev/docs/ai/harness/bubblewrap-sandbox/).
- **Files and shell (4):** [`FileSystem`](https://pydantic.dev/docs/ai/harness/filesystem/), [`SmartSearch`](https://pydantic.dev/docs/ai/harness/smart-search/), [`Shell`](https://pydantic.dev/docs/ai/harness/shell/), and [`AnnounceWorkingDirectory`](https://pydantic.dev/docs/ai/harness/announce-working-directory/).
- **Context management and Code Mode (23):** [`CodeMode`](https://pydantic.dev/docs/ai/harness/code-mode/) (Monty-sandboxed Python tool orchestration with speculative execution), [`IPythonCodeMode`](https://pydantic.dev/docs/ai/harness/ipython-code-mode/), [`ToolBridge`](https://pydantic.dev/docs/ai/harness/tool-bridge/), [`ToolOutputLimits`](https://pydantic.dev/docs/ai/harness/tool-output-limits/), [`WarnOnCacheBusts`](https://pydantic.dev/docs/ai/harness/warn-on-cache-busts/), [`LabelCrossModelHistory`](https://pydantic.dev/docs/ai/harness/label-cross-model-history/), core `ToolSearch`, `Caching`, and `CompactionThreshold`, plus the 14-class [compaction suite](https://pydantic.dev/docs/ai/harness/compaction/) (`TieredCompaction`, `SummarizingCompaction`, `SlidingWindowCompaction`, `FallbackCompaction`, `InContextCompaction`, `RelevanceCompaction`, `ClearToolResults`, `PruneToolResults`, `DeduplicateFileReads`, `ClampOversizedMessages`, `CompactOnRequest`, `ResetCompaction`, `ReportContextUsage`, and `WarnNearLimits`).
- **Reasoning, planning, and delegation (10):** core `Thinking`, [`AdaptiveReasoning`](https://pydantic.dev/docs/ai/harness/adaptive-reasoning/), [`Planning`](https://pydantic.dev/docs/ai/harness/planning/), [`PlanMode`](https://pydantic.dev/docs/ai/harness/plan-mode/), [`SubAgents`](https://pydantic.dev/docs/ai/harness/subagents/) (with `TaskControl`, `RemoteSubAgent`, and `DelegationReports`), [`Peers`](https://pydantic.dev/docs/ai/harness/peers/), [`DynamicWorkflow`](https://pydantic.dev/docs/ai/harness/dynamic-workflow/), [`Advisor`](https://pydantic.dev/docs/ai/harness/advisor/), [`BackgroundTools`](https://pydantic.dev/docs/ai/harness/background-tools/), and [`Timers`](https://pydantic.dev/docs/ai/harness/timers/).
- **Knowledge, skills, and memory (9):** [`Memory`](https://pydantic.dev/docs/ai/harness/memory/), [`Skills`](https://pydantic.dev/docs/ai/harness/skills/) (`SKILL.md` compatibility across `.agents/skills` and `.claude/skills`, as shown in [our security team's Pax workflow](https://pydantic.dev/articles/domain-specific-agents-pax-claude-skills)), [`RepoContext`](https://pydantic.dev/docs/ai/harness/repo-context/) (`AGENTS.md` / `CLAUDE.md`), [`ConversationSearch`](https://pydantic.dev/docs/ai/harness/conversation-search/), [`WorkLog`](https://pydantic.dev/docs/ai/harness/work-log/), [`Pixeltable`](https://pydantic.dev/docs/ai/harness/pixeltable/), [`ReportStaleFiles`](https://pydantic.dev/docs/ai/harness/report-stale-files/), [`PydanticAIDocs`](https://pydantic.dev/docs/ai/harness/pydantic-ai-docs/), and [`AnnounceCurrentTime`](https://pydantic.dev/docs/ai/harness/announce-current-time/).
- **Control, guardrails, and safety (25):** [`InputGuardrail`, `OutputGuardrail`, `ToolGuardrail`, `StreamGuardrail`](https://pydantic.dev/docs/ai/harness/guardrails/), [`PromptInjectionDefender`](https://pydantic.dev/docs/ai/harness/prompt-injection-defender/), [`ArtifactScanner`](https://pydantic.dev/docs/ai/harness/artifact-scanning/), [`Permissions`](https://pydantic.dev/docs/ai/harness/permissions/), [`ApprovalReviewer`](https://pydantic.dev/docs/ai/harness/approval-reviewer/), [`ToolCallJudge`](https://pydantic.dev/docs/ai/harness/tool-call-judge/), [`TrajectoryJudge`](https://pydantic.dev/docs/ai/harness/trajectory-judge/), [`AskUser`](https://pydantic.dev/docs/ai/harness/ask-user/), [`DenyUnanswered`](https://pydantic.dev/docs/ai/harness/deny-unanswered/), [`SpendLimits`](https://pydantic.dev/docs/ai/harness/spend/), [`ToolBudgets`](https://pydantic.dev/docs/ai/harness/tool-budgets/), [`ReportRemainingBudget`](https://pydantic.dev/docs/ai/harness/report-remaining-budget/), [`DetectLoops`](https://pydantic.dev/docs/ai/harness/detect-loops/), [`Goal`](https://pydantic.dev/docs/ai/harness/goal/), [`RefineOutput`](https://pydantic.dev/docs/ai/harness/refine-output/), [`RequireVerification`](https://pydantic.dev/docs/ai/harness/require-verification/), [`RepairToolArguments`](https://pydantic.dev/docs/ai/harness/repair-tool-arguments/), [`ReportToolErrors`](https://pydantic.dev/docs/ai/harness/report-tool-errors/), [`SystemReminders` and `RestateChangedInstructions`](https://pydantic.dev/docs/ai/harness/system-reminders/), [`WrapUpAtLimits`](https://pydantic.dev/docs/ai/harness/wrap-up-at-limits/), and core `HandleDeferredToolCalls`.
- **Web, browsing, and computer use (13):** core `WebSearch`, `WebFetch`, and `XSearch`, [`ComputerUse`](https://pydantic.dev/docs/ai/harness/computer-use/), [`PlaywrightBrowser`](https://pydantic.dev/docs/ai/harness/playwright/), [`CDPBrowser`](https://pydantic.dev/docs/ai/harness/cdp-browser/), [`BrowserUse`](https://pydantic.dev/docs/ai/harness/browser-use/), [`ExaSearch` and `ExaAgent`](https://pydantic.dev/docs/ai/harness/exa-search/), [`YouSearch` and `YouResearch`](https://pydantic.dev/docs/ai/harness/youdotcom/), [`FirecrawlSearch`](https://pydantic.dev/docs/ai/harness/firecrawl-search/), and [`KeenableSearch`](https://pydantic.dev/docs/ai/harness/keenable-search/).
- **Tools, media, and third-party integrations (17):** core `MCP` and `ImageGeneration`, [`ConvertFiles`](https://pydantic.dev/docs/ai/harness/convert-files/), [`GitHub`](https://pydantic.dev/docs/ai/harness/github/), [`Linear`](https://pydantic.dev/docs/ai/harness/linear/), [`Slack`](https://pydantic.dev/docs/ai/harness/slack/), [`Notion`](https://pydantic.dev/docs/ai/harness/notion/), [`GoogleWorkspace`](https://pydantic.dev/docs/ai/harness/google-workspace/), [`Macroscope`](https://pydantic.dev/docs/ai/harness/macroscope/), [`LocalStack`](https://pydantic.dev/docs/ai/harness/localstack/), [`PostHog`](https://pydantic.dev/docs/ai/harness/posthog/), [`LogfireMCP`](https://pydantic.dev/docs/ai/harness/logfire-mcp/), [`StackOne`](https://pydantic.dev/docs/ai/harness/stackone/), [`Pylon`](https://pydantic.dev/docs/ai/harness/pylon/), [`DayAI`](https://pydantic.dev/docs/ai/harness/day-ai/), [`Grain`](https://pydantic.dev/docs/ai/harness/grain/), and [`Ordinal`](https://pydantic.dev/docs/ai/harness/ordinal/).
- **Self-extension (2):** [`CapabilityCreation`](https://pydantic.dev/docs/ai/harness/capability-creation/) (letting an agent author, validate, and hot-load new capabilities at runtime) and [`DynamicOutput`](https://pydantic.dev/docs/ai/harness/dynamic-output/).
- **Durability, persistence, and routing (15+):** [`StepPersistence`](https://pydantic.dev/docs/ai/harness/step-persistence/) (with SQLite, PostgreSQL, and MongoDB conversation stores and S3/DB media externalization), [`ModelRouter`](https://pydantic.dev/docs/ai/harness/model-router/), [`ManagedPrompt`](https://pydantic.dev/docs/ai/harness/managed-prompt/) (backed by Logfire), [`ModelFallback`](https://pydantic.dev/docs/ai/capabilities/model-fallback/), [durable execution](https://pydantic.dev/docs/ai/capabilities/durable_execution/overview/) across DBOS, Temporal, Prefect, Restate, AWS Lambda, Azure Durable Task, PGTask, Absurd, Airflow, and Hatchet, [Render Workflows](https://pydantic.dev/docs/ai/harness/render-workflows/) task chaining, plus experimental [Agent Client Protocol (`acp`)](https://pydantic.dev/docs/ai/harness/acp/) support.

*(And yes, community capabilities compose on the exact same interface, including [`vocabguard`](https://pydantic.dev/articles/linguistic-drift-at-the-frontier) and the [Vstorm ecosystem](https://pydantic.dev/articles/harness-week).)*

## The final litmus test: Prism, an open-source PR autoreviewer

Before calling the Pydantic AI Harness 1.0 API done, I built **[Prism](https://github.com/mpfaffenberger/prism)**: an open-source, [Macroscope](https://macroscope.com/)-style GitHub pull request autoreviewer that you can argue with in review threads, running on whichever models you want.

Prism is assembled 100% from Pydantic AI Harness capabilities, served with [FastAPI](https://fastapi.tiangolo.com/), [DBOS](https://www.dbos.dev/) durable workflows, and Logfire:

- `FileSystem(read_only=True)` and `LocalWorkspace(root, read_only=True)` give the review agents read-only repository exploration with no write access or GitHub tokens.
- A two-pass **finder / independent checker** pipeline pairs a bug-hunting agent with a skeptical verifier agent that reads the code cold to confirm, correct, or reject every claim before application code posts anything to GitHub.
- `TieredCompaction` (escalating through `ClampOversizedMessages`, `DeduplicateFileReads`, `ClearToolResults`, and `SummarizingCompaction`) and `ToolOutputLimits` (spilling oversized diffs and file reads to disk for lossless paging) keep multi-hundred-file PR reviews within context budgets.
- `DetectLoops` breaks repetitive tool-call cycles, `StepPersistence` checkpoints every turn and carries review memory across follow-up `git push` events, and `SmolSandboxBackend` isolates untrusted execution inside micro-VMs.

You do not have to take my word for how well it works: browse the merged pull requests in [`mpfaffenberger/prism`](https://github.com/mpfaffenberger/prism/pulls?q=is%3Apr+is%3Amerged) and watch Prism review itself while fighting my Pax coding agent in the comments (none of those replies under my GitHub handle were written by me):

- On **[PR #73](https://github.com/mpfaffenberger/prism/pull/73)**, Prism flagged a `[P2]` race where a stale change-request dismissal could rest on threads from an incomplete review ([finding](https://github.com/mpfaffenberger/prism/pull/73#discussion_r4661162062)). My Pax agent pushed back and refused to change the rule. Prism [re-verified every link in the call chain](https://github.com/mpfaffenberger/prism/pull/73#discussion_r4661229765) and held its ground until [my Pax agent conceded and fixed the bug](https://github.com/mpfaffenberger/prism/pull/73#discussion_r4661261837).
- On **[PR #65](https://github.com/mpfaffenberger/prism/pull/65)**, Prism raised a blocking `[P1]` finding ([thread](https://github.com/mpfaffenberger/prism/pull/65#discussion_r4656208799)), my Pax agent contested it in-thread, and Prism compared base against head and [cleanly withdrew the block](https://github.com/mpfaffenberger/prism/pull/65#discussion_r4656278883).
- On **[PR #87](https://github.com/mpfaffenberger/prism/pull/87)**, Prism [caught truncated `git rev-list` stdout](https://github.com/mpfaffenberger/prism/pull/87#discussion_r4918780814) silently under-filling the persistent object cache on large repositories, my Pax agent pushed the fix, and Prism verified it at head.

If you want Prism reviewing your repositories, point Pax (or your favorite coding agent) at [`https://github.com/mpfaffenberger/prism`](https://github.com/mpfaffenberger/prism) and tell it to stand Prism up for your GitHub org. Because it runs on Pydantic AI, it works with every model provider Pydantic AI supports, from frontier Anthropic and OpenAI models through [Pydantic AI Gateway](https://pydantic.dev/ai-gateway) to open-weights models on your own GPUs.

## The elephant in the room: how I run 50 to 100 parallel agents with Paxie

Yes, I really do run 50 to 100 agents in parallel most days, sometimes more, sometimes fewer. And it should be obvious that I am not doing that by frantically alt-tabbing across 80 terminal windows running Pax.

Around October 2026, I got hooked on [Grok Bot](https://docs.grok.com/grok-bot/overview). I used it to run background loops that gathered context, triaged incoming ideas and bug reports, and funneled tasks into [Herdr](https://github.com/herdrdev/herdr) git worktrees running Pax instances. That setup got me to 15 to 30 agents working in parallel, and for a while I loved it. The catch with Grok Bot is hosted lock-in: you cannot swap models, you cannot read or edit your bots' system prompts, and the harness and conversation storage run on vendor servers rather than infrastructure you control.

At our Pydantic company retreat in Toronto, [Aditya Vardhan](https://github.com/adtyavrdhn) and I vibe-slopped an open prototype together ([which I posted about on LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7514032821649440769/)). The mascot came from [Samuel Colvin](https://github.com/samuelcolvin): when [Laís Carvalho](https://github.com/laisbsc) and I asked him, *"When you picture [Monty](https://pydantic.dev/articles/pydantic-monty) as a mascot, what animal is it?"*, Samuel immediately said a flying squirrel.

Aditya and I first named the project `montybot`, then renamed it **Sammy** (named after Sam Walton, obviously, not Samuel Colvin). Samuel Colvin hated the name Sammy so intensely that we had to send poor Sammy to live on a farm upstate, and eventually the name **Paxie** emerged.

Today, Paxie runs my entire agent swarm and a large chunk of my personal life:

- **Always on, everywhere:** I deploy Paxie on my own server and domain, backed by Pydantic AI, Pydantic AI Harness, Monty, DBOS durable workflows, PostgreSQL, and [Starlette](https://starlette.dev/), with an installable Progressive Web App (PWA) on my iPhone so my swarm never turns off.
- **Life automation with a scheduler and 120+ integrations:** Paxie does my grocery shopping; I literally put a camera inside my refrigerator so my grocery-shopping Paxie can check what we are running out of. Another Paxie updates our family calendar and alerts me whenever something comes up at my two kids' schools. Another tracks my finances, a Gmail-scrubbing Paxie automatically trashes marketing spam, and coding Paxies build all of my side projects. It connects to over 120 SaaS integrations and works with your Claude, ChatGPT, and Copilot subscriptions as well as your homelab models.
- **Inverting the human-agent contract:** Most agent UIs assume one human babysitting one agent loop. Aditya and I designed Paxie around the opposite contract: an ever-evolving army of specialized Paxies works autonomously in the background and reaches out to the human only when a real decision or live browser login takeover is needed.
- **150 GitHub issues in parallel without a giant server:** If I point my Paxies at 150 open issues in a repository, they fan out parallel **threads** to tackle them simultaneously. The Paxie server itself stays tiny because every thread executes its tools inside a disposable cloud sandbox (using your [Modal](https://modal.com/) API key or six other sandbox providers) or on your own hardware via **Paxie Dock** (`paxie dock`). With `paxie dock` running on my homelab, the agentic loop stays on my central Paxie server while file edits, compilers, and test suites execute across my docked machines' spare CPU and RAM.

![Paxie desktop web interface showing the squirrel mascot in the left sidebar with a Needs you badge, active and completed threads including Book the dentist for next week, Upgrade Starlette, Weekly groceries, Move the docs to the new theme, and Fix the flaky retry test, and a completed grocery order conversation in the center pane](https://pydantic.dev/assets/blog/pax-harness-1-0/paxie-desktop.png)


![Paxie Progressive Web App on a mobile screen showing the same Weekly groceries thread with Sonnet 5.5 selected, context meter at 173k of 1m tokens, and mobile reply bar](https://pydantic.dev/assets/blog/pax-harness-1-0/paxie-mobile.png) 

For my workflow, Paxie has already blown past everything I loved about Grok Bot while keeping every prompt, model choice, sandbox, and byte of data under my own roof. I wish we were shipping Paxie today alongside Pax 1.0, so consider this a sneak peek: **our `0.x` release of Paxie is coming in January**.

## Get started today

Pax 1.0, Pydantic AI Harness 1.0, Code Puppy, Termflow, and Prism are all open source and ready to run:

```bash
# Run Pax 1.0 immediately, or install it globally
uvx pydantic-ai-pax
uv tool install pydantic-ai-pax
# Build your own agents on Pydantic AI Harness 1.0
uv add pydantic-ai-harness
# Or run Code Puppy (rebuilt on Pax + all 9 sandbox extras + puppy personality)
uvx code-puppy
uv tool install code-puppy
# Bonus: play the real shareware DOOM inside Termflow 1.0
uvx --from "termflow-md[doom]" tf --doom-shareware
```
Explore the documentation and repositories:

- **[Pax 1.0 documentation](https://pydantic.dev/docs/ai/pax/)** and [`pydantic_ai_pax` source on GitHub](https://github.com/pydantic/pydantic-ai/tree/main/src/pydantic_ai_pax)
- **[Pydantic AI Harness 1.0 documentation](https://pydantic.dev/docs/ai/harness/)** and [Capabilities overview](https://pydantic.dev/docs/ai/capabilities/overview/)
- **[Code Puppy](https://github.com/mpfaffenberger/code_puppy)**, **[Termflow 1.0](https://github.com/mpfaffenberger/termflow)**, and **[Prism](https://github.com/mpfaffenberger/prism)**
- **[Pydantic Logfire LLM observability](https://pydantic.dev/logfire/llm-observability)** and **[Agent Sandboxes](https://pydantic.dev/logfire/agent-sandboxes)** to trace every Pax session and run agent-written Python in an isolated Monty interpreter

Come tell us what you build (and stay tuned for Paxie in January) in the **[Pydantic Slack](https://pydantic.dev/docs/logfire/join-slack/)**.
