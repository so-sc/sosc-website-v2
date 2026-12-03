---
title: Sagwa
description: CI/CD and observability for LLM and agentic systems. Run a golden dataset against any prompt, model, pipeline or agent, and fail the PR when quality regresses, the way a failing unit test would.
cover: ./cover.webp
date: 2026-08-18
techStack:
  - Python
  - Typer
  - SQLAlchemy
  - Alembic
  - RAGAS
  - Streamlit
  - GitHub Actions
  - pytest
maintainers:
  - Rajaykumar12
status: active
category: Research
tags:
  - llm
  - evaluation
  - agents
  - ci-cd
  - mlops
  - open-source
github: https://github.com/Rajaykumar12/sagwa
documentation: https://github.com/Rajaykumar12/sagwa/blob/main/README.md
community: false
---

# Sagwa

**CI/CD and observability for evaluating and continuously improving LLM and agentic systems.**

## Overview

Most teams ship LLM changes on vibes: tweak a prompt, skim five outputs, merge. Quality regresses silently, and there is no record of when or why. Sagwa is the missing test layer. You run a versioned golden dataset against any prompt, model, pipeline or agent, compare runs with real statistics, and **fail the PR when quality regresses**, the way a failing unit test would.

For agents, Sagwa evaluates what the agent _did_, not just what it answered. It stores every step, scores the trajectory, and names the root cause when cases fail.

It is aimed at developers who build RAG pipelines, classifiers, summarizers and multi-agent systems and want regressions caught in CI instead of in production. The project is in early alpha.

---

## It Catches Real Regressions

On HotpotQA, a plausible cost-cutting change (retrieve 1 paragraph instead of 3, and drop the "say I don't know" instruction) was caught by `sagwa diff`:

| Metric             | v1    | v2    | Δ          |
| ------------------ | ----- | ----- | ---------- |
| Exact match        | 0.489 | 0.149 | **−0.340** |
| RAGAS faithfulness | 0.630 | 0.300 | **−0.330** |
| ROUGE-L            | 0.549 | 0.329 | **−0.220** |

21 cases flipped from pass to fail, and none the other way. The same run shows why one metric is not enough: the LLM judge scored the _worse_ version **0.22 higher**, rewarding fluent but ungrounded answers. That is why Sagwa gates on several metrics at once.

On its reference multi-agent support bot, cutting the researcher-to-writer handoff to 150 characters dropped success from 6/8 to 1/8. `sagwa rootcause` classified all 7 failures as `HANDOFF` and cited the evidence, and the agent gate failed the change on tokens per successful task.

---

## Features

### Evaluate

- **Golden sets as code**: versioned JSONL files, reviewed like any other change
- **Adapters for any pipeline**: one small class wraps your real call; the pipeline lives in your own repo
- **Many metrics**: exact match, ROUGE-L, embedding similarity, RAGAS faithfulness and context metrics, an LLM judge, safety flags such as PII, and refusal-quality metrics
- **Resumable runs**: `--resume` re-runs only the cases an interrupted run missed

### Compare and Gate

- **Statistical diffs**: `sagwa diff` uses a paired bootstrap CI for continuous metrics and an exact McNemar's test for binary ones, and lists the cases that flipped
- **CI gates**: thresholds live in version-controlled YAML, and a metric that was configured but never computed fails the gate instead of being skipped
- **Baseline comparison**: each PR gates against the latest run on `main`, so the question is "is this PR worse than main?" rather than "does it clear a fixed number?"
- **Judge calibration**: Sagwa warns when you gate on a judge that has not been calibrated against human labels, and `--require-calibrated-judge` refuses to gate on one

### Agents

- **Trajectory metrics**: task success, tool-selection accuracy, retry and loop rates, handoff loss, and tokens per successful task
- **Root cause**: `sagwa rootcause` groups failing cases by cause (retry loop, lost handoff, wrong tool, skipped step) with evidence from each trajectory
- **Guarded improvement loop**: `sagwa improve` lets an LLM revise one prompt and keeps the revision only if it is a significant improvement
- **MCP server**: `sagwa mcp` lets a coding agent run, compare, gate and diagnose by itself

### Observe

- **Failure clustering**: groups failing cases with HDBSCAN and labels each cluster
- **Dashboard**: Streamlit trends for metrics, tokens, cost and latency across targets, with per-case drill-down and an agent trace viewer
- **GitHub Action**: posts the result as a PR comment and fails the check on a regression

---

## Tech Stack

### Core

- **Python 3.11+**: the CLI and evaluation engine
- **Typer**: command-line interface
- **Pydantic**: data models for cases, runs and configs
- **SQLAlchemy and Alembic**: run storage, SQLite by default and Postgres as a config change

### Metrics and Analysis

- **RAGAS and LangChain (Groq)**: reference-free RAG metrics and the LLM judge
- **sentence-transformers**: embedding similarity and clustering features
- **SciPy**: bootstrap confidence intervals and McNemar's test
- **HDBSCAN**: failure clustering
- **LangGraph**: orchestrates the `improve` workflow

### Tooling

- **Streamlit**: dashboard
- **MCP**: agent-facing tool server
- **GitHub Actions**: the reusable `Rajaykumar12/sagwa` action for CI gating
- **pytest**: test suite

---

## How to Contribute

1. Fork and clone [the repository](https://github.com/Rajaykumar12/sagwa)
2. Install it with the extras: `pip install -e ".[metrics,clustering,dashboard,dev]"`
3. Copy `.env.example` to `.env` and add a `GROQ_API_KEY` for the judge and RAGAS metrics
4. Run `alembic upgrade head` to create the database, then `pytest`
5. Try a run with `sagwa run --target stub --dataset golden_sets/example.jsonl`

Design decisions are recorded as ADRs under `docs/adr/`. The code is released under Apache-2.0.
