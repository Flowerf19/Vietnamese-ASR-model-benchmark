# Testing Guide

The repository is currently documentation-only. The commands below define the intended validation surface once the implementation plan is approved.

## Test Layers

| Layer | Location | What it protects |
|---|---|---|
| Unit | `tests/unit/` | Vietnamese normalization, tokenization, WER/CER, config and manifest validation |
| Adapter contract | `tests/adapters/` | Capability declarations, raw hypothesis preservation, optional dependency errors, batch/streaming response mapping |
| Integration | `tests/integration/` | Runner outputs for a small committed fixture manifest and fake adapter |
| Smoke | `tests/smoke/` | Opt-in execution against a downloaded model and local audio; never required in the default test suite |

## Required Fixtures

Use short, redistributable Vietnamese WAV fixtures in `tests/fixtures/audio/`. Include references with diacritics, punctuation, numerals, English code-switching, and intentional transcript variants. Tests must not depend on network downloads, GPUs, private tokens, or model hubs.

## Intended Commands

```bash
uv run pytest tests/unit tests/adapters tests/integration
uv run ruff check src tests
uv run mypy src
```

The future `asr-bench run` command should accept `--dry-run` to validate a config and manifest without loading a model, and `--max-samples N` for a bounded functional check. CI must run unit, adapter-contract, and fake-adapter integration tests only.

## Acceptance Conditions

- A fixture run writes valid `run.json`, `predictions.jsonl`, `metrics.json`, and `events.jsonl`.
- The same inputs, fake adapter, and scoring profile produce byte-stable metrics.
- A corrupt audio path produces an explicit failure record and does not corrupt aggregate counts.
- Model adapters are tested without downloading their model weights.
