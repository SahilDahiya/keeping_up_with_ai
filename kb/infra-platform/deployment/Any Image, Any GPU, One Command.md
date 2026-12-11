---
title: Any Image, Any GPU, One Command
kind: blog
topic: infra-platform
subtopic: deployment
secondary_topics:
- inference/serving
summary: Introduces Modal Server, letting any OCI container (from an existing Docker
  build pipeline) be deployed as a GPU-backed serverless endpoint with one `modal
  server deploy` command, plus a new `modal server stats` CLI exposing per-container
  latency percentiles, CPU/memory, and GPU utilization.
triage: null
skip_reason: null
source: modal
url: https://modal.com/blog/any-image-any-gpu
author: Thomas Fan; Claudia Zhu
published: '2026-12-10'
fetched: '2026-12-11T06:08:36Z'
classifier: claude
taxonomy_rev: 2
words: 640
content_sha256: 16b14f9d5bd3b45cb81ac88112484ffae99d87d3c585ab49f54db75ba3a0dd45
---

# Any Image, Any GPU, One Command

Servers are Modal’s serverless compute primitive behind Endpoints, optimized for low-latency HTTP, WebSocket, and gRPC traffic.

We’re introducing a new way to deploy any OCI container as a Modal Server using only the CLI. If your workflow already produces a Docker image, whether it’s a Rust microservice, a Go API, or a prebuilt inference server, you can point Modal straight at your registry and ship immediately. You keep your existing build and packaging pipeline intact while getting Modal’s serverless autoscaling, pay-per-second billing, and on-demand GPU infrastructure out of the box.

For example, you can deploy a speech-to-text service on an RTX PRO 6000 with `modal server deploy`:

```
modal server deploy --image ghcr.io/speaches-ai/speaches:latest-cuda \
    --port 8000 --gpu RTX-PRO-6000 --volume speaches-models:/hf-cache \
    --env-var HF_HUB_CACHE=/hf-cache \
    --startup-timeout 300 --scaledown-window 300
```
From there, you can get the URL of your endpoint and query it using a [Proxy Token](https://modal.com/docs/guide/webhook-proxy-auth#authenticating-requests):

```
export SPEACHES_URL=$(modal server info speaches/Server --json | jq -r .server_url)
curl -sf --retry 5 --retry-all-errors --connect-timeout 10 \
  "$SPEACHES_URL/health" \
  -H "Authorization: Bearer $MODAL_BEARER_TOKEN"
```
That’s it! Bringing your containerized services onto Modal takes a single command. Once your service is deployed, you can track latency, CPU and memory usage, and GPU utilization in the dashboard.

### Containers

### CPU

### Memory

### Network

### GPUs

### GPU memory

### GPU utilization

### GPU power usage

The new Server observability CLI also brings these numbers to your terminal or agent with `modal server stats`:

```
> modal server stats speaches/Server --since 2d --until 1d
Server stats for fu-<ID>
Duration 1 day · 2026-10-05 18:06:51 to 2026-10-06 18:06:51 UTC
Requests                                      114,646 total (31.85 req/s)
  2xx: 114,643 · 4xx: 0 · 5xx: 0
                                       p50         p90         p99
  Request latency 2xx (s)             2.38       14.18       39.57
  Request latency 4xx (s)           300.00      300.00      300.00
  Request latency 5xx (s)            38.52       38.52       38.52
Containers                                    38 Total (0 creating)
  17 started · 0 errored
                                       p50         p90         p99
  Startup time (s)                  540.09      606.63      630.40
  CPU usage (cores)                   4.13        4.27        8.50
  Memory usage (GiB)                 41.87       43.14       44.19
  GPU utilization (%)                97.25       99.75      100.00
```
If you have a custom `Dockerfile`, build it into a Modal Image with `modal image build` and serve it, all from the CLI:

```
modal image build -t trackio:v1 .
modal server deploy --image trackio:v1 --port 7860 \
    --volume trackio:/data --max-containers 1 --secret trackio-write-token
```
With the `--sessioned` option, you can deploy Servers with [sticky sessions](https://modal.com/docs/guide/sticky-sessions) for workloads that need strong container affinity. Docling’s async API only remembers a task on the container that accepted it, so a session routes every follow-up request back to that container:

```
modal server deploy --image quay.io/docling-project/docling-serve-cu128:v1.38.2 \
    --port 5001 --gpu A100 --sessioned --max-concurrency 8 \
    --startup-timeout 300 --app-name docling
```
## Under the hood

As described in [Modal’s serverless Servers](https://modal.com/blog/serverless-servers), Servers are built on many layers of custom infrastructure, such as an in-house proxy that maps streams to replicas and an HTTP relay that routes requests from workers to your containers. Until now, a Modal Function or Server required Python and the Modal SDK in the container. With this launch, the container no longer needs the Modal SDK: the Server infrastructure handles I/O and autoscaling entirely.

## Fully embracing Modal

The CLI is a great way to get started with Servers and bring your workloads to Modal. For more advanced use cases, such as GPU snapshotting, composing your Server with Modal Functions, or finer control over startup, use the Python SDK. For example, you can GPU-snapshot a llama.cpp-backed Server and warm it up during startup:

```
IMAGE_NAME = "ghcr.io/ggml-org/llama.cpp:server-cuda13"
@app.server(
    image=modal.Image.from_registry(IMAGE_NAME, add_python="3.14"),
    gpu="B300",
    enable_memory_snapshot=True,
    experimental_options={"enable_gpu_snapshot": True},
)
class LlamaServer:
    @modal.enter(snap=True)
    def startup(self):
        self.proc = start_llama_server()
        wait_for_startup()
        send_inputs_to_warmup()
```
Servers are a powerful primitive for building your applications. To learn more, check out the `modal server deploy` [reference docs](https://modal.com/docs/cli/latest/server#modal-server-deploy), [Servers user guide](https://modal.com/docs/guide/servers#servers), the [sticky sessions TTS example](https://modal.com/docs/examples/streaming_kyutai_stt), and the [vLLM + GPU snapshotting example](https://modal.com/docs/examples/lfm_snapshot#low-latency-serverless-lfm2-with-vllm-and-modal).
