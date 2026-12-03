---
title: Mikan
description: Distils a large model's behaviour on one narrow task into a small open model (0.6B to 4B parameters), and holds every model to a pre-registered statistical test against its teacher.
cover: ./cover.webp
date: 2026-11-26
techStack:
  - Python
  - PyTorch
  - Transformers
  - PEFT
  - TRL
  - vLLM
  - llama.cpp
  - Modal
  - Hugging Face
maintainers:
  - Rajaykumar12
  - mikan-research
status: active
category: Research
tags:
  - llm
  - distillation
  - small-language-models
  - fine-tuning
  - statistics
  - open-source
github: https://github.com/mikan-research/mikan
demo: https://huggingface.co/spaces/mikan-research/demo
documentation: https://github.com/mikan-research/mikan/blob/master/docs/evaluation.md
community: false
---

# Mikan

**Small language models that do one job as well as a large one, with the statistics to prove it.**

## Overview

Many real uses of large language models are narrow and repetitive: sorting a support message, tagging an intent, filling a form from a sentence. Running a 30B-parameter model for jobs like these is slow and expensive. Mikan distils a large model's behaviour on one such task into a compact open model, **0.6B to 4B parameters**, that is far cheaper and faster to run.

What sets Mikan apart is how it decides that a small model is good enough. Every student is held to a **non-inferiority test** against its teacher, with the pass mark fixed _before_ training begins, so the result cannot be tuned after the fact.

The repository holds the full pipeline: data preparation, teacher labelling, fine-tuning with LoRA and GRPO, quantization, and the evaluation. Trained models and datasets are published by [Mikan Research on Hugging Face](https://huggingface.co/mikan-research), and you can try them in the [in-browser demo](https://huggingface.co/spaces/mikan-research/demo).

---

## Results

The teacher is **Qwen3-30B-A3B-Instruct-2507**. Students are Qwen3 models fine-tuned on the teacher's labels. A student passes if, with 95% confidence, it is at most δ worse than the teacher on a held-out test set with verified ground-truth labels. Banking77 intent classification is scored by accuracy and MASSIVE frames by exact match. Scores are from the Phase 4 evaluation of the released models.

| Task                   | Student                 | Teacher → student | Gap [95% CI]     | Decision |
| ---------------------- | ----------------------- | ----------------- | ---------------- | -------- |
| Banking77 (δ = 2)      | Qwen3-0.6B, LoRA SFT    | 85.6% → 85.5%     | 0.2 [−0.7, 1.0]  | **PASS** |
| Banking77 (δ = 2)      | Qwen3-0.6B, 4-bit W4A16 | 85.6% → 85.0%     | 0.6 [−0.2, 1.5]  | **PASS** |
| MASSIVE frames (δ = 3) | Qwen3-0.6B, SFT + GRPO  | 64.4% → 64.8%     | −0.5 [−2.1, 1.2] | **PASS** |
| MASSIVE frames (δ = 3) | Qwen3-1.7B, SFT + GRPO  | 64.4% → 65.5%     | −1.2 [−2.8, 0.4] | **PASS** |

A 0.6B model, with 50 times fewer parameters than its teacher, matches it on both tasks. Every released student also passes after 4-bit quantization (W4A16 and GGUF Q4_K_M). The failures are just as informative: a 1.7B student trained on only 1,000 or 2,500 teacher labels fails the test, which shows how much data distillation actually needs.

---

## Features

### Pipeline

- **Teacher labelling**: the large model labels the training data with few-shot or retrieved-example prompts, served with vLLM
- **LoRA fine-tuning**: supervised fine-tuning on the teacher's labels, keeping the best validation epoch
- **GRPO for structured output**: reinforcement learning on top of the SFT adapter for JSON frames (intent plus slots), kept only if it helps on validation
- **Quantization**: 4-bit W4A16 and GGUF Q4_K_M builds, each evaluated against both the teacher and the unquantized student

### Evaluation

- **Pre-registered tasks**: each task config fixes the metric and margin before training, and every report records the config's SHA-256
- **Non-inferiority decisions**: a paired bootstrap CI on the teacher-minus-student gap decides pass or fail, with McNemar's test reported alongside
- **Power analysis**: `mikan-eval power` computes the smallest margin a test set can resolve, and every report flags an underpowered test
- **One look at the golden set**: checkpoints and prompts are chosen on validation, so the golden test runs once per model
- **Detailed reports**: per-label slices with the student's worst first, examples where only one system is right, and an explicit limitations section

### Open Models

- **Published adapters and quantized models**: LoRA adapters, W4A16 and GGUF builds for Banking77 and MASSIVE on the [Hugging Face organization](https://huggingface.co/mikan-research)
- **Runs on modest hardware**: evaluation runs on a laptop, and training fits on a single 16 GB GPU such as a free Kaggle or Colab T4

---

## Tech Stack

### Core

- **Python 3.11+**: managed with [uv](https://docs.astral.sh/uv/)
- **NumPy, SciPy and PyArrow**: the CPU-only evaluation package (`mikan-eval`)

### Training and Inference

- **PyTorch and Transformers**: model loading and training
- **PEFT and TRL**: LoRA adapters and GRPO
- **Unsloth**: faster fine-tuning on a single GPU
- **vLLM**: teacher labelling and student inference
- **LLM Compressor and llama.cpp**: W4A16 and GGUF quantization and evaluation

### Infrastructure

- **Modal**: GPU runs for quantization and serving benchmarks
- **Hugging Face Hub**: models, datasets and the demo Space
- **GitHub Actions and pytest**: CI on every pull request

---

## How to Contribute

New tasks, models and evaluations are welcome, and so are honest negative results.

1. Clone [the repository](https://github.com/mikan-research/mikan) and run `uv sync`
2. Check the setup with `uv run pytest -q`
3. Reproduce a published result without a GPU by following the [contributing guide](https://github.com/mikan-research/mikan/blob/master/CONTRIBUTING.md)
4. Comment on an issue to claim it, then open a PR that links it (`Closes #N`) and keeps to one change with tests

Results can be shared with the "Result report" issue template. Everyone taking part follows the [code of conduct](https://github.com/mikan-research/mikan/blob/master/CODE_OF_CONDUCT.md). Code is Apache-2.0, models are Apache-2.0, and datasets are CC-BY-4.0.
