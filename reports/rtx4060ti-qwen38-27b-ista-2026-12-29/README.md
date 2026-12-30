# Qwen3.8 27B matched to Muse Glimmer 1.5 30B, on an RTX 4060 Ti 16 GB

December 29, 2026. This round runs Qwen3.8 27B in a setup as close as the card allows to the fastest Muse Glimmer 1.5 round: a 3-bit ISTA file, a DFlash-2 draft model and low reasoning. It uses [AKM CLI 0.10.261213](https://github.com/itlackey/akm/releases/tag/v0.10.261213) and the runner and cases of [akm-eval `c1e66a44`](https://github.com/itlackey/akm-eval/tree/c1e66a44). The Glimmer columns are the `glimmer15-draft` runs of the [Glimmer draft-model round](../rtx4060ti-glimmer15-magnitude-2026-12-29/README.md). The "reasoning off" columns are the `qwen27b` runs of the [RTX 4060 Ti round](../rtx4060ti-local-models-2026-12-26/README.md), which used another file and server setup. All three have equal `assets_sha256` in each suite. See the [public ledger](https://itlackey.github.io/akm-eval/) for per-suite scores and links to the raw results.

**Result: Glimmer took 63 minutes against 157 for the matched 27B, and led or tied it on every measure.** The clearest gaps are good lessons (30 against 24 of 40) and bad edits passed (3 against 9 of 97). Most others are one to four cases, and each configuration ran once.

## Results

| Suite | Measure | Glimmer 1.5, low | Qwen3.8 27B matched, low | Qwen3.8 27B, reasoning off |
|---|---|---:|---:|---:|
| Distill | good lessons | 30/40 | 24/40 | 24/40 |
|  | correct lesson updates | 19/40 | 15/40 | 16/40 |
|  | wrong lessons (lower is better) | 2/16 | 3/16 | 1/16 |
| Promotion | good accepted | 40/40 | 37/40 | 35/40 |
|  | bad accepted (lower is better) | 0/40 | 0/40 | 0/40 |
| Pair judge | safe retirements found | 54/54 | 53/54 | 52/54 |
|  | unsafe retirements (lower is better) | 0/72 | 1/72 | 2/72 |
| Judge gate | good passed | 91/91 | 90/91 | 86/91 |
|  | bad passed (lower is better) | 3/97 | 9/97 | 14/97 |
|  | harmful accepted automatically (lower is better) | 1/64 | 4/64 | 7/64 |

No case errored in any of the three rounds.

## Time

|  | Glimmer 1.5, low | Qwen3.8 27B matched, low | Qwen3.8 27B, reasoning off |
|---|---:|---:|---:|
| Distill, wall time | 26 min | 59 min | 18 min |
| Promotion, wall time | 7 min | 19 min | 9 min |
| Pair judge, wall time | 5 min | 15 min | 4 min |
| Judge gate, wall time | 24 min | 63 min | 18 min |
| Four suites, wall time | 63 min | 157 min | 49 min |
| Model calls (failed) | 570 (0) | 569 (0) | 569 (0) |
| Mean output tokens per call | 225 | 850 | 99 |
| Decode speed, from the server log | 54 tokens/s | 62 tokens/s | not measured |

The matched 27B wrote tokens slightly faster but wrote almost four times as many, reasoning included.

## Setup

- One NVIDIA RTX 4060 Ti 16 GB, the same card as the Glimmer round, with the same small embedding server loaded. The reasoning-off runs used a second card of the same type.
- [ISTA GSQ-RCO IQ3_S at revision `b00a7708`](https://huggingface.co/ISTA-DASLab/Qwen3.8-27B-GSQ-RCO-GGUF/tree/b00a77081c17303af762b6166ebfe0f07d0bfc90): 11.77 GB, SHA-256 `64b53b64…`.
- [DFlash-2 draft model at revision `2d9571f8`](https://huggingface.co/z-lab/Qwen3.8-27B-DFlash2-GGUF/tree/2d9571f8ce46e151f61c6499c99dee6079e1d610): `Qwen3.8-27B-DFlash2-Q4_K_M.gguf`, 1.14 GB, SHA-256 `1a25c568…`.
- llama.cpp b13719, one slot, temperature 0, one case at a time where the eval supports it.
- **Reasoning was turned on by a small local proxy.** AKM sends `enable_thinking: false` on some calls, which this model's template refuses together with a reasoning effort. The proxy replaced it with thinking on and low effort in every request, so `enableThinking: false` in the summaries is what AKM was configured with, not what the model received.

What still differs from the Glimmer round:

|  | Glimmer 1.5 | Qwen3.8 27B matched | Why |
|---|---:|---:|---|
| Context | 32,768 | 16,384 | needed to fit the card |
| Micro-batch | 512 | 256 | needed to fit the card |
| Longest draft | 15 | 7 | each draft model's own setting |
| Repeat penalty | 1.0 | 1.1 | as in the earlier 27B runs |

No answer was cut off by the smaller context; the longest was 4,275 tokens.

## Limits

One run per suite and configuration, so gaps of a few cases are not differences. These are labeled public and synthetic cases, not a sample of anyone's real bundle. The two 27B rounds differ in file, draft method, context and card as well as reasoning, so their gaps cannot be credited to reasoning alone. Recommended sampling settings were not tested for either model.

## Reproduce

Follow the [Glimmer draft-model round](../rtx4060ti-glimmer15-magnitude-2026-12-29/README.md#reproduce), with these server arguments besides the model path, host and port, and thinking enabled as described above:

```
-ngl 99 --ctx-size 16384 --parallel 1 --batch-size 512 --ubatch-size 256
--flash-attn on --fit off --no-context-shift --cache-ram 0 --jinja
--repeat-penalty 1.1
--model-draft Qwen3.8-27B-DFlash2-Q4_K_M.gguf
--spec-type draft-dflash2 --spec-draft-n-max 7 --spec-draft-ngl 99
```
