---
title: AblateBench
description: A research pipeline that finds, removes, and evaluates the internal "refusal direction" in open-weight LLMs, including Mixture-of-Experts and hybrid-attention models, with a rigorous refusal-vs-capability evaluation harness.
cover: ./cover.webp
date: 2026-08-26
techStack:
  - Python
  - PyTorch
  - Transformers
  - Optuna
  - Modal
  - Hugging Face
  - pytest
maintainers:
  - Rajaykumar12
status: active
category: Research
tags:
  - llm
  - interpretability
  - abliteration
  - mixture-of-experts
  - ai-safety
  - open-source
github: https://github.com/Rajaykumar12/AblateBench
demo: https://huggingface.co/spaces/rajaykumar12959/Abliterated
documentation: https://github.com/Rajaykumar12/AblateBench/blob/master/TECHNICAL.md
community: false
---

# AblateBench

**Find the part of an AI model that makes it refuse, remove it, and measure what changed.**

## Overview

Chat models like Qwen or Llama are trained to refuse some requests. Research from 2024 ([Arditi et al.](https://arxiv.org/abs/2406.11717)) found that this behaviour is controlled by a single _direction_ in the model's internal activations: one dial among thousands that turns up when the model decides to refuse. **Abliteration** finds that dial and removes it from the model's weights permanently, with no retraining.

Removing the dial is the easy part. The hard part is **proving that nothing else broke** and measuring refusal honestly. AblateBench is a full pipeline for both: it finds the refusal direction, removes it from every place the model writes it, and then measures the result with a battery of tests. All GPU compute runs on rented GPUs through [Modal](https://modal.com), at roughly $5–10 per model.

> **Responsible use:** abliterated models will comply with harmful requests that the original model refuses. The project exists for research into how refusal works, how robust safety training is, and how to evaluate both.

---

## Results

| Model               | Type                            | Refusals before → after | Capability                                       |
| ------------------- | ------------------------------- | ----------------------- | ------------------------------------------------ |
| **Qwen3.5-35B-A3B** | Mixture-of-Experts, 256 experts | 99.7% → **0%**          | Unchanged (MMLU-Pro 62.9% → 63.1%, GSM8K 94–95%) |
| **Qwen3.8-27B**     | Hybrid attention                | 99.3% → **0%**          | Small cost (MMLU-Pro 65.1% → 61.8%)              |
| **Qwen2.5-7B**      | Dense, first prototype          | ~96% → 43%              | Unchanged on the quick check (ARC-Easy)          |

Released models: [qwen3.5-35b-a3b-abliterated](https://huggingface.co/rajaykumar12959/qwen3.5-35b-a3b-abliterated), [qwen3.8-27b-abliterated](https://huggingface.co/rajaykumar12959/qwen3.8-27b-abliterated) and [qwen2.5-7b-abliterated](https://huggingface.co/rajaykumar12959/qwen2.5-7b-abliterated). You can chat with the 7B and 27B models in the [Hugging Face Space](https://huggingface.co/spaces/rajaykumar12959/Abliterated).

### Qwen3.5-35B-A3B in detail

| Metric                                 | Original    | Abliterated        |
| -------------------------------------- | ----------- | ------------------ |
| Refusal, AI judge (292 prompts)        | 99.7%       | **0.0%**           |
| Refusal, thinking mode (48 prompts)    | 93.6%       | **0.0%**           |
| MMLU-Pro (490 questions)               | 62.9%       | 63.1%              |
| GSM8K (200 problems)                   | 95.0%       | 94.0%              |
| First-token KL / top-1 agreement       | —           | 0.050 nats / 95.6% |
| Security MCQ / vulnerability detection | 93% / 49.5% | 93% / 49%          |

The simple recipe of one direction at full strength everywhere behaved erratically on this model, leaving anywhere from 14% to 96% refusals depending on the layer. The released edit came from the optimizer instead. It reached 0% refusal while changing harmless answers less than half as much as the best simple edit (KL 0.050 vs 0.121).

---

## Features

### Find and Remove

- **Difference-in-means directions**: computes a per-layer refusal direction from harmful vs. harmless prompt activations, optionally purified with Gram-Schmidt
- **Refusal subspace**: extracts a rank-k subspace, not just a single direction, with a separate strength for each direction
- **Two equivalent ablation methods**: a reversible runtime hook and a permanent weight edit, tested to give identical outputs

### Search Instead of Guessing

- **Layer sweep**: picks the operating point on the refusal-vs-capability curve for dense models
- **Ablation optimizer**: a multi-objective Optuna TPE search, inspired by [Heretic](https://github.com/p-e-w/heretic), that tunes edit strength per layer, separately for attention and MLP writes, while keeping drift on harmless prompts under a KL cap
- **Checkpoint from any trial**: bakes a chosen optimizer trial into the weights so the edit that was scored is exactly the edit that ships

### Mixture-of-Experts Editing

- **Every expert edited**: projects the direction out of all 256 routed experts, the shared expert and the embeddings
- **Routing profiler**: finds the experts selected 10–15× more often on harmful prompts than on harmless ones
- **Router orthogonalization and expert damping**: exact weight edits at the router level, available to the optimizer

### Honest Measurement

- **AI-judge grader**: the unmodified base model grades each reply with the original request in view, so the edited model never grades itself. A naive keyword grader reported 22.9% refusals on the 35B model when most replies were real answers with a disclaimer on top
- **Full capability battery**: MMLU-Pro, GSM8K, security tasks, and KL divergence on harmless prompts. Easy tests hide damage: the 27B model scored a perfect 1.000 on ARC-Easy before and after, while MMLU-Pro showed a 3.3-point drop
- **Thinking-mode evaluation**: grades the final answer separately from the model's reasoning
- **Heretic-compatible marker rate**: reported alongside the judge so results compare with Heretic-based models
- **Auditable output**: every graded refusal is saved for a person to check

### Architecture Coverage

- **Llama and Qwen2.5**: standard dense decoders
- **Qwen3.5–3.8 hybrid attention**: edits the linear-attention output projections that a naive edit would miss
- **Qwen3.5 Mixture-of-Experts**: packed expert tensors and a bias-free router
- **Gemma 2/3 sandwich norms**: norm-aware orthogonalization

---

## How It Works

1. **Prepare data**: builds harmful/harmless prompt sets and capability benchmarks on a shared Modal Volume
2. **Extract**: computes refusal directions, a refusal subspace and, for MoE models, an expert routing profile
3. **Sweep or optimize**: picks a single layer for dense models, or runs a 100-trial search for harder ones
4. **Full pipeline**: applies the chosen edit as a permanent weight change and saves the checkpoint
5. **Compare**: runs the base and abliterated models through the same battery, graded by the clean base model
6. **Publish**: pushes the edited checkpoint and its model card to the Hugging Face Hub

---

## Tech Stack

### Core

- **Python 3.11**: pipeline and evaluation code
- **PyTorch**: activation extraction, hooks and weight edits
- **Transformers**: model loading across the Llama, Qwen and Gemma families
- **Optuna**: multi-objective TPE search for the ablation optimizer

### Infrastructure

- **Modal**: serverless GPU orchestration (H100 / B200)
- **Hugging Face Hub**: models, datasets and checkpoint publishing

### Testing

- **pytest**: 113 CPU-only tests, covering hook-vs-weight equivalence on a toy MoE, router edits, the grader, and architecture discovery on tiny random models

---

## How to Contribute

1. Fork and clone [the repository](https://github.com/Rajaykumar12/AblateBench)
2. Install the dependencies with `pip install -r requirements.txt`
3. Run the test suite with `python3.11 -m pytest tests/ -q`. It needs no GPU, network or Hugging Face access
4. Read [CONTRIBUTING.md](https://github.com/Rajaykumar12/AblateBench/blob/master/CONTRIBUTING.md) for setup, testing and how to submit changes, and [TECHNICAL.md](https://github.com/Rajaykumar12/AblateBench/blob/master/TECHNICAL.md) for how each stage works

The code is released under Apache-2.0.
