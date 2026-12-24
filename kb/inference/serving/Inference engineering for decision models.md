---
title: Inference engineering for decision models
kind: blog
topic: inference
subtopic: serving
secondary_topics:
- models/architectures
- agents/tool-use
summary: 'Explains how Baseten serves prefill-only ''decision models'' (2B-31B params,
  e.g. bison-1 on Gemma 4 31B) that mix block-bidirectional attention into causal
  layers, why this breaks KV cache re-use, and the production infra it uses for sub-100ms
  latency: single-GPU FP8 deployment, horizontal scaling over model parallelism, and
  sub-60s cold starts via the Baseten Delivery Network.'
triage: null
skip_reason: null
source: baseten
url: https://www.baseten.co/blog/inference-engineering-for-decision-models/
author: Philip Kiely; Michael Feil
published: '2026-12-23'
fetched: '2026-12-24T06:06:12Z'
classifier: claude
taxonomy_rev: 2
words: 1340
content_sha256: 62e245eefd9edcd4f02e51e000e698c63a4301dd919a95adbfbd1330090c242e
---

# Inference engineering for decision models

# Inference engineering for decision models

This article details the inference engineering work required to serve decision models with extraordinarily low latency at scale in production.

- Authors
- Published

![Inference Engineering for Decision Models](https://www.datocms-assets.com/104802/1798044509-title-with-art-blog-1600x840-1.png?auto=format&w=1600)

Decision models are a new modality of AI models that make fast, cheap decisions given a state, a list of questions, and a set of options for each question. These models are popular for everything from model routing to web navigation to data labeling.

While decision models are built on LLM backbones, their novel architecture, input structure, and latency targets introduce new challenges for inference engineers. The biggest change is that inference for decision models uses only prefill. There is no decode phase. The decision is generated directly from prefill.

At Baseten, our Base Labs team has trained and open-sourced five decision models at the time of writing:

- [bison-1](https://www.baseten.co/library/bison-1/): a 31B model based on Gemma 4 31B IT
- [mammoth-1](https://www.baseten.co/library/mammoth-1/): a 27B model based on Qwen3.5-27B
- [groundhog-1](https://www.baseten.co/library/groundhog-1/): a 26B A4B MoE model based on Gemma 4 26B A4B IT
- [elephant-1](https://www.baseten.co/library/elephant-1/): a 9B model based on Qwen3.5-9B
- [joey-1](https://www.baseten.co/library/joey-1/): a 2B model based on Qwen3.5-2B

This article details the inference engineering work required to serve these models with extraordinarily low latency at scale in production.

## Example decision model inference call

A request to a decision model comes in two parts:

- State: The context the model requires to understand the state of the world.
- Questions: A list of decisions for the model to make with options to select between.

State may be multimodal, accepting images alongside text.

For example, imagine that an agent is using a decision model to navigate the web. Its goal is to purchase two copies of *Inference Engineering*. At a certain point in the agent run, the decision model receives a screenshot of the webpage along with a text prompt as state and is asked which button to click next.

In code, this looks like a pair of dictionaries with the full context of the request.

```python
import base64, os, requests
screenshot = base64.b64encode(open("product_page.png", "rb").read()).decode()
resp = requests.post(
    "https://inference.baseten.co/v1/systemone",
    headers={"Authorization": f"Bearer {os.environ['BASETEN_API_KEY']}"},
    json={
        "model": "decision-models/baseten-bison-latest",
        "state": {"messages": [{"role": "user", "content": [
            {"type": "text", "text": "Goal: buy 2 copies of Inference Engineering."},
            {"type": "image_url", "image_url": {"url": f"data:image/png;base64,{screenshot}"}},
            {"type": "text", "text": "[1] button '+'\n[2] button 'Add to cart'\n"
                                     "[3] button 'Buy with Shop Pay'\n[4] link 'Cart'"},
        ]}]},
        "questions": {"next_action": {
            "type": "choice",
            "instructions": "Which element should the agent interact with next?",
            "criteria": {
                "1": "Increase the quantity",
                "2": "Add the item to the cart",
                "3": "Check out immediately with Shop Pay",
                "4": "Open the cart",
            },
        }},
    },
)
print(resp.json())
```
The model returns its selection along with the probabilities it assigned to the other options.

This JSON response is a set of outcomes, one per question.

```json
{
  "next_action": {
    "choice": "1",
    "probabilities": { "1": 0.984, "2": 0.010, "3": 0.005, "4": 0.001 }
  }
}
```
A single request to the decision model may include multiple questions about the same state. In this example, we could also ask if the books are in stock, what currencies are available, and what countries the book ships to. The model would give us information or tell us what to click for each query in a single response.

## Decision model architecture

Much like embedding and reranking models, decision models tend to be small. Our models range from 2 to 31 billion parameters. Their small size helps with fast, cost-effective inference.

Decision models can also take advantage of a mixture of experts architecture, like groundhog-1, which exhibits the performance characteristics of a dense model a quarter of its size while retaining the intelligence characteristics of a dense model with half its total parameters.

While decision models are based on LLMs, they have one critical architectural difference.

Decision models apply bidirectional attention masks to select layers. Traditionally, LLMs only use causal attention, where tokens only attend to the prior tokens in the sequence. bison-1, our decision model based on Gemma 4 31B, mixes in a block-bidirectional attention layer every five causal layers. These bidirectional layers attend to the full block rather than only previous tokens. Bidirectional layers are also found in many popular embedding and reranking models, which like decision models are adapted from an LLM backbone.

Block bidirectional attention helps the decision model consider the full context of the state when answering a question. And with no decode phase, there’s no output sequence to generate, removing the requirement for causal-only attention.

The exact number and structure of these layers depends on the base model architecture behind the decision model. For example, groundhog-1 has 30 total layers including 5 evenly-distributed block-bidirectional layers.

## KV cache re-use

KV cache re-use accelerates LLM inference by skipping prefill on shared prefixes between requests. If the first ten thousand tokens of a request exactly match the first ten thousand tokens of a recent request, the inference engine can skip prefill on those tokens by reading results from that prior request’s KV cache. These cache hit tokens are served at a fraction of the cost and latency of a standard input token.

KV cache re-use is possible because of causal attention. Tokens in the prefix only attend to prior tokens, not tokens later in the sequence, meaning that the KV cache values are identical for shared prefixes regardless of what comes next.

Bidirectional attention breaks this strategy. As attention must consider the entire sequence, prefixes cannot be re-used between requests. Accordingly, decision model APIs do not offer cached token pricing as they cannot benefit from KV cache re-use.

However, there’s still an important optimization within the decision model architecture that prevents unnecessary repeated work.

Block-bidirectional attention applies only to tokens within a given block. This maps to the state, with question sequences attended causally. Because of this, we only need to process the state once per request, even if the request contains hundreds of questions.

Usage is `state_tokens + question_tokens` rather than `(state_tokens * question_count) + question_tokens`, making input sequences dramatically faster and cheaper to process.

This changes the interaction pattern for decision models. While language models work well with iterative usage, decision models prefer multiple questions in parallel rather than sequentially.

## Low latency infrastructure

Running decision models in production comes with strict latency targets, often below 100 milliseconds and as low as 30 to 50 ms for the smallest models. These latency targets clarify infrastructure decisions across the stack.

At the inference service level, model parallelism is not necessary. Smaller decision models fit on a single H100 GPU, while larger models benefit from the headroom of a B200. Running in FP8 formats, these models don’t need multiple chips even when working through extremely long sequences.

Instead, additional capacity is used to scale horizontally. Decision models generally run with low batch sizes. If the input sequence is long enough (on the order of thousands of tokens) the inference service can saturate a GPU with a single request. A large number of replicas combined with a simple router and load balancer reduces queue time.

Cold starts need to be extremely fast to make autoscaling feasible in these systems. Even for the largest models, we’re able to start up an inference service in less than 60 seconds thanks to the Baseten Delivery Network, cached images, and fast starts. On our model-apis, decision model elephant averages around 2s of image and weight initialization, and a 11s runtime start time across 1200 cold-starts in the last week.

## Decision models on Baseten

At Baseten, our research arm Base Labs has created five frontier-grade decision models at various sizes. These models offer leading intelligence, performance, and cost characteristics as measured by independent benchmarkers like Artificial Analysis.

Decision models on Baseten are available as both per-token model APIs and dedicated deployments. Both options use our self-serviceable [Baseten Embedding Inference (BEI)](https://docs.baseten.co/engines/bei/overview) runtime for SOTA performance on this novel architecture. You can [try decision models like bison-1 directly](https://www.baseten.co/library/bison-1/), run a [dedicated deployment for decision models](https://docs.baseten.co/engines/bei/decision-models) or [download the weights](https://huggingface.co/baselabs/bison-1) to do your own inference engineering.
