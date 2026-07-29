---
status: draft
created: 2026-07-29
last_updated: 2026-07-29
---

# Vietnamese ASR Benchmark Bootstrap

## Summary

Create a local-first Python harness that evaluates Vietnamese ASR models with equivalent manifests, declared decoding settings, versioned text-normalization profiles, and reproducible per-run artifacts. The first supported evaluation path is batch transcription; streaming is added only after the adapter contract and batch outputs are stable.

Success means a contributor can run a fake adapter against a committed fixture manifest and obtain complete, deterministic artifacts; then add a real model through an isolated adapter without changing scoring or runner code.

### GOAL-001: Establish the benchmark core

| ID | Task | Done | Date |
|---|---|---|---|
| TASK-001 | Create the Python package, `pyproject.toml`, lockfile workflow, formatter/linter/type-checker configuration, and a CLI entry point named `asr-bench`. | | |
| TASK-002 | Define Pydantic or dataclass schemas for experiment config, model metadata, manifest rows, prediction rows, events, and run metadata. Validate schemas at the CLI boundary. | | |
| TASK-003 | Implement JSONL manifest loading with stable IDs, relative audio-path resolution, duplicate-ID rejection, required-field errors, and a content checksum. | | |
| TASK-004 | Implement artifact writing to `results/<run_id>/` with atomic metadata writes and a deterministic config digest. | | |

### GOAL-002: Make scoring comparable

| ID | Task | Done | Date |
|---|---|---|---|
| TASK-005 | Implement named, versioned Vietnamese normalization profiles. Start with `strict-v1` (Unicode normalization and whitespace only) and `wer-v1` (explicit punctuation/case rules); preserve raw text. | | |
| TASK-006 | Implement deterministic WER and CER scoring with per-sample edit counts and aggregate/per-slice metrics. Define tokenization in the profile rather than in adapters. | | |
| TASK-007 | Add fixtures covering diacritics, punctuation, numerals, English code-switching, empty output, and transcript variants; unit-test each profile and metric. | | |

### GOAL-003: Isolate model integrations

| ID | Task | Done | Date |
|---|---|---|---|
| TASK-008 | Define `AsrAdapter` and capability metadata for batch and streaming transcription, timestamps, language control, device, precision, model ID, and immutable revision. | | |
| TASK-009 | Implement a fake adapter used by all runner integration tests; it must emulate deterministic success and explicit per-item failure. | | |
| TASK-010 | Add the first real adapter only after selecting a model with verified weights, license, and installation procedure. Start with one CPU-capable ONNX/sherpa-onnx candidate or another model justified in the experiment config. | | |
| TASK-011 | Add adapter contract tests using mocked provider backends, including absent optional dependencies and no silent fallback behavior. | | |

### GOAL-004: Run and report a benchmark

| ID | Task | Done | Date |
|---|---|---|---|
| TASK-012 | Implement `asr-bench validate` and `asr-bench run`; add `--dry-run`, `--max-samples`, explicit `--device`, and explicit `--precision`. | | |
| TASK-013 | Record per-utterance inference wall time, audio duration, error, raw output, normalized output, optional timestamps, and decoding settings. | | |
| TASK-014 | Aggregate WER, CER, failure count, latency p50/p95, throughput, and RTF. Exclude failed samples from duration-based performance totals while reporting their IDs/count. | | |
| TASK-015 | Add a report generator that consumes only a completed result directory and refuses incomparable runs unless the user overrides the check. | | |

### GOAL-005: Add streaming without changing batch results

| ID | Task | Done | Date |
|---|---|---|---|
| TASK-016 | Define chunk size, finalization rules, and latency measurement semantics in the streaming experiment schema. | | |
| TASK-017 | Implement streaming orchestration and fake-adapter tests for partial/final events, including empty final output and mid-stream failure. | | |
| TASK-018 | Add streaming support to a real adapter whose provider API exposes incremental recognition; declare unsupported capability for all others. | | |

## Test Plan

Run unit, adapter-contract, and fake-adapter integration tests on every change. Before using a real model result in a report, run `asr-bench validate`, a bounded run with `--max-samples`, then the full manifest run. Archive the generated `run.json` with every published comparison.

## Assumptions

- Python is the implementation language because the candidate ASR ecosystems are Python-first; the package manager should be `uv` unless repository constraints later require another tool.
- Raw audio and weights remain local or in user-configured storage; Git tracks only metadata, fixtures, configs, and curated reports.
- The initial benchmark uses user-provided VIVOS/FLEURS-compatible manifests rather than automating dataset downloads, because redistribution and gated-access terms vary.
- Published values in `vietnamese-tts-asr-models-2026.md` are background research, not locally reproduced scores.
