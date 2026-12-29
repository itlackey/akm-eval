# Looped Qwen4 on an RTX 4060 Ti 16 GB

December 28, 2026. This round runs [Looped Qwen4](https://github.com/internet-projects/looped-qwen4), an adapter that sends each token through the middle layers of Qwen4-35B-A3B more than once, on the public reflect and distill suites. It uses [AKM CLI 0.10.261213](https://github.com/itlackey/akm/releases/tag/v0.10.261213) and the runner and cases of [akm-eval `c1e66a44`](https://github.com/itlackey/akm-eval/tree/c1e66a44). The unlooped columns are the `qwen4` and `qwen4low` runs of the [RTX 4060 Ti round](../rtx4060ti-local-models-2026-12-26/README.md), on the same model file and the same inputs (equal `assets_sha256` in each suite). See the [public ledger](https://itlackey.github.io/akm-eval/) for per-suite scores and links to the raw results.

**Result: no measurable accuracy gain, about twice the wall time, and no dependable token saving.**

**Read these first:**

- Two suites, one run each. There is no measure of run-to-run variance, so a gap of a few cases is not a difference.
- The adapter ran at `--loop 3` (three passes over layers 12-27), its default. Two passes were not tested.
- **The time gap is not the cost of looping alone.** The unlooped runs used MTP drafting, which this adapter does not support, and a newer llama.cpp with a larger context and two slots.
- `summary.json` of the low-reasoning distill run understates its output tokens. One call ran to the 10-minute limit at about 24,000 tokens and is not in the average. The figures below add it back.
- The low-reasoning files record `enableThinking: false`, but the model did reason; see [Reproduce](#reproduce).

## Results

All 358 cases were scored. One of the 584 model calls failed (the 10-minute limit above); its case, `upd-20`, counts as missed. The unlooped low-reasoning run also got that case wrong.

| Suite | Measure | Off | Off, looped | Low | Low, looped |
|---|---|---:|---:|---:|---:|
| Distill | good lessons | 25/40 | 24/40 | 22/40 | 23/40 |
|  | correct lesson updates | 7/40 | 9/40 | 17/40 | 16/40 |
|  | wrong lessons (lower is better) | 0/16 | 1/16 | 1/16 | 1/16 |
| Reflect | defects fixed | 37/40 | 37/40 | 33/40 | 33/40 |
|  | controls handled correctly | 27/40 | 26/40 | 33/40 | 32/40 |

"Off" and "Low" are the reasoning setting. Case by case, gains and losses cancel out:

| | Better when looped | Worse when looped |
|---|---:|---:|
| Distill, reasoning off | 9 | 9 |
| Distill, low reasoning | 11 | 11 |
| Reflect, reasoning off | 6 | 7 |
| Reflect, low reasoning | 2 | 3 |

## Time and tokens

| | Off | Off, looped | Low | Low, looped |
|---|---:|---:|---:|---:|
| Distill, wall time | 10 min | 19 min | 27 min | 54 min |
| Reflect, wall time | 5 min | 7 min | 7 min | 14 min |
| Distill, mean time per call | 1.8 s | 4.3 s | 6.9 s | 11.4 s |
| Reflect, mean time per call | 1.5 s | 3.4 s | 3.3 s | 8.3 s |
| Distill, output tokens per call | 150 | 147 | 676 | about 570 |
| Reflect, output tokens per call | 68 | 71 | 248 | 286 |

The time per call leaves out the call that hit the limit; the wall time includes it.

The distill saving with low reasoning, about 13% of all output tokens, comes from fewer very long answers: 3 calls over 2,000 tokens against 10. The calls under 2,000 tokens averaged 381 against 398. A few long calls decide the total, so one run cannot show whether the saving is real. On reflect the looped model wrote more.

In short manual requests this build decoded about 75 tokens per second at one pass and 44 at three, both without drafting. Three passes used 350 MiB more VRAM than one.

## Setup

- One NVIDIA RTX 4060 Ti 16 GB. A small embedding server for other work stayed loaded on the card; the evals did not use it.
- Qwen4-35B-A3B UD-IQ2_XXS GGUF (the December 7 file, first shard SHA-256 `a3279790…`), with the adapter file [`looped-qwen4-loop.gguf`](https://huggingface.co/netprojects/Looped-Qwen4) (SHA-256 `a9388bb7…`). LoopCD was off, the file's default.
- llama.cpp [`4066b9d`](https://github.com/ggml-org/llama.cpp/commit/4066b9d406ec1dd4f82809cd735f515adca607ce) with the project's `qwen4exp-loop.patch` (SHA-256 `d325ae42…`), built from source for CUDA.
- 32,768-token context, one slot, q4_0 KV cache, repeat penalty 1.1, no drafting, temperature 0.
- One case at a time, complete default public corpora without `--limit`, isolated AKM state per test, AKM's native `Xenova/bge-small-en-v1.5` embedder.

## Limits

These are labeled public and synthetic cases, not a sample of anyone's real bundle. The model file is a 2-bit quantization; the adapter may behave differently on larger ones. Only reflect and distill were run.

## Reproduce

Use the runner commit above and `akm-cli@0.10.261213` as `AKM_BIN`, and point the model entry at your server. Pass `--corpus public --model <name> --concurrency 1 --semantic` to reflect and distill, and the reasoning setting through `--config-patch` (`none` or `low`):

```json
{"connections":{"default":{"reasoning_effort":"low"}}}
```

Low reasoning also needs the request rewrite described in the [RTX 4060 Ti round](../rtx4060ti-local-models-2026-12-26/README.md#reproduce).

Server arguments, besides the model path, host and port:

```
--loop-file looped-qwen4-loop.gguf --loop 3
--n-gpu-layers 99 --ctx-size 32768 --parallel 1 --kv-unified
--cache-type-k q4_0 --cache-type-v q4_0 --flash-attn on --cache-ram 0
--fit off --load-mode mmap --lazy-mode on
--override-tensor per_layer_token_embd=CPU --repeat-penalty 1.1 --jinja
```

The reasoning-off runs also passed `--reasoning off --chat-template-kwargs '{"enable_thinking":false}'`.
