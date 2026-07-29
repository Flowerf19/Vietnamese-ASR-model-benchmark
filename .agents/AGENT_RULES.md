# Agent Rules

## Scope

Build only Vietnamese ASR benchmarking capabilities. Exclude text-to-speech, voice cloning, speech synthesis, model training, data collection, and production API serving unless the project scope changes explicitly.

## Reproducibility Rules

- Pin model identifiers to an immutable revision or commit when the provider supports it.
- Record the resolved model revision, configuration digest, manifest checksum, package versions, and hardware metadata in every run.
- Keep raw datasets, model weights, access tokens, and generated results out of Git.
- Do not compare metrics that use different manifests or normalization profiles without labelling them as non-comparable.

## Adapter Rules

- Implement one shared `AsrAdapter` protocol with `load`, `transcribe_batch`, `transcribe_stream`, and `close` capabilities.
- Declare capabilities such as streaming, timestamps, language selection, and GPU requirement in adapter metadata.
- Keep provider SDK imports inside the applicable adapter. A missing optional dependency must produce a direct, actionable error.
- Return raw hypotheses from adapters. Vietnamese text normalization happens only in the evaluation layer.
- Never silently fall back to another model, decoder, device, precision, or language.

## Evaluation Rules

- Preserve the original reference and raw prediction in `predictions.jsonl`.
- Record normalised reference/prediction and the exact scoring profile used for every scored item.
- Report WER and CER. Report both standard WER and a Vietnamese-aware profile only when their rules are versioned and named.
- Treat invalid audio, inference failures, and missing hypotheses as explicit failures; report the count and IDs instead of excluding them.
- Compute real-time factor as total inference wall time divided by total successfully processed audio duration.

## Data and License Rules

- Add a manifest metadata file before adding any dataset split, including source URL, split definition, language, license, and redistribution restrictions.
- Do not download gated datasets/models without an explicit command and documented authentication requirement.
- Before classifying a model as commercial-safe, verify the exact model-weight license and its revision; base-model licensing alone is insufficient.

## Verification

Before a change is complete, run the narrowest available test or static check for the edited area. New adapters require a contract test with a mocked backend; scoring changes require deterministic fixture tests; runner changes require a small fixture manifest end-to-end test.
