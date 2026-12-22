# together

115 articles.

- **2026-12-21** — [Together AI adds native SkyPilot support for GPU Clusters](<../infra-platform/gpu-clusters/Together AI adds native SkyPilot support for GPU Clusters.md>) · `gpu-clusters` · together
  Together AI adds native SkyPilot support for its GPU Clusters, letting SkyPilot schedule training, RL, batch inference, and serving jobs against a Together cluster's kubeconfig context with InfiniBand/NCCL auto-configured via network_tier: best, including LoRA-to-full-finetune recipes on H100/H200 nodes and SkyPilot Pools for queued batch inference.
- **2026-12-21** — [How we manage the lifecycle of ZDR prompts](<../product-engineering/security/How we manage the lifecycle of ZDR prompts.md>) · `security` · together
  Together AI details how Zero Data Retention is implemented across its inference pipeline's four stages (edge gateway, regional router, inference server, model workers), specifying what counts as ZDR-covered data (prompts, token IDs, KV cache tensors, routing hashes/embeddings) versus excluded billing usage data, and how KV cache entries are the one place inference data can outlive a single request.
- **2026-12-18** — [Multi-cluster is where you start, not where you end up](<../infra-platform/gpu-clusters/Multi-cluster is where you start, not where you end up.md>) · `gpu-clusters` · together
  Together AI explains why fine-tuning infrastructure is multi-cluster from day one (InfiniBand doesn't span data centers) and describes its portable dataplane (Flyte, Volcano, the Kubeflow training operator) installed per-cluster from a single registry entry, with Together GPU Clusters resizing clusters on demand based on queue depth rather than utilization so idle headroom defaults to zero.
- **2026-12-16** — [Multi-teacher on-policy distillation (MOPD)](<../models/fine-tuning/Multi-teacher on-policy distillation (MOPD).md>) · `fine-tuning` · together
  Together AI's MOPD recipe trains one GRPO expert per domain (math, instruction-following, Game of 24), then distills a single Qwen3.8-27B student from all three on-policy, with each expert grading the student's own rollouts token-by-token; after 50 steps the student lands within 1.5 points of each expert on its domain but also inherited a reward hack from the instruction-following teacher, all for about $122 of GPU time in 101 minutes.
- **2026-12-07** — [Moonshot Kimi K3.1 Pro API: pricing, fine-tuning and code](<../models/releases/Moonshot Kimi K3.1 Pro API pricing, fine-tuning and code.md>) · `releases` · together
  Together AI's guide to Kimi K3.1 Pro (Moonshot's 2.8T-param MoE, 104B active, 1M-token context) covers serverless pricing ($2/$0.20 cached/$10 per 1M tokens), measured prompt-cache hit rates (~99% across 57 follow-up requests), tool/structured-output calls, and LoRA fine-tuning costs on Together Post-Training, versus Kimi K3's 61.2% vs 55.95% on Kimi Code Bench 3.0 Long-horizon.
- **2026-11-26** — [Distilling Kimi-K3.1-Pro into Qwen3.8-27B: Teaching a model a new language](<../models/fine-tuning/Distilling Kimi-K3.1-Pro into Qwen3.8-27B Teaching a model a new language.md>) · `fine-tuning` · together
  Walks through distilling Kimi-K3.1-Pro's Lao translation ability into Qwen3.8-27B via a LoRA adapter trained on ~3,800 teacher translations, raising Lao chrF++ from 5.5 to 44.3 (93% of the teacher) for $260, and shows that mixing in ~1,000 Thai examples was needed to stop the fix from catastrophically overwriting the model's existing Thai translation skill.
- **2026-11-25** — [Introducing Hurdle: Run agent evals on your API, skills, and docs](<../evals-observability/evaluation/Introducing Hurdle Run agent evals on your API, skills, and docs.md>) · `evaluation` · together
  Introduces Hurdle, Together's open-source npm library for evaluating how well coding agents (Claude Code, Codex) use a platform's API/SDK/docs, combining code-check assertions, action-blocking guards, and LLM-judge rubrics, and running agents in isolated sandboxes where a proxy swaps in real API keys so agents never see them directly.
- **2026-11-21** — [Qwen4 Max is live on Together AI](<../models/releases/Qwen4 Max is live on Together AI.md>) · `releases` · together
  Together AI puts Qwen4 Max's 1M-token context window to the test by feeding it all 344 files (652,519 tokens) of the Tornado Python web framework plus a bug report, with no tools and no retrieval step; the model's patch to a websocket write_message error-logging bug passes the maintainers' tests, cites a precedent elsewhere in the repo, and cost $0.69 at sale pricing ($1.05/$3.15 per 1M in/out tokens).
- **2026-11-21** — [Security event: Prompt leakage for requests in June and July of 2026](<../product-engineering/security/Security event Prompt leakage for requests in June and July of 2026.md>) · `security` · together
  Together AI discloses that an AI coding agent committed a credential to its public xorl GitHub repo during development, which an unauthorized party used to download prompt samples (from MiniMax M3, GLM-5.2, and Kimi K2.6 requests) stored in a private Hugging Face repo; remediation includes scoped/short-lived and keyless credentials, PR credential scanning, zero data retention as the new-account default, and updated controls on AI coding agent workflows.
- **2026-11-20** — [Qwen3 TTS is now available on Together AI](<../models/releases/Qwen3 TTS is now available on Together AI.md>) · `releases` · together
  Together AI is serving Qwen3 TTS, an open text-to-speech model with nine preset voices controllable by plain-language delivery instructions across 10 languages, at $20 per 1M characters; Together's tuned serving stack achieves time-to-first-audio as low as 97ms via HTTP streaming and a WebSocket API for incrementally arriving text.
- **2026-11-19** — [Tencent Hy4 is live on Together AI](<../models/releases/Tencent Hy4 is live on Together AI.md>) · `releases` · together
  Tencent's Hy4 -- a 770B-parameter MoE model (49B active per token) with a 1M-token context window and its family's first image input -- launched on Together Serverless Inference at $0.83/$2.50 per 1M input/output tokens; Together's tests show it accurately extracting chart data from a screenshot and rebuilding the chart as HTML, and writing a working browser game from a single prompt.
- **2026-11-19** — [Introducing Together Storage Accelerator: fast, free data caching for your GPU cluster](<../infra-platform/gpu-clusters/Introducing Together Storage Accelerator fast, free data caching for your GPU cluster.md>) · `gpu-clusters` · together
  Together AI launched Together Storage Accelerator (TSA), a free distributed NVMe caching layer (built on its ASTRA transport) in front of S3/R2/Hugging Face Hub for GPU clusters, measuring ~20x faster warm reads (3.4 GB/s/node vs 143-169 MB/s cross-cloud), 60-80x lower latency on small files, and a single origin fetch for 200 nodes pulling the same checkpoint.
- **2026-11-16** — [Making open models work for long-horizon agentic workloads](<../agents/harness/Making open models work for long-horizon agentic workloads.md>) · `harness` · together
  Together AI (inference engine) and Ollama (harness) lay out how prefix/KV caching works for agentic coding workloads and give concrete rules to avoid invalidating the cache every turn, such as appending late-loaded tool definitions to the end of the prompt instead of the top of the tool list.
- **2026-11-16** — [Last year we built megakernels. This year we deleted them: The road to Together Compiler](<../inference/kernels/Last year we built megakernels. This year we deleted them The road to Together Compiler.md>) · `kernels` · together
  Together AI shows Torch Inductor's heuristics misfire badly (a weight-freezing flag gives +10-26% throughput at large batch but a 49% slowdown at batch 1) and that with just CUDA Graphs and Programmatic Dependent Launch on default Inductor kernels they recover 96-98% of hand-written megakernel performance on Llama 1B/H100, then beat the megakernel by up to 1.7x (1100+ TPS) with multi-kernels, motivating their new Together Compiler.
- **2026-11-16** — [How we make Together AI easy for coding agents to use](<../evals-observability/evaluation/How we make Together AI easy for coding agents to use.md>) · `evaluation` · together
  Together AI describes its agent-experience (AX) eval harness: a fixed task list run under baseline/MCP/skills configurations across three models with two attempts each inside sandboxed GitHub Actions runs, scored pass/fail/partial by an LLM judge that reviews the recorded session, which surfaced and fixed gaps like missing GPU-cluster pricing docs.
- **2026-11-04** — [Together Compiler: Continual Compilation for AI inference](<../inference/kernels/Together Compiler Continual Compilation for AI inference.md>) · `kernels` · together
  Together AI details Together Compiler (TKCC), which uses a swarm of agents coordinating over a message board plus 'persistent engines' (hot-reloadable forward passes, no VLLM/SGLang restarts) and a custom parallelism cost model to continually recompile inference kernels; reports up to 2.6x higher TPS across Kimi K3/GLM 5.3/MiniMax M3.1-Flash/DeepSeek v4.1-Flash, SOTA InferenceX low-latency numbers (1111 TPS MiniMax, 1205 TPS DeepSeek), 1.7x over hand-tuned megakernels on Llama 1B batch-1, and 252x higher experiment throughput than baseline agentic optimization systems.
- **2026-11-04** — [Polymorphic Inference: self-tuning inference for open models](<../inference/optimization/Polymorphic Inference self-tuning inference for open models.md>) · `optimization` · together
  Together AI's research-agenda post coining 'Polymorphic Inference' (vs. legacy 'Static Inference') to describe adapting serving systems to fast-moving model architectures, traffic shapes, and hardware (B200/GB300/Vera Rubin); introduces Together Compiler for agent-driven Continuous Compilation and previews shape-shifting speculative decoding, a ThunderAgent router, and workload-aware model routing (TogetherLink).
- **2026-10-27** — [Auto repair for Together GPU Clusters: from GPU fault to healthy node](<../infra-platform/gpu-clusters/Auto repair for Together GPU Clusters from GPU fault to healthy node.md>) · `gpu-clusters` · together
  Together AI details its automatic GPU node repair pipeline: dual-sided detection (in-VM exporters for Xid/ECC/PCIe errors, host-side InfiniBand and reachability checks), a policy layer separating what/whether/when decisions, an escalation ladder from reboot to quick reprovision to migration, cluster-wide safety rails (cooldown, circuit breaker, concurrency budgets), and automatic re-validation of vacated hosts before they rejoin the fleet.
- **2026-10-19** — [Together Post-Training: frontier-grade model shaping, the way that fits you](<../models/reinforcement-learning/Together Post-Training frontier-grade model shaping, the way that fits you.md>) · `reinforcement-learning` · together
  Together launches a post-training service giving dedicated GPU 'Model Resources' with separate Trainer/Generator instances for RL (GRPO, CISPO, DPPO) and SFT/LoRA, using Rollout Routing Replay and other numerics-alignment work to curb training/inference policy drift, plus multi-LoRA serving and FP4 merged inference for deployment.
- **2026-09-23** — [How to train your own Jev for $17](<../models/fine-tuning/How to train your own Jev for $17.md>) · `fine-tuning` · together
  Together shows how to fine-tune your own Jev-style structured classifier for about $17 using the open-source tev1 repo, demonstrated by training together/Tev1-4B-experimental on Qwen3.5 4B and deploying it as a serverless API endpoint.
- **2026-09-22** — [Canary rollouts: upgrade models in production without downtime](<../infra-platform/deployment/Canary rollouts upgrade models in production without downtime.md>) · `deployment` · together
  Together AI details its canary/blue-green/rolling rollout engine for swapping production model deployments, covering the step state machine (scale target, health gate, traffic shift, propagation wait, source drain, metric gate), regression vs. threshold metric checks on router latency/error rate/inflight requests, and timing-window math; a live Qwen2.5-7B to Qwen3.5-9B canary catches a 137% p95 latency regression (1,740ms vs. 734ms) at 10% traffic and reverses cleanly with 6,800 requests and zero errors.
- **2026-09-18** — [How a global fintech scaled coding agent traffic with Dedicated Model Inference](<../inference/optimization/How a global fintech scaled coding agent traffic with Dedicated Model Inference.md>) · `optimization` · together
  A fintech running coding-agent traffic on GLM-5.2 (MoE) via Together's Dedicated Model Inference hit prefill/KV-cache exhaustion and multi-minute queuing after a replica reshape; self-serve endpoint control let them fix it same-day by restoring cache-session-aware routing over cache-aware-by-hash and widening max-inflight-per-worker, while a metrics API traced a 192s slow request to a 2.3M-token prefill backlog rather than compute cost.
- **2026-09-16** — [Migrating from closed to open source models, Together](<../infra-platform/deployment/Migrating from closed to open source models, Together.md>) · `deployment` · together
  Together AI's Discover-Evaluate-Adapt-Decide-Production playbook for migrating production LLM workloads from closed to open-source models: replaying real production traffic instead of generic benchmarks (FrontierCode, tau-bench, LMArena) for evaluation, adaptation levers ranked by effort (prompt engineering, inference settings, harness/context engineering, fine-tuning), and canary rollouts starting at 10% of traffic, with customers reporting up to 70% cost reduction.
- **2026-09-11** — [Together AI expands fine-tuning service with more models, live metrics, and finer controls](<../models/fine-tuning/Together AI expands fine-tuning service with more models, live metrics, and finer controls.md>) · `fine-tuning` · together
  Together Fine-Tuning adds Expert LoRA (adapters on MoE expert layers instead of just attention), which recalled 89% of 200 injected facts vs 15% for attention-only adapters and won MMLU-Pro 75.3% to 71.5%, plus early stopping on validation-loss plateau, arbitrary batch sizes via gradient accumulation, tokenized-dataset previews, per-example sample weights, and training price cuts of 30-70%.
- **2026-09-10** — [To Infinity and Beyond: ThunderKittens Now on NVIDIA Vera Rubin NVL72!](<../inference/kernels/To Infinity and Beyond ThunderKittens Now on NVIDIA Vera Rubin NVL72!.md>) · `kernels` · together
  Together's kernels team ports ThunderKittens NVFP4/FP8 GEMM kernels to NVIDIA Vera Rubin NVL72, exploiting the doubled-K tensor-core step and expanded 576-column tensor memory to push past the ~42-44% of roofline achieved by naively reusing Blackwell kernels, reaching over 22 PFLOPS and competitive with cuBLAS and CuTe DSL.
- **2026-09-10** — [Introducing preemptible compute: the same compute, half the price](<../infra-platform/gpu-clusters/Introducing preemptible compute the same compute, half the price.md>) · `gpu-clusters` · together
  Together GPU Clusters adds preemptible Kubernetes nodes billed sub-hourly at a flat 50% of on-demand price, with a 5-minute SIGTERM drain window for reclamation; aimed at checkpointable/retryable work like ablations, evals, and batch inference, while coordinators and user-facing replicas stay on standard nodes.
- **2026-09-09** — [The Open Source AI Stack](<../agents/harness/The Open Source AI Stack.md>) · `harness` · together
  Together AI outlines the 'MIGHT stack' for building coding agents on open models: choosing model size (e.g. Kimi K3 vs. GLM 5.3 Flash), inference providers, gateways/routers (OpenRouter, Vercel AI Gateway, LiteLLM), harnesses (PI, OpenCode, Amp), and tools (skills, MCP), plus guidance on managing context and starting fresh sessions to avoid degraded agent output.
- **2026-08-28** — [GLM-5.3 vs. GLM-5.3 Flash on DeepSWE: Cost, Coding, and Routing](<../models/benchmarks/GLM-5.3 vs. GLM-5.3 Flash on DeepSWE Cost, Coding, and Routing.md>) · `benchmarks` · together
  Benchmarks GLM-5.3 against its distilled GLM-5.3 Flash sibling on 900 DeepSWE rollouts: a Flash-first, escalate-on-test-failure cascade solves 80.9% of tasks at $1.70 vs. the full model's 69.0% at $3.99, showing distillation mainly cost first-try reliability (recoverable via retries) rather than ceiling capability, at 17x lower per-rollout price.
- **2026-08-21** — [GLM-5.3 vs. Claude Fable 5 on DeepSWE: Cost, Coding, and Routing](<../models/benchmarks/GLM-5.3 vs. Claude Fable 5 on DeepSWE Cost, Coding, and Routing.md>) · `benchmarks` · together
  On 113 DeepSWE coding tasks (904 rollouts), GLM-5.3 and Claude Fable 5 tie on pass@1 (69.0% vs 69.7%) but GLM-5.3 wins pass@2 (81.1% vs 77.1%) and pass@4 (87.6% vs 84.1%) while costing 5.4x less per rollout ($3.99 vs $21.63), yielding 17 vs 3 solves per $100 spent.
- **2026-08-21** — [GLM-5.3 vs. GPT-5.6 Sol on DeepSWE: Cost, Coding, and Routing](<../models/benchmarks/GLM-5.3 vs. GPT-5.6 Sol on DeepSWE Cost, Coding, and Routing.md>) · `benchmarks` · together
  On 113 DeepSWE tasks, GPT-5.6 Sol edges GLM-5.3 on pass@1 (72.7% vs 69.0%) but GLM-5.3 ties or leads at pass@2/pass@4 (87.6% vs 85.8%) at 2.1x lower cost ($3.99 vs $8.37/rollout); cascading GLM-5.3 first and escalating to Sol on test failure solves 85.9% of tasks at $6.61 each, beating either model alone.
- **2026-08-18** — [DeepSeek V4 Pro 0813 vs GPT-5.6 Sol on DeepSWE: Cost, Coding, and Routing](<../models/benchmarks/DeepSeek V4 Pro 0813 vs GPT-5.6 Sol on DeepSWE Cost, Coding, and Routing.md>) · `benchmarks` · together
  Benchmarks DeepSeek V4 Pro 0813 against GPT-5.6 Sol on 113 DeepSWE coding tasks (904 rollouts): Sol wins pass@1 (72.7% vs 62.8%) but Pro's pass@4 (88.5% vs 85.8%) overtakes it at 1/35th the per-rollout cost, and a Pro-first-escalate-to-Sol cascade solves 83.0% of tasks at $3.35 each versus Sol alone at 72.7% for $8.37, though Sol's failures regress passing tests more often (20% vs 11%).
- **2026-08-17** — [DeepSeek V4 Pro 0813 vs Claude Fable 5 on DeepSWE: Cost, Coding, and Routing](<../models/benchmarks/DeepSeek V4 Pro 0813 vs Claude Fable 5 on DeepSWE Cost, Coding, and Routing.md>) · `benchmarks` · together
  Benchmarks DeepSeek V4 Pro 0813 against Claude Fable 5 on 113 DeepSWE coding tasks (904 rollouts): Fable leads pass@1 (69.7% vs 62.8%) but Pro catches up by pass@4 (88.5% vs 84.1%) at 1/90th the per-rollout cost, and a Pro-first-escalate-to-Fable cascade solves 82.7% of tasks at $8.28 each, beating Fable alone (69.7% at $21.63) and even a perfect oracle router (78.8%).
- **2026-08-17** — [A/B test models in production](<../infra-platform/deployment/AB test models in production.md>) · `deployment` · together
  Explains Together AI's endpoint-level A/B testing for production model traffic: one control plus up to 20 variants with fixed percentage splits independent of replica autoscaling, etag-guarded ramping, sampling-key-based cohort stickiness, and promote-then-delete rollout to end an experiment. Walks through a live run ramping 95/5 to 80/20 to 50/50 and shows observed traffic shares matching the configured percents.
- **2026-08-06** — [DeepSeek-V4 Flash 0731 vs GPT-5.6 Luna on DeepSWE: Cost and Coding](<../models/benchmarks/DeepSeek-V4 Flash 0731 vs GPT-5.6 Luna on DeepSWE Cost and Coding.md>) · `benchmarks` · together
  Benchmarks DeepSeek-V4 Flash 0731 against GPT-5.6 Luna on all 113 DeepSWE coding tasks (900 rollouts): Luna leads pass@1 67.2% vs 53.3% but costs 6x more ($0.61 vs $0.10/rollout); shows a DeepSeek-first cascade that escalates to Luna only on failure solves 78.9% of tasks at $0.385 each, beating Luna alone on both accuracy and cost.
- **2026-08-01** — [Kimi K3: The Complete Developer Guide](<../models/releases/Kimi K3 The Complete Developer Guide.md>) · `releases` · together
  Together AI's developer guide to Moonshot's Kimi K3, a 2.8T-parameter open-weight model using Kimi Delta Attention, Attention Residuals, and a Stable LatentMoE framework (16-of-896 expert routing via Quantile Balancing and Per-Head Muon); covers 1M-context caching, dynamic tool loading, and benchmark results where K3 leads on SWE Marathon and BrowseComp while trailing Claude Fable 5 and GPT 5.6 Sol on some evals.
- **2026-07-31** — [Autoscaling endpoints for LLM inference](<../inference/optimization/Autoscaling endpoints for LLM inference.md>) · `optimization` · together
  Together AI details its dedicated-inference autoscaler (proportional control loop, asymmetric scale-up/scale-down windows) and compares 8 scaling metrics; an experiment replaying sine-wave + spike traffic under inflight_requests, ttft-p95, and gpu_utilization policies shows only the concurrency-based inflight_requests metric caught saturation, since continuous batching hid the problem from both TTFT and GPU-utilization signals.
- **2026-07-29** — [ThunderAgent: 2x Faster Agentic Inference for Synthetic Data Generation at Scale](<../inference/optimization/ThunderAgent 2x Faster Agentic Inference for Synthetic Data Generation at Scale.md>) · `optimization` · together
  Together AI's ThunderAgent (ICML 2026 Spotlight) fixes KV cache thrashing in high-concurrency agentic inference by scheduling at the program level instead of per-request: it pauses low-priority agent workflows under memory pressure and resumes them via a global waiting queue, achieving 803 vs 390 tok/s single-node throughput over SGLang and near-linear scaling to 2.4x speedup across 8 H100 nodes.
- **2026-07-26** — [Kimi K3 vs GPT-5.6 Sol on DeepSWE: Cost, Coding, and Routing](<../models/benchmarks/Kimi K3 vs GPT-5.6 Sol on DeepSWE Cost, Coding, and Routing.md>) · `benchmarks` · together
  Analyzes 904 graded DeepSWE rollouts comparing Kimi K3 and GPT-5.6 Sol: Sol leads pass@1 72.7% to 68.5%, but Kimi K3 wins pass@4 (89.4% vs 85.8%) at 64% lower cost ($4.65 vs $8.37 per rollout). With only 0.46 task-level correlation between the two models, a Kimi-first cascade that escalates to Sol on test failure covers 108/113 tasks (~85.6%), beating both single models and a perfect one-shot router.
- **2026-07-16** — [What does 99.9% uptime mean for inference?](<../inference/serving/What does 99.9% uptime mean for inference.md>) · `serving` · together
  Together breaks down what each reliability 'nine' actually requires for GPU inference serving, mapping failure domains (compute ECC errors, NIC/NVLink faults, storage, network, software/routing bugs) to the multi-region and AZ-redundancy architecture needed to survive them.
- **2026-07-15** — [Together AI brings Thinking Machines Lab’s new model Inkling on day 0](<../models/architectures/Together AI brings Thinking Machines Lab’s new model Inkling on day 0.md>) · `architectures` · together
  Details Inkling's architecture (975B/40B active MoE with a shared expert sink jointly normalized against routed experts, a learned query-conditioned relative attention bias instead of RoPE, and 'sconv' short causal convolutions on K/V and sublayer outputs) and Together's FlashAttention-4-based kernel adapted to serve its query-conditioned relative attention efficiently.
- **2026-07-15** — [New in Together GPU Clusters: Reliability and control for production GPU clusters](<../infra-platform/gpu-clusters/New in Together GPU Clusters Reliability and control for production GPU clusters.md>) · `gpu-clusters` · together
  Details operational upgrades to Together GPU Clusters: passive health checks that catch GPUs falling off the PCIe bus, Xid errors, and thermal throttling on live workloads; four automated-but-approved repair actions (reboot/reprovision/failover/remove); and a rebuilt Slurm-on-Kubernetes stack (Slinky fork) targeting crashing daemons and scheduler drift at scale.
- **2026-06-23** — [ParallelKernelBench: Frontier LLMs can't write fast multi-GPU kernels (yet)](<../evals-observability/benchmark-design/ParallelKernelBench Frontier LLMs can't write fast multi-GPU kernels (yet).md>) · `benchmark-design` · together
  Introduces ParallelKernelBench for measuring whether frontier LLMs can write fast multi-GPU kernels.
- **2026-06-22** — [Best practices to accelerate inference for large-scale production workloads](<../inference/optimization/Best practices to accelerate inference for large-scale production workloads.md>) · `optimization` · together
  Best practices for accelerating inference in large-scale production workloads.
- **2026-06-02** — [MiniMax-M3 efficient 1M-token multimodal serving](<../inference/serving/MiniMax-M3 efficient 1M-token multimodal serving.md>) · `serving` · together
  Covers efficient MiniMax-M3 serving for million-token context and multimodal workloads.
- **2026-05-29** — [How Together AI built a fast speech-to-text stack](<../models/multimodal/How Together AI built a fast speech-to-text stack.md>) · `multimodal` · together
  Engineering writeup on building a fast speech-to-text stack.
- **2026-05-19** — [Benchmarking inference at scale: coding agents](<../evals-observability/benchmark-design/Benchmarking inference at scale coding agents.md>) · `benchmark-design` · together
  Benchmarks inference at scale for coding-agent workloads.
- **2026-05-11** — [Serving DeepSeek-V4: why million-token context is an inference systems problem](<../inference/serving/Serving DeepSeek-V4 why million-token context is an inference systems problem.md>) · `serving` · together
  Explains why million-token context serving is primarily an inference-systems problem.
- **2026-05-04** — [Foundational research powering efficient inference at scale](<../inference/optimization/Foundational research powering efficient inference at scale.md>) · `optimization` · together
  Summarizes research lines behind efficient inference at production scale.
- **2026-04-24** — [Accelerate RL rollouts by up to 50% with distribution-aware speculative decoding](<../inference/speculative-decoding/Accelerate RL rollouts by up to 50% with distribution-aware speculative decoding.md>) · `speculative-decoding` · together
  Explains distribution-aware speculative decoding for faster RL rollouts.
- **2026-04-21** — [Capacity without conflict: A guide to multi-tenant GPU cluster design for AI-native teams](<../infra-platform/gpu-clusters/Capacity without conflict A guide to multi-tenant GPU cluster design for AI-native teams.md>) · `gpu-clusters` · together
  Guide to multi-tenant GPU cluster design for avoiding capacity conflicts in AI-native teams.
- **2026-04-15** — [Parcae: Doing more with fewer parameters using stable looped models](<../models/reasoning/Parcae Doing more with fewer parameters using stable looped models.md>) · `reasoning` · together
  Explains stable looped models for doing more with fewer parameters.
- **2026-04-13** — [EinsteinArena: Harnessing the collective intelligence of agents in the wild to advance science](<../agents/multi-agent/EinsteinArena Harnessing the collective intelligence of agents in the wild to advance science.md>) · `multi-agent` · together
  Explains EinsteinArena for using collective agent intelligence to advance scientific tasks.
- **2026-04-03** — [AI for Systems: Using LLMs to Optimize Database Query Execution](<../product-engineering/architecture/AI for Systems Using LLMs to Optimize Database Query Execution.md>) · `architecture` · together
  Explores using LLMs to optimize database query execution as an AI-for-systems pattern.
- **2026-03-17** — [Mamba-3](<../models/reasoning/Mamba-3.md>) · `reasoning` · together
  Describes Mamba-3 and its implications for efficient sequence modeling.
- **2026-03-05** — [FlashAttention-4: Algorithm and Kernel Pipelining Co-Design for Asymmetric Hardware Scaling](<../inference/kernels/FlashAttention-4 Algorithm and Kernel Pipelining Co-Design for Asymmetric Hardware Scaling.md>) · `kernels` · together
  Covers FlashAttention-4 algorithm and kernel co-design for asymmetric hardware scaling.
- **2026-03-04** — [Cache-aware prefill-decode disaggregation for long-context LLM serving](<../inference/serving/Cache-aware prefill-decode disaggregation for long-context LLM serving.md>) · `serving` · together
  Explains cache-aware prefill/decode disaggregation for faster long-context LLM serving.
- **2026-02-25** — [CoderForge-Preview: SOTA open dataset for training efficient coding agents](<../models/fine-tuning/CoderForge-Preview SOTA open dataset for training efficient coding agents.md>) · `fine-tuning` · together
  Together AI releases CoderForge-Preview, 258K test-verified coding-agent trajectories (155K pass/103K fail across 51K tasks, 1,655 repos) generated with Qwen3-Coder-480B via the OpenHands scaffold (bash exec, str_replace_editor, think, finish tools); SFT fine-tuning Qwen-3 32B on the data lifts SWE-Bench Verified to 59.4% pass@1 (78.56% pass@16), #1 among open-data models ≤32B.
- **2026-02-24** — [Optimizing Training Workloads for GPU Clusters](<../infra-platform/gpu-clusters/Optimizing Training Workloads for GPU Clusters.md>) · `gpu-clusters` · together
  Covers optimization patterns for training workloads on GPU clusters.
- **2026-02-23** — [How speech models fail where it matters the most and what to do about it](<../models/multimodal/How speech models fail where it matters the most and what to do about it.md>) · `multimodal` · together
  Analyzes speech model failure modes that matter for production applications.
- **2026-02-19** — [Consistency diffusion language models: Up to 14x faster inference without sacrificing quality](<../inference/optimization/Consistency diffusion language models Up to 14x faster inference without sacrificing quality.md>) · `optimization` · together
  Explains consistency diffusion language models for faster inference without large quality loss.
- **2026-02-06** — [What do LLMs think when you don't tell them what to think about?](<../evals-observability/evaluation/What do LLMs think when you don't tell them what to think about.md>) · `evaluation` · together
  Investigates what LLMs do under underspecified prompting and how that affects evaluation.
- **2026-02-02** — [Fine-tuning open LLM judges to outperform GPT-5.2](<../models/reinforcement-learning/Fine-tuning open LLM judges to outperform GPT-5.2.md>) · `reinforcement-learning` · together
  Explains fine-tuning open LLM judges to outperform a frontier judge model.
- **2026-01-26** — [DSGym: A holistic framework for evaluating and training data science agents](<../evals-observability/benchmark-design/DSGym A holistic framework for evaluating and training data science agents.md>) · `benchmark-design` · together
  Introduces DSGym for evaluating and training data science agents.
- **2026-01-22** — [Optimizing inference speed and costs: Lessons learned from large-scale deployments](<../inference/optimization/Optimizing inference speed and costs Lessons learned from large-scale deployments.md>) · `optimization` · together
  Lessons from optimizing inference speed and cost in large-scale deployments.
- **2026-01-12** — [Inside multi-node training: How to scale model training across GPU clusters](<../infra-platform/gpu-clusters/Inside multi-node training How to scale model training across GPU clusters.md>) · `gpu-clusters` · together
  Explains multi-node model training across GPU clusters and the coordination issues that appear at scale.
- **2025-11-04** — [How to evaluate and benchmark Large Language Models (LLMs)](<../evals-observability/benchmark-design/How to evaluate and benchmark Large Language Models (LLMs).md>) · `benchmark-design` · together
  Guide to evaluating and benchmarking LLMs for production model selection.
- **2025-10-22** — [Large Reasoning Models Fail to Follow Instructions During Reasoning: A Benchmark Study](<../evals-observability/benchmark-design/Large Reasoning Models Fail to Follow Instructions During Reasoning A Benchmark Study.md>) · `benchmark-design` · together
  Benchmark study showing instruction-following failures during reasoning.
- **2025-10-10** — [ATLAS runtime-learning accelerators for LLM inference](<../inference/speculative-decoding/ATLAS runtime-learning accelerators for LLM inference.md>) · `speculative-decoding` · together
  Introduces ATLAS, a runtime-learning accelerator for improving LLM inference.
- **2025-08-21** — [AI agents for efficient LLM inference engineering](<../agents/tool-use/AI agents for efficient LLM inference engineering.md>) · `tool-use` · together
  Case study of using AI agents to automate engineering tasks while developing efficient inference systems.
- **2025-08-15** — [Fine-tuning small open-source LLMs for specialized tasks](<../models/fine-tuning/Fine-tuning small open-source LLMs for specialized tasks.md>) · `fine-tuning` · together
  Case study fine-tuning small open-source LLMs to beat larger closed models on specialized tasks.
- **2025-07-02** — [DeepSWE coding agent trained with scaled RL](<../agents/tool-use/DeepSWE coding agent trained with scaled RL.md>) · `tool-use` · together
  Explains DeepSWE, an open-source coding agent trained by scaling reinforcement learning.
- **2025-06-12** — [From Zero to One: Building An Autonomous and Open Data Scientist Agent from Scratch](<../agents/planning/From Zero to One Building An Autonomous and Open Data Scientist Agent from Scratch.md>) · `planning` · together
  Walkthrough of building an autonomous open data-scientist agent from scratch.
- **2025-06-05** — [Model-Preserving Adaptive Rounding with YAQA](<../inference/quantization/Model-Preserving Adaptive Rounding with YAQA.md>) · `quantization` · together
  Explains YAQA, a model-preserving adaptive rounding approach for quantization.
- **2025-05-28** — [Mixture-of-Agents Alignment for post-training](<../models/fine-tuning/Mixture-of-Agents Alignment for post-training.md>) · `fine-tuning` · together
  Explains Mixture-of-Agents Alignment for improving post-training with collective model intelligence.
- **2025-05-12** — [Boosting DeepSeek-R1 speed with customized speculative decoding](<../inference/speculative-decoding/Boosting DeepSeek-R1 speed with customized speculative decoding.md>) · `speculative-decoding` · together
  Shows customized speculative decoding for accelerating DeepSeek-R1 serving.
- **2025-04-21** — [Chipmunk: Training-Free Acceleration of Diffusion Transformers with Dynamic Column-Sparse Deltas](<../inference/kernels/Chipmunk Training-Free Acceleration of Diffusion Transformers with Dynamic Column-Sparse Deltas.md>) · `kernels` · together
  Describes Chipmunk, a training-free acceleration method for diffusion transformers.
- **2025-04-17** — [Continued Fine-tuning of LLMs: A Technical Deep Dive](<../models/fine-tuning/Continued Fine-tuning of LLMs A Technical Deep Dive.md>) · `fine-tuning` · together
  Technical deep dive into continued fine-tuning of LLMs.
- **2025-04-17** — [Direct Preference Optimization: A Technical Deep Dive](<../models/reinforcement-learning/Direct Preference Optimization A Technical Deep Dive.md>) · `reinforcement-learning` · together
  Technical deep dive into Direct Preference Optimization for aligning language models.
- **2025-04-16** — [Open Deep Research](<../agents/tool-use/Open Deep Research.md>) · `tool-use` · together
  Describes an open deep research system combining retrieval, planning, and tool use.
- **2025-04-08** — [DeepCoder: A Fully Open-Source 14B Coder at O3-mini Level](<../agents/tool-use/DeepCoder A Fully Open-Source 14B Coder at O3-mini Level.md>) · `tool-use` · together
  Describes DeepCoder, an open-source coding model trained for O3-mini-level coding performance.
- **2025-03-15** — [ThunderKittens Now Optimized for NVIDIA Blackwell GPUs](<../inference/hardware/ThunderKittens Now Optimized for NVIDIA Blackwell GPUs.md>) · `hardware` · together
  Describes ThunderKittens optimizations for NVIDIA Blackwell GPUs.
- **2025-02-25** — [Minions: embracing small LMs, shifting compute on-device, and cutting cloud costs in the process](<../models/reasoning/Minions embracing small LMs, shifting compute on-device, and cutting cloud costs in the process.md>) · `reasoning` · together
  Explores using small language models and on-device compute to reduce cloud inference costs.
- **2024-11-25** — [Fine-Tuning LLMs for Multi-Turn Conversations: A Technical Deep Dive](<../models/fine-tuning/Fine-Tuning LLMs for Multi-Turn Conversations A Technical Deep Dive.md>) · `fine-tuning` · together
  Technical deep dive into fine-tuning LLMs for multi-turn conversations.
- **2024-11-25** — [Long Context Fine-Tuning: A Technical Deep Dive](<../models/fine-tuning/Long Context Fine-Tuning A Technical Deep Dive.md>) · `fine-tuning` · together
  Technical deep dive into long-context fine-tuning.
- **2024-10-30** — [Even Better, Even Faster Quantized LLMs with QTIP](<../inference/quantization/Even Better, Even Faster Quantized LLMs with QTIP.md>) · `quantization` · together
  Explains QTIP quantization for faster LLM inference with improved quality preservation.
- **2024-10-14** — [Linearizing LLMs with LoLCATs](<../models/reasoning/Linearizing LLMs with LoLCATs.md>) · `reasoning` · together
  Explains LoLCATs for linearizing LLM attention while preserving useful behavior.
- **2024-10-08** — [Multimodal Document RAG with Llama 3.2 Vision and ColQwen2](<../rag-retrieval/pipelines/Multimodal Document RAG with Llama 3.2 Vision and ColQwen2.md>) · `pipelines` · together
  Builds a multimodal document RAG pipeline with Llama 3.2 Vision and ColQwen2.
- **2024-09-09** — [The Mamba in the Llama: Distilling and Accelerating Hybrid Models](<../models/fine-tuning/The Mamba in the Llama Distilling and Accelerating Hybrid Models.md>) · `fine-tuning` · together
  Explains distilling and accelerating hybrid Mamba/Transformer models.
- **2024-09-05** — [Speculative decoding for high-throughput long-context inference](<../inference/speculative-decoding/Speculative decoding for high-throughput long-context inference.md>) · `speculative-decoding` · together
  Explains speculative decoding for high-throughput long-context inference.
- **2024-08-28** — [TEAL: Training-Free Activation Sparsity in Large Language Models](<../inference/optimization/TEAL Training-Free Activation Sparsity in Large Language Models.md>) · `optimization` · together
  Explains TEAL, a training-free activation sparsity method for large language models.
- **2024-08-13** — [A practitioner's guide to testing and running large GPU clusters for training generative AI models](<../infra-platform/gpu-clusters/A practitioner's guide to testing and running large GPU clusters for training generative AI models.md>) · `gpu-clusters` · together
  Practical guide to testing and operating large GPU clusters for generative model training.
- **2024-07-31** — [Llama 3.1: Same model, different results. The impact of a percentage point.](<../evals-observability/benchmark-design/Llama 3.1 Same model, different results. The impact of a percentage point.md>) · `benchmark-design` · together
  Explains how small quality differences and deployment choices affect Llama 3.1 results.
- **2024-07-12** — [Fine-tuning Llama-3 toward GPT-4 performance at lower cost](<../models/fine-tuning/Fine-tuning Llama-3 toward GPT-4 performance at lower cost.md>) · `fine-tuning` · together
  Shows fine-tuning Llama 3 toward GPT-4-like task performance at lower cost.
- **2024-07-11** — [FlashAttention-3: Fast and Accurate Attention with Asynchrony and Low-precision](<../inference/kernels/FlashAttention-3 Fast and Accurate Attention with Asynchrony and Low-precision.md>) · `kernels` · together
  Explains FlashAttention-3 and its asynchronous low-precision attention optimizations.
- **2024-06-24** — [Building a personalized code assistant with open-source LLMs using RAG Fine-tuning](<../rag-retrieval/pipelines/Building a personalized code assistant with open-source LLMs using RAG Fine-tuning.md>) · `pipelines` · together
  Builds a personalized code assistant using RAG fine-tuning with open-source LLMs.
- **2024-06-18** — [SpecExec: Massively Parallel Speculative Decoding for Interactive LLM Inference on Consumer Devices](<../inference/speculative-decoding/SpecExec Massively Parallel Speculative Decoding for Interactive LLM Inference on Consumer Devices.md>) · `speculative-decoding` · together
  Introduces SpecExec for massively parallel speculative decoding on consumer devices.
- **2024-06-11** — [Together MoA collective intelligence of open-source models](<../agents/multi-agent/Together MoA collective intelligence of open-source models.md>) · `multi-agent` · together
  Explains Mixture-of-Agents for improving model outputs through collective open-source model reasoning.
- **2024-06-06** — [Dragonfly: A large vision-language model with multi-resolution zoom](<../models/multimodal/Dragonfly A large vision-language model with multi-resolution zoom.md>) · `multimodal` · together
  Introduces Dragonfly, a vision-language model with multi-resolution zoom.
- **2024-05-01** — [FAQ: Building LLMs with RedPajama-v2, a 30 trillion token web dataset](<../models/fine-tuning/FAQ Building LLMs with RedPajama-v2, a 30 trillion token web dataset.md>) · `fine-tuning` · together
  FAQ-style technical explanation of building LLMs with the RedPajama-v2 dataset.
- **2024-03-04** — [BASED: Simple linear attention language models balance the recall-throughput tradeoff](<../models/reasoning/BASED Simple linear attention language models balance the recall-throughput tradeoff.md>) · `reasoning` · together
  Explains BASED linear-attention language models and the recall-throughput tradeoff.
- **2024-02-27** — [Evo: Long-context modeling from molecular to genome scale](<../models/reasoning/Evo Long-context modeling from molecular to genome scale.md>) · `reasoning` · together
  Explains Evo and long-context modeling from molecular to genome-scale sequences.
- **2024-02-20** — [BitDelta: Your Fine-Tune May Only Be Worth One Bit](<../models/fine-tuning/BitDelta Your Fine-Tune May Only Be Worth One Bit.md>) · `fine-tuning` · together
  Explains BitDelta and how small weight deltas can represent fine-tuned model changes.
- **2024-01-31** — [Function calling and JSON mode](<../prompt-engineering/structured-output/Function calling and JSON mode.md>) · `structured-output` · together
  Explains function calling and JSON mode for structured LLM application outputs.
- **2024-01-11** — [Long context retrieval models with Monarch Mixer](<../rag-retrieval/search/Long context retrieval models with Monarch Mixer.md>) · `search` · together
  Explains long-context retrieval models using Monarch Mixer.
- **2023-12-08** — [StripedHyena-7B and efficient architectures beyond Transformers](<../models/reasoning/StripedHyena-7B and efficient architectures beyond Transformers.md>) · `reasoning` · together
  Introduces StripedHyena-7B and efficient architectures beyond Transformers.
- **2023-11-13** — [FlashFFTConv: Efficient Convolutions for Long Sequences with Tensor Cores](<../inference/kernels/FlashFFTConv Efficient Convolutions for Long Sequences with Tensor Cores.md>) · `kernels` · together
  Explains FlashFFTConv for efficient long-sequence convolutions on tensor cores.
- **2023-10-30** — [RedPajama-Data-v2: An open dataset with 30 trillion tokens for training large language models](<../models/fine-tuning/RedPajama-Data-v2 An open dataset with 30 trillion tokens for training large language models.md>) · `fine-tuning` · together
  Introduces RedPajama-Data-v2, a large web dataset for training language models.
- **2023-10-12** — [Flash-Decoding for long-context inference](<../inference/kernels/Flash-Decoding for long-context inference.md>) · `kernels` · together
  Introduces Flash-Decoding for efficient long-context inference.
- **2023-09-11** — [Medusa: Simple framework for accelerating LLM generation with multiple decoding heads](<../inference/speculative-decoding/Medusa Simple framework for accelerating LLM generation with multiple decoding heads.md>) · `speculative-decoding` · together
  Introduces Medusa, a multi-decoding-head framework for accelerating LLM generation.
- **2023-07-25** — [Monarch Mixer: A new model architecture for increased efficiency](<../models/reasoning/Monarch Mixer A new model architecture for increased efficiency.md>) · `reasoning` · together
  Introduces Monarch Mixer as an efficient model architecture.
- **2023-07-17** — [FlashAttention-2 for faster training and inference](<../inference/kernels/FlashAttention-2 for faster training and inference.md>) · `kernels` · together
  Introduces FlashAttention-2 and its impact on training and inference speed.
- **2023-01-23** — [FlashConv: speeding up state space models](<../models/reasoning/FlashConv speeding up state space models.md>) · `reasoning` · together
  Explains FlashConv and efficient state-space model execution.
- **2022-12-05** — [Overcoming communication bottlenecks for decentralized training, part 2](<../infra-platform/gpu-clusters/Overcoming communication bottlenecks for decentralized training, part 2.md>) · `gpu-clusters` · together
  Continues the decentralized training discussion with techniques for communication-efficient optimization.
- **2022-11-30** — [Overcoming communication bottlenecks for decentralized training, part 1](<../infra-platform/gpu-clusters/Overcoming communication bottlenecks for decentralized training, part 1.md>) · `gpu-clusters` · together
  Explains communication bottlenecks in decentralized foundation-model training.
- **2022-11-17** — [HELM: benchmarking large language models on the Together Research Computer](<../models/benchmarks/HELM benchmarking large language models on the Together Research Computer.md>) · `benchmarks` · together
  Describes HELM benchmarking on the Together Research Computer.
