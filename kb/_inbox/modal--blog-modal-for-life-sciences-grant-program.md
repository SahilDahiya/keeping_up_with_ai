---
title: Introducing the Modal for Life Sciences Grant Program
kind: blog
topic: null
subtopic: null
secondary_topics: []
summary: null
triage: null
skip_reason: null
source: modal
url: https://modal.com/blog/modal-for-life-sciences-grant-program
author: Garrett O'Brien; Matt Zebert
published: '2026-12-15'
fetched: '2026-12-16T06:06:03Z'
classifier: null
taxonomy_rev: 2
words: 868
content_sha256: cf3be24c97679a9ad645352bf3ec143ad4cd9eda93c2f2fcf8dfa8efd7fd18be
---

# Introducing the Modal for Life Sciences Grant Program

LLMs are racing through discoveries in number theory, topology, theoretical computer science, and other verifiable domains. With the pace of progress, it’s tempting to imagine that we’re a couple million GPU hours away from similar defining advances in the life sciences.

Human biology is different. Powerful models are necessary to conduct frontier research, but they are not sufficient. Researchers in academia and industry need more than the latest models, they need computing infrastructure designed explicitly to accelerate the pace of development, with fast cold starts, isolated, scalable sandboxes, and global GPU capacity for the most compute-intensive workloads.

We want to play our part in accelerating the next generation of scientific discovery, one where the research agenda is set by the quality of ideas and the pace of experimentation, not access to compute.

Today we’re introducing the Modal for Life Sciences Grant Program, a vehicle for researchers pushing biology forward. Members get compute credits and hands-on support from Modal engineers as they train new models, build protein design campaigns, create scientific agents, and beyond.

As a new vehicle under Modal for Academics, researchers can receive up to $20K per project in Modal credits to support novel research in computational biology, analytical chemistry, and translational medicine. Supported endeavors will be ambitious in their research agendas and computationally intensive, with plans to contribute to open science via source code, publishing model weights, public manuscripts, etc.

We’re especially interested in biological foundation model post-training, methods for orchestrating scientific agents, and applications of AI agents in translational medicine.

Researchers in academia and industry can [apply here.](https://modal.com/academics)

## Frontier research runs on Modal

From molecular design to biological foundation models to therapeutics, frontier research and development runs on Modal.

[**Chai Discovery**](https://modal.com/blog/seamless-computational-bio-at-chai-discovery) is building biological foundation models and a computer-aided design suite for molecules: running ML pipelines that chain together heterogeneous models for protein embeddings, multiple sequence alignments (MSA), and antibody design. Because its workloads are bursty and data-heavy, Chai uses Modal to keep execution environments reproducible from research through production, attach terabyte-scale biological datasets across GPUs, and scale from a single experiment to thousands of jobs overnight directly in Python.

> “Sometimes we spin up hundreds of GPUs at a time, and the fact it’s up in a few minutes without onerous configurations or dashboards whenever we need to is kind of a miracle.” — Kevin Wu, Machine Learning Researcher at Chai Discovery

[**Anthropic’s Claude Science**](https://modal.com/blog/modal-integration-brings-scalable-compute-to-claude-science) integrates directly with Modal so researchers can run heavy computational workloads straight from a conversation with Claude, without managing infrastructure. When an analysis outgrows a local machine, Claude automatically routes GPU and high-concurrency CPU jobs to [Modal Sandboxes](https://modal.com/docs/guide/sandboxes)—fanning out genome-wide CRISPR off-target searches or virtual compound screens across hundreds of containers in minutes, or orchestrating multi-model enzyme engineering workflows (folding with ESMFold2 and scoring mutations across ESM-2, ProteinMPNN, and ESM-IF) with hardware resources optimally matched and scaled to each step at runtime.

[**Generate Biomedicines**](https://generatebiomedicines.com/) uses Modal’s flexible compute infrastructure across teams working on ML research, protein generation, and cryo-EM. Most recently, the Canelé team is bringing back CPU-based, non-parametric ML for proteins with retrieval-based diffusion models. Using Modal as an on-demand compute backend, coding agents spanning researchers and machines ran thousands of experiments to hillclimb on multiple objectives, dynamically mixing bursty CPU workloads (sampling, novelty search) with GPU workloads (sequence design, refolding) while sharing libraries and results via [Modal Volumes](https://modal.com/docs/guide/volumes).

## Running biological foundation models

You can run virtually any biological model on Modal, like [this example of OpenDDEv2](https://modal.com/docs/examples/opendde_predict#co-folding-and-design-new-biologics-with-opendde-v2) from Aureka Biotechnologies. In the example, we design the CDR-H3 loop of a VHH antibody co-folded against its antigen target using a single H100 GPU. With dependencies installed and the OpenDDEv2 image cached, inference runs in under a minute.

To run the model, we decorate our Python function with `app.function()` like so:

```
@app.function(
    image=image,
    gpu="H100",
    volumes={OPENDDE_ROOT_DIR: weights_volume, RESULTS_DIR: results_volume},
    timeout=4 * HOURS,
)
def predict(jobs: list[dict], full_data: bool = True) -> None:
    # clean inputs
    ...
		
		# iterate over jobs
		for job in jobs
		    cmd = [
				    "opendde",
			      "pred",
			      f"--input={job_file}",
			      f"--out_dir={output}",
			      "--model_name=opendde_v2",
            "--dtype=bf16",
            f"--need_atom_confidence={str(full_data).lower()}",
            "--sample=1",
            "--use_msa=false",
            "--use_tfg_guidance=false",
        ]
        result = subprocess.run(cmd)
        
     # store results on a Modal Volume
     ...
```
The run writes a standard mmCIF structure and confidence metrics to a Modal Volume for distributed storage.

## NVIDIA BioNeMo NIMs on Modal

NVIDIA BioNeMo NIM microservices are built as self-contained GPU inference servers, which makes them straightforward to run on dedicated hardware but tricky to run serverlessly. Cold starts can pull tens of gigabytes of weights and spend minutes warming up the GPU before serving a single request.

In collaboration with NVIDIA’s BioNeMo team, we optimized deployment of these endpoints on Modal from wiring Modal's lifecycle hooks to each NIM's native `/v1/health/ready` check to ironing out per-NIM sharp edges and right-sizing GPU and hardware configurations. We also integrated Modal’s GPU memory snapshots, which can reduce cold starts from minutes to under 10 seconds in many cases.

We’ve encapsulated all of this in an [agent skill](https://github.com/modal-projects/modal-bionemo-nim-skill) such that, when paired with the [BioNeMo Agent Toolkit](https://github.com/NVIDIA-BioNeMo/bionemo-agent-toolkit) and [Modal skills](https://modal.com/docs/cli/latest/skills), an agent can run full life sciences pipelines on demand. Try it yourself by installing these skills and asking your agent to design a binder for your favorite target protein.
