---
title: Reprogramming kernels for Rubin
kind: blog
topic: inference
subtopic: kernels
secondary_topics:
- infra-platform/gpu-clusters
summary: 'Modal''s kernel engineers build a roofline model for NVIDIA''s Rubin GPUs
  (Vera Rubin vs. Blackwell Ultra: ~2.3x NVFP4 tensor-core bandwidth, ~2.4x HBM bandwidth,
  similar FLOPs/byte ridge point) and detail the kernel-level work behind their SGLang-served
  Kimi K3.1 Pro deployment, measured in tokens per megawatt at p90 interactivity.'
triage: null
skip_reason: null
source: modal
url: https://modal.com/blog/reprogramming-rubin
author: Arya Tschand; Will Hu; Charles Frye
published: '2026-12-08'
fetched: '2026-12-09T06:08:42Z'
classifier: claude
taxonomy_rev: 2
words: 3964
content_sha256: 65b76dc5923cb58477162ca611b2ad5f4c0a8c2c64829ffa3c87080b6a533346
---

# Reprogramming kernels for Rubin

NVIDIA’s new Rubin GPUs promise world-beating performance for memory- and compute-intensive AI workloads and better performance per dollar than all GPU generations preceding them. At Modal, we’ve been working with these GPUs extensively, including to optimize the end-to-end performance of frontier, trillion-parameter open-weights models like [Kimi K3.1 Pro](https://modal.com/library/moonshot/kimi-k3-1-pro), as depicted below.

![Our optimized Vera Rubin deployment of Kimi K3.1 Pro, developed together with SGLang, achieves superior results vis-à-vis a tuned Grace Blackwell deployment. Measured in tokens per megawatt across p90 interactivities.](https://modal-cdn.com/marketing/images/blog/reprogramming-rubin-vr-gb-pareto-f8319230add138ac220283230716e8761e1ed8d6f6b68ae8be72f0970fa2ee56.webp) 

In this blog, we’re sharing what we learned from this work.

We’ve previously talked about our general approach to [high-interactivity coding agent serving](https://modal.com/blog/trillion-tokens-trillion-parameters) and done deep dives into [our work on state-of-the-art speculative decoding techniques](https://modal.com/blog/spec-is-all-u-need) and [on the FlashAttention-4 kernel](https://modal.com/blog/flash-attention-4-faster). The focus here is on the internals of Rubin chips that are relevant to kernel engineers, preceded by a quick summary that's of more general interest.

## Executive summary

With new hardware, we start with two things: understanding any new affordances and building a [roofline model](https://modal.com/gpu-glossary/perf/roofline-model) that establishes [peak rate](https://modal.com/gpu-glossary/perf/peak-rate) for different ratios of arithmetic and memory throughput when using those affordances.

There’s not much by way of new affordances in Rubin. Previous generations introduced new data types (e.g. [FP4](https://modal.com/llm-almanac/block-quants/nvidia-fp4) in Blackwell, [FP8](https://modal.com/llm-almanac/block-quants/mx-fp8-e4m3) in Hopper) or new hardware units (e.g. the [TMA](https://modal.com/gpu-glossary/device-hardware/tensor-memory-accelerator) in Hopper), but Rubin does neither.

By raw specs, [Vera Rubin](https://dam-cdn.nvd.orangelogic.com/AssetLink/56p68o47y6f1yucpubl0ump1c0aif422.pdf) has about 2.3x the dense [NVFP4](https://modal.com/llm-almanac/block-quants) [Tensor Core](https://modal.com/gpu-glossary/device-hardware/tensor-core) [arithmetic bandwidth](https://modal.com/gpu-glossary/perf/arithmetic-bandwidth) and 2.4x the [HBM](https://modal.com/gpu-glossary/device-hardware/gpu-ram)-to-[SM](https://modal.com/gpu-glossary/device-hardware/streaming-multiprocessor) [memory bandwidth](https://modal.com/gpu-glossary/perf/memory-bandwidth) of [Blackwell Ultra](https://resources.nvidia.com/en-us-blackwell-architecture/blackwell-ultra-datasheet). We take the ratio of these two bandwidths to determine the [ridge point](https://modal.com/gpu-glossary/perf/roofline-model) [arithmetic intensity](https://modal.com/gpu-glossary/perf/arithmetic-intensity) of the hardware—the number of arithmetic operations we should perform per byte loaded to ensure our compute pipes aren’t underloaded, waiting on data from memory. This ratio is roughly unchanged, at \~1k FLOPs/byte for FP4 Tensor Core operations.

Digging one level deeper and considering energy efficiency, we similarly see minimal changes. Rubin systems have \~2.1x higher draw at TDP, for a respectable (but not earth-shattering) \~10% improvement in operations per Joule.

So to first order, Rubin systems are “Blackwell, but bigger and faster.” This is a relief to kernel engineers who had to rewrite all of their kernels to achieve [high utilization](https://modal.com/blog/gpu-utilization-guide) on Hopper, then again on Blackwell.

But that doesn’t make Rubin a simple drop-in replacement, and it doesn’t mean kernel engineers can sit on their laurels. When you chase the [speed of light](https://modal.com/gpu-glossary/perf/peak-rate), the devil is in the details.

Two important details we found: organizing memory operations for die locality matters more now and there are additional tools for synchronization in “megakernels.”

### Die locality matters more on Rubin, even for compute-bound kernels.

The bandwidth of memory operations is usually defined between different stores that sit at different levels of the [memory hierarchy](https://modal.com/gpu-glossary/device-software/memory-hierarchy). For instance, we are usually concerned with the bandwidth out of the [global memory](https://modal.com/gpu-glossary/device-software/global-memory) in RAM and into the [shared memory](https://modal.com/gpu-glossary/device-software/shared-memory) or [registers](https://modal.com/gpu-glossary/device-software/registers) in the [Streaming Multiprocessors](https://modal.com/gpu-glossary/device-hardware/streaming-multiprocessor) (SMs).

But starting with Blackwell, a single “GPU” actually comprises two separate compute dies (Die 0 and Die 1) in a single package. Each die is furthermore physically closer to and more tightly integrated with one of two sets of HBM stacks—the “die-local” memory.

![](https://modal-cdn.com/marketing/images/reprogramming-rubin-chip-layout-0f3a4c7dac284662c6430d04d19660ab2a9127b1f8c21102eef8b265534e0659.webp) 

A memory load from an SM in Die 1 that reads from a bank in the HBM for Die 0 will experience higher latency and cross through a pipe with lower bandwidth (the inter-die link or “stitch”). This is a form of non-uniform memory access (NUMA), familiar foe of the performance engineer.

It’s immediately obvious that this is important for [memory-bound](https://modal.com/gpu-glossary/perf/memory-bound) kernels, as are typical in the decode phase of LLM inference, where gigabytes of weights must be loaded every few milliseconds and used to perform only a small number of operations each. This is worse on Rubin than on Blackwell, because the ratio of the throughputs for die-local and non-local operations increased.

It is not obvious that this should impact [compute-bound](https://modal.com/gpu-glossary/perf/compute-bound) kernels, as are typical in the prefill phase of LLM inference. These kernels are in principle limited only by the rate at which arithmetic operations complete, not memory operations. We found that the increased energy demand of non-die-local memory operations cut into the power available for compute operations, slowing them down by slowing the clock.

In the deep dive below, we’ll go into greater detail and show results for using die-locality-aware kernels in Kimi K3.1 Pro.

### Rubin offers TMA data validity reporting for latency reduction in megakernels.

GPUs complete work items submitted to them by the host CPU. Work items with dependencies are serialized. This is an elegant model, but there are two major potential issues: the GPU could [sit waiting for the host to submit work](https://modal.com/blog/reprogramming-rubin) or the GPU could be underutilized at the beginnings and ends of work items (”wave effects”). These both become less important when the work items are large (millisecond-scale or larger).

The decode phase of LLM inference has a time budget of only a few milliseconds and is naïvely architected as a sequence of many small work items with strict serial dependencies, which can cause both problems (first diagram in the figure below). [CUDA Graphs](https://modal.com/gpu-glossary/host-software/cuda-graph) turn a sequence of work item submissions into the submission of a single DAG, resolving the issue of host overhead (second diagram). But within a graph, we still have to wait for each kernel to complete to start the next. We would prefer to overlap work from separate kernels (third diagram) so that we can [make use of the entire GPU at all times](https://modal.com/blog/gpu-utilization-guide).

![](https://modal-cdn.com/marketing/images/blog/reprogramming-rubin-kernel-sync-1564c8541f90035f13c9b1a2930094bc48f42bbdae6d1543a53bc667a14350c7.webp) 

Hence “megakernels”: software that organizes a large number of operations that would traditionally sit in independent kernels into a single unit so that independent work can be more effectively overlapped. Considered broadly, this includes everything from large fused kernels and [on-GPU interpreters](https://hazyresearch.stanford.edu/blog/2025-05-27-no-bubbles) to plain old [Programmatic Dependent Launch](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/programmatic-dependent-launch.html). Megakernels are increasingly popular in high-performance GPU computing.

The dependencies are generally in [global memory](https://modal.com/gpu-glossary/device-software/global-memory)/HBM, but operations occur in [shared memory](https://modal.com/gpu-glossary/device-software/shared-memory) (SMEM). Kernels must communicate with each other through global memory, but even in fused megakernels, operations typically depend on each other through global memory because SMEM is too small. Access to these must be coordinated, typically with a producer/consumer pattern, as [we described for the FlashAttention-4 kernel](https://modal.com/blog/reverse-engineer-flash-attention-4).

The [Tensor Memory Accelerator](https://modal.com/gpu-glossary/device-hardware/tensor-memory-accelerator) (TMA) in Rubin GPUs can communicate whether the memory it loaded is invalid, filled with junk sentinel values, or not. This is known as *TMA data validity reporting*, and it works via a flag in a new SMEM barrier type. Relative to software-based approaches, these hardware-supported "checked copies" avoid an extra trip between registers and SMEM in producer/consumer handoffs—on the order of 50 ns for an operation that takes about 250 ns.

![](https://modal-cdn.com/marketing/images/blog/reprogramming-rubin-handoff-cost-1b65fd455cdb08f3335577a2b47fbc78ab84b70af9e39bb402426c27639c99de.webp) 

In the deep dive below, we’ll go into greater detail and show results for using TMA data validity reporting in the MoE layers of Kimi K3.1 Pro.

## Die-local reads increase throughput and decrease power draw on Rubin.

On Rubin and on Blackwell, each die has a “local” set of HBM stacks. The local stacks offer higher bandwidth. In particular, operations on the non-local stack cross a lower-bandwidth, higher-energy-cost inter-die link.

By default, `cudaMalloc` interleaves memory across the two dies, so about half of memory traffic goes over the link. We cut memory traffic via [localization](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/locality-domains.html), organizing our kernel and our data such that the memory a given SM needs is in the HBM associated with that SM’s die.

We localized four Kimi K3.1 Pro kernels, the attention prefill kernel and three kernels from the decode step, and measured performance and energy per call against the stock SGLang kernel ([SGLang main at 4469f9f](https://github.com/sgl-project/sglang/commit/4469f9f) with FlashInfer 0.7.4 and DeepGEMM 0.2.8). We also ablated just our localization changes (red curves below). Sweeping across configs, localization gives both strong performance and energy wins over default memory allocation.

![Localized kernels, per call metrics vs stock: time (top) and energy (bottom).](https://modal-cdn.com/marketing/images/blog/reprogramming-rubin-kernel-sweeps-09b2874dd2a7fcfc13a1d2f844a3c82dc83ac74a5322164f3e380341fa45b87d.webp) 

### Why Rubin is so sensitive to die-locality

There is always more complexity in the physical hardware than in the simplified models we use to reason about its behavior, especially for performance—for instance, sub-die structure in Hopper and earlier GPUs that presaged multi-die architectures. So why care about this detail in particular?

Jut based off of a basic “feeds-and-speeds” analysis, the relative importance of this difference increased in the Rubin generation. For instance, local reads increased in bandwidth by a factor of 2.4, but non-local reads increased in bandwidth by only a factor of 1.5. A local read in Rubin is over twice as fast, in throughput terms, as a non-local read, up from \~50% faster.

|  | Blackwell (B300) | Rubin (VR200) | Rubin / Blackwell | 
|---|---|---|---|
| Memory read rate from local HBM (TB/s) | 3.6 | 8.6 | 2.4x | 
| Memory read rate from non-local HBM (TB/s) | 2.4 | 3.6 | 1.5x | 

To understand the importance of die locality in more detail, we measured performance on both a VR200 and a B300 with varying fractions of localized data.

![](https://modal-cdn.com/marketing/images/blog/reprogramming-rubin-microbenchmarks-71f7fdd821255388e61c9bf8d9ca2c79a75263c272a9a7195cd5e554168fdbfd.webp) 

**Memory-bound kernel.** While most of the traffic stays local, the kernel gets the full 17 TB/s memory bandwidth. Once about 40% of the data is remote, performance drops precipitously. With half of the data remote, throughput falls to about 80% of the localized rate.

**Compute-bound kernel.** Sustained throughput drops about 6% at 50% non-die-local data on the VR200, against about 3% on the B300. Throughput and clock fall together (to within 0.5% across the sweep), indicating that the loss comes from a lower clock, not from memory stalls. Clock speeds are reduced to control power in and heat out, so we conclude that the increased energy cost of crossing the link is the root cause.

**The energy cost of crossing the link.** From these microbenchmarks we can calculate that energy cost. We pace a reader at a fixed 4 TB/s and move its data from the local die to the other one, which raises board power by about 200 W. 200 W to deliver \~32 trillion bits per second comes out to \~6 pJ per bit.

### How we localized the kernels

Localizing a kernel takes two changes.

1. **Split the data between the dies.** Weights, state, and caches are allocated so that each half sits in one die's HBM.
2. **Schedule work by die.** Each thread block reads which die it is running on and reads data from that die's HBM.

![Throughput of a memory-bound and a compute-bound kernel as more of their data sits on the other die, on a VR200 and a B300 (left, middle), and energy saved by our localized kernels against the data they keep off the link (right).](https://modal-cdn.com/marketing/images/blog/reprogramming-rubin-localization-05e38561c8753b9984236a2d8ec5c92cf6b6443a59d2ca3b6c8ee7cb21f52099.webp) 

#### **Example: Localizing routed MoE**

The MoE is 40% of the K3.1 decode step, and nearly all of that time is spent streaming expert weights, which makes it the most important memory-bound kernel in the model. In a localized kernel, each expert's weights are split so that half live on each die, and when tokens are routed to an expert, the SMs on each die compute the half stored in that die's HBM. The only traffic left on the link is the small per-token activations, which thread blocks on both dies read ([DeepGEMM#166](https://github.com/sgl-project/DeepGEMM/pull/166), [sglang#52972](https://github.com/sgl-project/sglang/pull/52972)).

We measured about 20% headroom from unlocalized weights in stock MoE kernels, which we addressed by improving upon the DeepGEMM MoE kernel and path. Localizing the weights alone made the kernel faster than stock and gave all of the energy savings at larger batch sizes (e.g 64 tokens per call). But at small batch sizes it was still slower than stock because of a [fixed cost](https://modal.com/gpu-glossary/perf/overhead) in every call. We made two more changes to cut that fixed cost.

- **Removing overhead.** We took about 9 µs of fixed cost out of every call by removing setup and hand-off work between the routing step and the expert GEMMs.
- **Fixing the scheduler.** Every task was doing two dependency checks on the load path before it could start streaming weights, even when nothing was pending. Moving those checks off the load path saved another 3 µs per call.

#### **Example: Localizing attention prefill**

69 of K3.1's 93 layers use KDA attention. During prefill, prompts are split into work items and mapped onto [thread blocks](https://modal.com/gpu-glossary/device-software/thread-block). We ensure all data for an items sits on one die and have every thread block claim an item local to it, roughly as below (based on [flashinfer#10071](https://github.com/flashinfer-ai/flashinfer/pull/10071)).

```
# In thread 0 of every block: find the die this block landed on,
# then claim a work item for that die.
# Get id-entifier for Streaming Multiprocessor.
smid = cute.arch.smid()
# Determine which die the SM is on.
on_die1 = (DIE1_SM_MASK[smid >> 5] >> (smid & 31)) & 1
# One 64-bit counter: the low half counts die 0's claims, the high half die 1's.
step = (1 << 32) if on_die1 else 1
before = cute.arch.atomic_add(die_claim.iterator, step)
# Die 0 takes items from the front of the grid, die 1 from the back.
item = (items - 1 - (before >> 32)) if on_die1 else (before & 0xFFFFFFFF)
```
### End-to-end perf and upstreaming

We ran Kimi K3.1 Pro at TP8 on 8 VR200s with [speculative decoding](https://modal.com/blog/spec-is-all-u-need), where a small draft model proposes several tokens per request and the full model checks them all in one forward pass. This forward pass is called the “verify step”. With our localized MoE kernel turned on, the verify step was 4% to 5% faster and used 2% to 4% less energy when it checked 80 to 160 tokens at once. Below 80 tokens SGLang sticks with the stock MoE kernel.

With default memory allocation, about half of a stock kernel's memory traffic crosses the die-to-die link. Our localized kernels send under 5%. Our MoE kernel reads memory at 15.2 TB/s, up from 12.5 TB/s.

**Upstreaming.** DeepGEMM [already had](https://github.com/deepseek-ai/DeepGEMM/pull/462) an MoE kernel that can read die-local weights, and SGLang first used it for Mega MoE in [sglang#47976](https://github.com/sgl-project/sglang/pull/47976). Most of our work went into making that kernel faster than the stock one for K3.1 and into using it in SGLang's verify step.

In DeepGEMM [we added](https://github.com/sgl-project/DeepGEMM/pull/166) a fast path for one GPU's share of K3.1's experts, with each expert's weights split between the two dies. The routing step now passes the expert choices to the kernel in a packed form, which saves one kernel launch per call. Compared with the stock MoE kernel (FlashInfer's `trtllm-gen`), the new path takes up to 24% less time and up to 20% less energy without changing outputs. In SGLang [we added](https://github.com/sgl-project/sglang/pull/52972) an opt-in setting that places the expert weights per die and runs this kernel in the verify step.

We localized two other inference kernels for K3.1 and saw strong performance and energy wins. K3.1's sparse attention runs selects tokens via an index scan (DeepGEMM's paged MQA-logits kernel). We split the scan's KV cache between the dies and had each die's SMs scan their own half first ([DeepGEMM#167](https://github.com/sgl-project/DeepGEMM/pull/167)). That takes up to 11% less time and up to 12% less energy, but only for large batches of long requests (in our runs, 16 or more requests of 64K to 512K tokens). We also localize the attention prefill kernel ([flashinfer#10071](https://github.com/flashinfer-ai/flashinfer/pull/10071)), which takes only \~2% less time but cuts energy by up to 14%.

## Hardware-checked copies cut latency in Rubin kernels.

At low concurrencies, a decode step is naturally a chain of small, dependent kernels. Traditionally, a consumer waits for all of the producer's thread blocks to complete before execution, even if some of the consumer's thread blocks could have started sooner. The latencies of each hand-off add up to a considerable cost.

Megakernels generally solve for this via sentinel-based synchronization. The producer's output buffer is pre-filled with invalid “sentinel” data, and each consumer thread block polls memory in software until the sentinel marker is gone and the data is ready. As a result, consumer thread blocks can begin execution as soon as the producer thread blocks they depend on finish writing their output. This requires two hops: HBM → registers → shared memory.

Rubin introduces what NVIDIA calls [fine-grained synchronization](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/fine-grained-synchronization.html), implemented by TMA data validity reporting: the copy from HBM into shared memory itself reports whether the data it read was valid. We call such a copy a *checked copy*. This path is a single hop, HBM → shared memory.

![](https://modal-cdn.com/marketing/images/blog/reprogramming-rubin-checked-copy-b8f9675a37236eabaf48249e8afaad4e4648776cdcdfbab9e4f7297497c350ea.webp) 

We find that on the routed-experts path we tested, a checked copy can replace the software sentinel without changing outputs. The hand-off for a ready tile went from 0.29 µs to 0.22 µs. Note that at these small timescales, precise measurement is tricky! Device timestamps give you only 32 ns granularity.

![](https://modal-cdn.com/marketing/images/blog/reprogramming-rubin-handoff-cost-1b65fd455cdb08f3335577a2b47fbc78ab84b70af9e39bb402426c27639c99de.webp) 

Checked copies are useful when they actually allow you to skip data movement. That is, they apply only where the tile will be consumed directly from shared memory, e.g. if passed directly as an operand to a Tensor Core instruction. If the tile must be dequantized or otherwise processed before going into the Tensor Cores, performance will likely be better with a software sentinel copy that goes directly into the registers where that processing can occur.

We examine the semantics and implementation of sentinel-based fine-grained synchronization in the following section.

### Producer-consumer synchronization with sentinels

We use the routed-experts kernel of NVIDIA's Kimi K3.1 megakernel as our running example. A single launch computes both expert GEMMs: each thread block runs stages of the first layer (FC1) and then the second (FC2). FC2 reads results of FC1 that other thread blocks wrote to HBM.

**Software sentinel.** FC1 writes each expert's result to HBM as a 3,072-byte FP8 tensor with 128 scale bytes, armed with `0xFF` ([an FP8 NaN](https://modal.com/llm-almanac/quant-formats/e4::0xff)). A loader warp in the FC2 block takes it in two hops (cf. [`poll_hidden` in the Blackwell version of the kernel](https://github.com/sgl-project/sgl-nvidia-mega/blob/5b85682705f697060acabced2553e02fcc671faf/sgl_nvidia_mega/kimi_k31/sm103/k3/moe/experts.py#L736-L771)).

To effect the transfer, the loader warp loads the tile into registers, checks byte values in parallel threads, then runs a consensus/`__any` [vote](https://forums.developer.nvidia.com/t/can-anybody-explain-warp-vote-functions/7208/2) to determine whether any bytes are equal to the sentinel value. The loop repeats if so. If not, the loader warp stores the tile into shared memory and releases the consumer warp.

**TMA data validity reporting.** A checked copy handoff has four steps:

1. **Arm.** As with a software sentinel, the producer's output buffer is filled with the marker before the producer runs.
2. **Copy.** A loader thread in the consumer issues one bulk copy of its tile from HBM into shared memory. The copy names the marker to test for and a [barrier](https://docs.nvidia.com/cuda/parallel-thread-execution/index.html#parallel-synchronization-and-communication-instructions-mbarrier) in shared memory.
3. **Report.** The copy lands whether or not the tile is ready. When it lands, the barrier's *primary* phase completes and tells the loader whether any tested byte held the marker ([barrier layout and phases](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/fine-grained-synchronization.html#barrier-layout-and-phases)).
4. **Retry or release.** If a marker was seen, the loader issues the copy again. After the first copy that saw none, the barrier's *conditional* phase completes. The tensor core warp waits on that phase, so it is released as soon as a complete tile is in shared memory.

The copy can test for [one of two markers](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/fine-grained-synchronization.html#table-fine-grained-sync-report-mechanisms):

- `per_element::ff` tests every byte for `0xFF` and places no requirement on the producer. This is the check we use.
- `per_16bytes` tests one element at the start of every aligned 16 bytes for negative zero. The producer must write each 16-byte chunk with a single 128-bit store (see the [producer rules](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/fine-grained-synchronization.html#producer-rules)).

### Implementing producer-consumer checked copies

Below, we briefly show some of the implementation details for checked copies. See also the [NVIDIA programming guide](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/fine-grained-synchronization.html#example) and [CUTLASS](https://modal.com/gpu-glossary/host-software/cutlass)’s [worked example](https://github.com/NVIDIA/cutlass/tree/main/examples/121_rubin_data_driven_sync_gemm).

A consumer warp waits on a `layout::v1` barrier. These barriers have a new phase type, `phase_type::conditional`, that indicates that a load has completed with valid data.

```
// wait on `[barrier]`
mbarrier.try_wait.parity  // for phase `conditional_parity`
	.phase_type::conditional  // to complete with valid data (new!)
	.acquire.cta  // with thread-block scope and acquire semantics
	.shared::cta.b64  // as a 64-bit object in this block's shared memory
		done, [barrier], conditional_parity; // or set `done` to false if we timed out
```
*Note that [”cooperative thread array”](https://modal.com/gpu-glossary/device-software/thread-block) or CTA is the [PTX](https://modal.com/gpu-glossary/device-software/parallel-thread-execution)/[SASS](https://modal.com/gpu-glossary/device-software/streaming-assembler) terminology. The more common term [“thread block”](https://modal.com/gpu-glossary/device-software/thread-block) is the more abstract equivalent in the higher-level [CUDA programming model](https://modal.com/gpu-glossary/device-software/cuda-programming-model).*

Meanwhile, a loader warp issues a copy of the same memory region repeatedly.

```
seen = 1
while seen:
    copy_g2s_checked(tile, hbm_tensor, size, barrier, element=True)
    seen = wait_checked(barrier, parity)
    parity ^= 1  # flip primary phase parity
```
Inside `copy_g2s_checked`, we issue the checked copy with the following [PTX](https://modal.com/gpu-glossary/device-software/parallel-thread-execution):

```
// set up `[barrier]` to track an incoming async transfer
mbarrier
	.arrive  // by arriving at it
	.expect_tx  // and expecting a transaction of `size` bytes
	.release.cta  // with thread-block scope and release semantics
	.shared::cta.b64 // as a 64 bit object in this block's shared memory
		_, [barrier], size; // ignoring the returned _state token
	
// issue a TMA "bulk" copy
cp.async.bulk
	.relaxed.gpu // with relaxed semantics and GPU scope
	.shared::cta // into the thread-block's shared memory at `[tile]`
	.global  // from global memory at `[hbm_tensor]`
	.mbarrier::complete_tx::bytes  // signaling completion with byte count of `size`
	// new: report data validity on `[barrier]`
	.mbarrier::report::validity
	::per_element::ff  // by comparing elements to 0xFF
	.b128  // with 128-bit granularity for access atomicity
    [tile], [hbm_tensor], size, [barrier];
```
Inside of `wait_checked`, this warp also waits on the same barrier, but this time on the more familiar phase type used in non-checked copies (phase\_type::primary). This phase completes every time a transfer occurs, regardless of data validity, so we use the report of status to decide whether we are actually done or if we need to re-issue.

```
// wait on `[barrier]`
mbarrier.try_wait.parity  // for phase `parity` 
    .phase_type::primary // regardless of data validity
    .acquire.cta // with thread-block scope and acquire semantics
    .shared::cta.b64 // as a 64-bit object in this block's shared memory
    done|report, [barrier], parity;
```
## What’s next?

> *Extreme kernel fusion drives compute, memory, and network to high load simultaneously, making power throttling a key performance limiter. We suggest that future hardware designs provide sufficient power headroom for such fully concurrent workloads.*
>
> DeepSeek-AI, 2026. “DeepSeek-V4: Towards Highly Efficient Million-Token Context Intelligence.”

Intense focus on improving the scale, performance, and efficiency of AI workloads has put unprecedented pressure on software and hardware. Where is this going?

At the software level, the pressure to “use the whole GPU that you paid for” shows up in increasingly complex synchronization techniques. To better hide latency and increase throughput, programmers of accelerators aim to overlap as much work as possible, and so we now have all the various flavors of “megakernels” and features like fine-grained synchronization to organize them.

This software work has physical consequences, as indicated by the quote from the DeepSeek-V4 technical report above. Running everything on the chip concurrently means drawing on a shared resource, power, that is increasingly a bottleneck.

We observed this here. We sped up a nominally compute-bound kernel by increasing memory throughput, which a naïve roofline analysis would say is impossible. The answer, it turned out, was that the memory optimization reduced power draw and so prevented clock slowdowns. Perhaps we all need to switch to the [power roofline](https://jovans2.github.io/files/Power_Roofline_MICRO.pdf), measured in operations per Joule instead of per byte?

More structured or specialized hardware can offer superior performance, especially performance per Joule. For now, that looks like increasingly complex kernels, using optimizations and features like the ones described here.

But maximally structured, maximally performant hardware is application-specific. Programmers of that hardware will have much less to do—though we wouldn’t worry too much about performance engineers finding something else to work on.

Speaking of which: if you made it this far, you might be interested in [working with us](https://modal.com/blog/reprogramming-rubin). Come armed with a story of a time you sweated milliseconds to save kilodollars.

*The authors would like to thank the wonderful teams we worked with in the course of the work described herein: [NVIDIA](https://www.nvidia.com/en-us/), [SGLang](https://www.sglang.io/), and [Tinu](https://tinu.ai).*
