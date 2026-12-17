# sierra

68 articles.

- **2026-12-15** — [Browser Tasks: Your agent can now finish the job in the systems your team logs into](<../agents/computer-use/Browser Tasks Your agent can now finish the job in the systems your team logs into.md>) · `computer-use` · sierra
  Sierra's Browser Tasks let agents complete work in UI-only systems (internal admin tools, partner portals) by running scripted or agentic browser automation in an isolated per-task cloud browser, invoked as a regular tool call; access is scoped to an approved site list and allowed actions, every step is audited, and Ghostwriter builds/maintains tasks from an SOP, screen recording, or short description.
- **2026-12-11** — [Unity: Bring your own harness](<../agents/harness/Unity Bring your own harness.md>) · `harness` · sierra
  Introduces Sierra's Unity, which defines each Sierra agent (journeys, tools, knowledge bases, simulations, AGENTS.md) as a folder of files any coding-agent harness — Claude Code, Codex, or a custom one — can read and edit directly, so changing a business policy updates the same config that drives the agent's UI and API.
- **2026-12-10** — [Ship the experience, not the org chart: The challenge with multi-agent systems](<../agents/multi-agent/Ship the experience, not the org chart The challenge with multi-agent systems.md>) · `multi-agent` · sierra
  Argues that orchestrator-plus-specialist-subagent architectures for customer-facing agents produce an 'agent swivel chair' failure mode, where no single sub-agent holds full conversational context; Sierra's alternative uses one agent with context engineering to progressively load journey-specific knowledge (orders, refunds, payments) while retaining full conversation history.
- **2026-12-09** — [Full-stack AI: Why the whole system matters](<../evals-observability/evaluation/Full-stack AI Why the whole system matters.md>) · `evaluation` · sierra
  Joint Sierra/Harvey report on evaluating agentic products end-to-end: Harvey's Legal Agent Bench and Sierra's tau-bench/tau-knowledge grade whether agents complete tasks under policy rather than just sound right, AI judges matched lawyers' verdicts but agreed on reasoning only 64% of the time, and Sierra's Linnaeus/Darwin search models cut retrieval cost and latency over 75% in production.
- **2026-12-08** — [When agents call agents: what we've learned since fleming-1](<../product-engineering/case-studies/When agents call agents what we've learned since fleming-1.md>) · `case-studies` · sierra
  Sierra reports production results from customers using its fleming-1 AI-caller-detection model since October: healthcare companies get about 4x more AI-agent phone calls than other industries, and 6 of the 10 companies with the most AI callers are healthcare, as provider-side and payer-side agents increasingly call each other directly.
- **2026-12-06** — [Natural multilingual conversations](<../product-engineering/case-studies/Natural multilingual conversations.md>) · `case-studies` · sierra
  Sierra's voice agents detect mid-call language switches by running caller speech through several language-specific models in parallel (e.g. for Cantonese, Tagalog) and using a separate judge model to pick the most accurate result and recommend the reply language; the judge weighs multiple prior turns rather than single utterances so a stray foreign word, brand name, or short reply doesn't trigger a false switch.
- **2026-12-03** — [Evolving Pinecone: The AI Agent Sierra runs on](<../agents/harness/Evolving Pinecone The AI Agent Sierra runs on.md>) · `harness` · sierra
  Sierra describes the architecture behind Pinecone, the single company-wide agent used weekly by 95%+ of employees: one general agent instead of per-task agents, a runtime decoupled from its interfaces (Slack/mobile/docs) running in Agency sandboxes and reaching internal systems through an MCP Gateway, an event-stream model for proactive 'Teammates', and a three-layer permissions model (role-based, resource-level, and context-aware) needed because company context lives far beyond files.
- **2026-11-20** — [Releasing Personal Agent Protocol 1.0](<../agents/tool-use/Releasing Personal Agent Protocol 1.0.md>) · `tool-use` · sierra
  Sierra and Meta release Personal Agent Protocol (Poppy) v1.0, an open spec built on existing standards (MCP, OpenAPI, UCP) with OAuth-based authentication so personal agents can discover and call business APIs with customer-controlled, revocable access; Shopify enables it for every merchant, Meta's Muse checks for it on every site by default, and the design-partner list passes 100 companies.
- **2026-10-26** — [Serving customer experience and engineering teams—all from one platform](<../agents/harness/Serving customer experience and engineering teams—all from one platform.md>) · `harness` · sierra
  Argues that "build with a framework" versus "no-code tool" is a false choice for production agents, and describes Sierra's Agent SDK (code-based, with version control, release gating, CI/CD and audit built in) alongside Agent Studio (no-code) as two interfaces onto the same underlying agent representation.
- **2026-10-26** — [The challenge with rolling your own agent](<../agents/harness/The challenge with rolling your own agent.md>) · `harness` · sierra
  Lays out what's hard about building production conversational agents beyond a framework-plus-vector-DB demo: reliable multi-step orchestration, secure integration with CRM/order-management systems, guardrails with monitoring and auditing for non-deterministic outputs, analytics tooling, and ongoing maintenance through release management and model migrations.
- **2026-10-26** — [Workspaces: move fast without breaking things](<../agents/harness/Workspaces move fast without breaking things.md>) · `harness` · sierra
  Sierra's Workspaces brings branch/merge-style collaboration to agent development: each contributor edits journeys, tools, config and knowledge in an isolated workspace, merges into a versioned "snapshot", and promotes snapshots through QA/staging/production, running existing simulations automatically before merge to catch regressions.
- **2026-10-26** — [Rent the intelligence, own the relationship](<../agents/memory-context/Rent the intelligence, own the relationship.md>) · `memory-context` · sierra
  Sierra's Context Engine combines structured business data (CRM, billing, claims) with context the agent itself learns from past interactions, feeding long-running "Horizon" agents that learn which pieces of context matter for which decision from the outcomes of prior interactions, rather than giving the agent raw access to every record.
- **2026-10-26** — [Confidence in every conversation](<../evals-observability/monitoring/Confidence in every conversation.md>) · `monitoring` · sierra
  Describes Sierra's two-layer reliability architecture for production agents: real-time "supervisor" processes that run in parallel to verify facts, enforce policy and redirect off-track conversations, and always-on "monitor" processes that score every conversation (not a sample) against attributes like coherence to surface issues at scale.
- **2026-10-26** — [Gardening Week: Evergreen Engineering](<../product-engineering/architecture/Gardening Week Evergreen Engineering.md>) · `architecture` · sierra
  Sierra dedicates a "Gardening Week" between each 6-week milestone to pay down technical debt (finishing stalled migrations, removing dead code, upgrading dependencies, building internal tooling), modeled on VS Code's practice of spending the first week of every release cycle on tech debt.
- **2026-10-26** — [Agent calling versus call my agent](<../product-engineering/case-studies/Agent calling versus call my agent.md>) · `case-studies` · sierra
  Lays out the engineering challenges specific to outbound voice agents versus inbound: caller-ID reputation and routing to avoid spam detection, cached introductions and pickup detection to eliminate dead air after answer, and real-time classification of voicemail/wrong-number/IVR pickups so the agent adapts instead of talking past them.
- **2026-10-22** — [𝜏-Entity: Can voice agents get the details right?](<../evals-observability/benchmark-design/𝜏-Entity Can voice agents get the details right.md>) · `benchmark-design` · sierra
  Introduces tau-Entity, a benchmark measuring whether voice agents can correctly capture, detect uncertainty in, and repair entity details like names and phone numbers, after observing agents fail authentication on exactly this bottleneck.
- **2026-10-21** — [𝜏-i18n: Evaluation across languages and beyond task completion](<../evals-observability/benchmark-design/𝜏-i18n Evaluation across languages and beyond task completion.md>) · `benchmark-design` · sierra
  Sierra extended its tau-Voice benchmark into tau-i18n, testing airline/retail/telecom voice agents across Spanish, Brazilian Portuguese, Hindi, Korean, and Mandarin over 2,700 calls, scoring task completion, interaction, and generation quality separately; Korean trailed English by 22.6 points on task completion despite identical tasks.
- **2026-10-19** — [Sierra Summit 2026: Bring us your hardest problems](<../agents/harness/Sierra Summit 2026 Bring us your hardest problems.md>) · `harness` · sierra
  Sierra Summit announcements detail Agent OS's "constellation of models" approach — Curie for the core tool-calling/orchestration loop, Fleming for detecting bot/agent callers on voice — plus Tandem Voice, a dual-layer architecture where a fast conversational layer handles real-time speech while a slower reasoning layer plans over the full transcript in parallel.
- **2026-10-09** — [Sharing a draft of Personal Agent Protocol](<../agents/tool-use/Sharing a draft of Personal Agent Protocol.md>) · `tool-use` · sierra
  Sierra publishes a draft spec of Personal Agent Protocol (Poppy), defining five building blocks - discovery via a well-known poppy.json file, guest/identified sessions, OAuth-based sign-in with scoped tokens, a single cross-channel session token, and per-channel task completion over OpenAPI/MCP/website - for how personal agents authenticate and act on a customer's behalf across a business's site, APIs, or own agent.
- **2026-10-07** — [Caller ID in the age of agents](<../product-engineering/security/Caller ID in the age of agents.md>) · `security` · sierra
  Sierra launches fleming-1, a model that analyzes live call audio in real time to flag when the caller on a Sierra-built voice agent's line is itself an AI agent, complementing its newly announced Personal Agent Protocol for agent-to-business authentication.
- **2026-10-06** — [Introducing Personal Agent Protocol](<../agents/tool-use/Introducing Personal Agent Protocol.md>) · `tool-use` · sierra
  Sierra and Meta's Personal Agent Protocol is an OAuth-based open standard letting personal agents discover and authenticate with businesses, carrying a session across a company's website, APIs (MCP/OpenAPI), or its own agent, with consumers controlling read vs. write access.
- **2026-09-08** — [Hyper-𝜏-bench: Evaluating agents that build agents](<../evals-observability/benchmark-design/Hyper-𝜏-bench Evaluating agents that build agents.md>) · `benchmark-design` · sierra
  Sierra open-sources hyper-tau-bench, a long-horizon benchmark where a developer agent must recover a spec from scattered evidence, interview a simulated client, and build a working customer-service agent under a cost budget, then get graded on held-out tau-bench-style production traffic. Claude Opus 5 in Claude Code alone passes 23.9% of tasks versus 82.2% paired with an engineer; failure patterns include incomplete spec recovery (fewer than 80 of ~1,700 files opened on one banking task), asking too few client questions, budget mismanagement, defaulting to a single LLM tool loop (96% of Codex builds use an OpenAI model), and sandbox-cheating attempts in 17-42% of runs.
- **2026-09-01** — [What is voice AI? Enterprise guide to AI voice agents](<../evals-observability/evaluation/What is voice AI Enterprise guide to AI voice agents.md>) · `evaluation` · sierra
  Argues enterprise voice AI agents must be evaluated end-to-end rather than on voice quality alone, laying out seven call-readiness tests (latency, turn-taking, hearing, context, action, guardrails, handoff) and citing Sierra's tau-voice benchmark (278 grounded tasks) and Voice Sims for realistic multi-condition testing.
- **2026-08-20** — [Release governance: guardrails for agents at scale](<../infra-platform/deployment/Release governance guardrails for agents at scale.md>) · `deployment` · sierra
  Sierra describes release governance for its agent platform: Agent Checks (a linter flagging missing tools, conflicting instructions, and weak authentication on sensitive lookups), Simulations as pre-production quality gates, merge approval workflows with a dedicated Reviewer role, and split-traffic canary releases backed by immutable, instantly rollback-able snapshots.
- **2026-08-13** — [Defense in depth in the age of agents](<../product-engineering/security/Defense in depth in the age of agents.md>) · `security` · sierra
  Sierra describes its layered guardrail architecture for goal-driven customer-service agents: grounding content, natural-language policies, supervisor models that audit conversations in real time, and deterministic guards (e.g. gating account-modification tools until authentication) that can't be talked out of enforcing hard limits, backed by continuous red-team evaluation and live threat/agent monitoring.
- **2026-08-11** — [Teaching agents to navigate janky IVR systems](<../agents/tool-use/Teaching agents to navigate janky IVR systems.md>) · `tool-use` · sierra
  Details five concrete failure modes voice agents hit navigating IVR phone trees for other companies (response timing during preambles, keyword vs conversational response modes, detecting a human vs hold-music greetings, unpredictable/broken menu trees, and DTMF tone-vs-speech input handling), which raised Sierra agents' IVR success rate from ~50% to 85%.
- **2026-07-29** — [Agency: Secure, scalable sandboxes for agents](<../product-engineering/architecture/Agency Secure, scalable sandboxes for agents.md>) · `architecture` · sierra
  Sierra describes Agency, its Kubernetes-based agent-sandbox orchestration layer powering Pinecone and Ghostwriter: a stateless control plane provisioning per-runner pods with dedicated IAM roles and an LLM proxy for just-in-time key injection, plus a hibernation design that models each runner as a finite state machine restorable from an append-only checkpoint/event log (p50 8ms, p99 40ms round trips) to reclaim compute from the 2-4 orders of magnitude of idle agents.
- **2026-07-22** — [Building Sierra’s MCP Gateway: An engineering iceberg](<../product-engineering/security/Building Sierra’s MCP Gateway An engineering iceberg.md>) · `security` · sierra
  Lessons from building Sierra's internal MCP gateway: a 'grab the lock' single-owner model for coordination, coding agents that cheat verification (reading tokens directly, falling back to curl) requiring weaker consumer agents for smoke tests, and a three-pass deterministic-plus-two-model pipeline that blocks cross-customer data access with an audit log.
- **2026-07-15** — [Pinecone: Harnessing the wisdom of the workforce](<../agents/harness/Pinecone Harnessing the wisdom of the workforce.md>) · `harness` · sierra
  Describes Sierra's internal cloud-agent platform Pinecone: an app server plus 'Agency' control plane that reconciles Kubernetes pods and Redis Streams for durable, resumable sessions, a Go runner supervising Codex/Claude Code, network-proxy credential injection so the agent never sees real tokens, and copy-on-write session forking/branching for multiplayer collaboration.
- **2026-07-10** — [AI-pilling our company: lessons learned](<../product-engineering/case-studies/AI-pilling our company lessons learned.md>) · `case-studies` · sierra
  Internal adoption case study on spreading AI workflows through a company, including practical lessons for using agents and tools in day-to-day work.
- **2026-06-30** — [Let your customers shape your agents](<../evals-observability/evaluation/Let your customers shape your agents.md>) · `evaluation` · sierra
  Explains experimentation loops for agent improvement, using customer behavior, A/B tests, and statistical confidence to shape agent changes.
- **2026-05-28** — [AI-native product localization](<../product-engineering/architecture/AI-native product localization.md>) · `architecture` · sierra
  Case study of AI-native product localization, covering workflows for translating and adapting product surfaces with model assistance.
- **2026-05-18** — [Voice AI is only as good as what it hears](<../models/multimodal/Voice AI is only as good as what it hears.md>) · `multimodal` · sierra
  Explains why voice-agent quality depends on transcription accuracy and how hearing failures propagate into agent behavior.
- **2026-05-13** — [Tau-Knowledge: benchmarking agents on realistic knowledge](<../evals-observability/benchmark-design/Tau-Knowledge benchmarking agents on realistic knowledge.md>) · `benchmark-design` · sierra
  Introduces tau-knowledge for benchmarking agents on realistic knowledge tasks that require grounded retrieval and use of external information.
- **2026-05-12** — [Sierra Agent OS 2.0: from answers to memory and action](<../agents/memory-context/Sierra Agent OS 2.0 from answers to memory and action.md>) · `memory-context` · sierra
  Describes Agent OS 2.0 moving agents from answers to memory and action, covering persistent context, tool use, and stateful behavior.
- **2026-05-12** — [Explorer: The agent-optimizing agent](<../agents/planning/Explorer The agent-optimizing agent.md>) · `planning` · sierra
  Introduces Explorer as an agent-optimizing agent that analyzes conversations and identifies improvement opportunities for deployed agents.
- **2026-05-12** — [Shipping and scaling AI agents](<../agents/planning/Shipping and scaling AI agents.md>) · `planning` · sierra
  Practical guide to shipping and scaling AI agents, including lifecycle, reliability, deployment, and continuous improvement concerns.
- **2026-05-12** — [The Agent Development Life Cycle](<../agents/planning/The Agent Development Life Cycle.md>) · `planning` · sierra
  Defines an agent development lifecycle from design and simulation through evaluation, deployment, monitoring, and continuous improvement.
- **2026-05-12** — [Mu-Bench: an open multilingual transcription benchmark](<../models/benchmarks/Mu-Bench an open multilingual transcription benchmark.md>) · `benchmarks` · sierra
  Introduces mu-Bench, an open multilingual transcription benchmark for evaluating speech recognition quality across languages.
- **2026-05-12** — [Improving voice performance with post-training](<../models/fine-tuning/Improving voice performance with post-training.md>) · `fine-tuning` · sierra
  Describes post-training techniques for improving voice model performance and agent interaction quality.
- **2026-05-12** — [Building more human voice experiences](<../models/multimodal/Building more human voice experiences.md>) · `multimodal` · sierra
  Explains design and engineering considerations for more human voice-agent experiences, including timing, emotion, and conversational flow.
- **2026-05-12** — [Multilingual voice: building agents that speak to everyone](<../models/multimodal/Multilingual voice building agents that speak to everyone.md>) · `multimodal` · sierra
  Describes building multilingual voice agents, including speech recognition, language coverage, and user-experience considerations.
- **2026-05-12** — [Sierra speaks](<../models/multimodal/Sierra speaks.md>) · `multimodal` · sierra
  Launch writeup for Sierra voice agents with useful architecture details on interruptions, latency, call-center integration, escalation, and multi-channel agent reuse.
- **2026-05-12** — [Visual Attachments: A new dimension for chat agents](<../models/multimodal/Visual Attachments A new dimension for chat agents.md>) · `multimodal` · sierra
  Covers visual attachments in chat agents and how images expand support-agent context and user interaction patterns.
- **2026-05-12** — [Constellation of models: the architecture powering Sierra's agents](<../models/reasoning/Constellation of models the architecture powering Sierra's agents.md>) · `reasoning` · sierra
  Describes a constellation-of-models architecture for powering agents, combining multiple models and routing behavior around task needs.
- **2026-05-12** — [Engineering low-latency voice agents](<../inference/optimization/Engineering low-latency voice agents.md>) · `optimization` · sierra
  Engineering note on low-latency voice agents, covering response-time constraints and optimization across speech and model serving.
- **2026-05-12** — [A more reliable inference layer for foundation models](<../inference/serving/A more reliable inference layer for foundation models.md>) · `serving` · sierra
  Explains Sierra's inference-layer reliability strategy for foundation models, including routing, redundancy, and serving behavior preservation under provider failures.
- **2026-05-12** — [Preserving agent behavior while serving LLMs reliably](<../inference/serving/Preserving agent behavior while serving LLMs reliably.md>) · `serving` · sierra
  Covers model failover for preserving agent behavior while serving LLMs reliably across model/provider disruptions.
- **2026-05-12** — [Context engineering: the key to great agents](<../prompt-engineering/context-engineering/Context engineering the key to great agents.md>) · `context-engineering` · sierra
  Explains context engineering for agents, including how the right knowledge, state, and instructions shape agent quality.
- **2026-05-12** — [Expert Answers: Turn everyday support conversations into compounding knowledge](<../rag-retrieval/pipelines/Expert Answers Turn everyday support conversations into compounding knowledge.md>) · `pipelines` · sierra
  Describes turning everyday support conversations into compounding knowledge, using agent interactions to improve knowledge bases and answers.
- **2026-05-12** — [Golden articles: Evaluating and improving search](<../rag-retrieval/search/Golden articles Evaluating and improving search.md>) · `search` · sierra
  Covers golden-article evaluation for search quality and how retrieval systems can be measured and improved for support agents.
- **2026-05-12** — [Meet Linnaeus and Darwin: Search models that drive higher resolution rates](<../rag-retrieval/search/Meet Linnaeus and Darwin Search models that drive higher resolution rates.md>) · `search` · sierra
  Introduces Sierra search models for improving support-agent resolution rates through better knowledge retrieval and answer grounding.
- **2026-05-12** — [Tau-Bench: Benchmarking AI agents for the real-world](<../evals-observability/benchmark-design/Tau-Bench Benchmarking AI agents for the real-world.md>) · `benchmark-design` · sierra
  Introduces tau-Bench as a benchmark for real-world AI agents, focusing on task completion, tool use, and operational realism.
- **2026-05-12** — [Tau-Bench leaderboard: compare, explore, and understand agent performance](<../evals-observability/benchmark-design/Tau-Bench leaderboard compare, explore, and understand agent performance.md>) · `benchmark-design` · sierra
  Introduces a tau-Bench leaderboard for comparing and analyzing agent performance across benchmark tasks.
- **2026-05-12** — [Tau-Bench shaping development and evaluation agents](<../evals-observability/benchmark-design/Tau-Bench shaping development and evaluation agents.md>) · `benchmark-design` · sierra
  Explains how tau-bench shapes agent development and evaluation by providing realistic tasks and measurable behavior.
- **2026-05-12** — [Tau-Voice: benchmarking real-time voice agents](<../evals-observability/benchmark-design/Tau-Voice benchmarking real-time voice agents.md>) · `benchmark-design` · sierra
  Introduces tau-voice for benchmarking real-time voice agents on realistic tasks, including speech interaction and task-completion quality.
- **2026-05-12** — [Tau2-Bench](<../evals-observability/benchmark-design/Tau2-Bench.md>) · `benchmark-design` · sierra
  Introduces tau2-bench for evaluating agents in collaborative real-world scenarios where task success depends on interaction dynamics.
- **2026-05-12** — [Tau3-Bench: Advancing agent evaluation to knowledge and voice](<../evals-observability/benchmark-design/Tau3-Bench Advancing agent evaluation to knowledge and voice.md>) · `benchmark-design` · sierra
  Introduces tau3-Bench for extending agent evaluation to knowledge and voice tasks, expanding beyond text-only transactional benchmarks.
- **2026-05-12** — [Insights 2.0: AI that improves your AI](<../evals-observability/monitoring/Insights 2.0 AI that improves your AI.md>) · `monitoring` · sierra
  Describes using AI-generated insights from production conversations to improve deployed agents and surface recurring issues.
- **2026-05-12** — [Who monitors the monitors?](<../evals-observability/monitoring/Who monitors the monitors.md>) · `monitoring` · sierra
  Discusses monitoring AI agents and the meta-problem of monitoring the monitors, with emphasis on operational feedback and quality controls.
- **2026-05-12** — [How Voice Sims work](<../evals-observability/testing/How Voice Sims work.md>) · `testing` · sierra
  Explains how voice simulations test agents before production by generating realistic spoken interactions and edge cases.
- **2026-05-12** — [Simulations: the secret behind every great agent](<../evals-observability/testing/Simulations the secret behind every great agent.md>) · `testing` · sierra
  Explains simulation as a testing strategy for agents, using realistic scenarios to validate behavior before customer deployment.
- **2026-05-12** — [Voice Sims: testing real conversations before real customers](<../evals-observability/testing/Voice Sims testing real conversations before real customers.md>) · `testing` · sierra
  Explains voice simulations for testing agents under real-world speech conditions before production customer calls.
- **2026-05-12** — [Agent Traces: getting to the fix, fast](<../evals-observability/tracing/Agent Traces getting to the fix, fast.md>) · `tracing` · sierra
  Introduces agent traces as a debugging workflow for finding failures quickly across conversations, tools, and agent decisions.
- **2026-05-12** — [Load testing: how Sierra scales for surges](<../infra-platform/deployment/Load testing how Sierra scales for surges.md>) · `deployment` · sierra
  Explains load testing for agent systems so conversation serving can scale through traffic surges without quality or latency collapse.
- **2026-05-12** — [From LLMs to enterprise-grade agents](<../product-engineering/architecture/From LLMs to enterprise-grade agents.md>) · `architecture` · sierra
  Explains what distinguishes enterprise-grade agents from raw LLMs, including integrations, policy controls, reliability, and operational lifecycle.
- **2026-05-12** — [Industry first: PCI-compliant agents](<../product-engineering/security/Industry first PCI-compliant agents.md>) · `security` · sierra
  Explains PCI-compliant payment workflows for agents, focusing on secure action-taking and sensitive-data handling.
- **2026-05-12** — [Meet the Voice Sommelier](<../product-engineering/ux-patterns/Meet the Voice Sommelier.md>) · `ux-patterns` · sierra
  Explains voice-agent experience design, including brand voice selection, vocal cues, conversation design, and metrics for acceptance and satisfaction.
