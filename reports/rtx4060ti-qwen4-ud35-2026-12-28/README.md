# Qwen4 Unsloth Dynamic v3.5 on an RTX 4060 Ti 16 GB

December 28, 2026. This round compares two Unsloth UD-IQ2_XXS files of Qwen4-35B-A3B on the public reflect and distill suites: the December 7 file and the Dynamic v3.5 file of December 28. It uses [AKM CLI 0.10.261213](https://github.com/itlackey/akm/releases/tag/v0.10.261213) and the runner and cases of [akm-eval `c1e66a44`](https://github.com/itlackey/akm-eval/tree/c1e66a44). The December 7 columns are the `qwen4` and `qwen4low` runs of the [RTX 4060 Ti round](../rtx4060ti-local-models-2026-12-26/README.md), on the same card, server build, server arguments and inputs (equal `assets_sha256` in each suite). See the [public ledger](https://itlackey.github.io/akm-eval/) for per-suite scores and links to the raw results.

**Result: with reasoning off, distill is a tie and v3.5 is better at leaving good metadata alone; with low reasoning, it wrote more rather than less.** The reasoning-off finding comes from three seeded runs per file at temperature 0.7. The low-reasoning figures are one run each.

Unsloth reports 10-20% less reasoning than other providers' quants. With low reasoning on these suites, v3.5 wrote 33% more output tokens than Unsloth's own earlier file on distill and 25% more on reflect.

**Read these first:**

- Two suites only. The temperature 0 tables are one run each, and the [seeded runs](#seeded-runs) show that gaps of nine cases there were mostly chance. The low-reasoning runs were not repeated.
- Unsloth's claim compares v3.5 with other providers. This round compares it with an earlier Unsloth file, so it does not test that claim directly.
- The seeded runs record `temperature: 0` in `summary.json`, because the harness sent 0 and a proxy replaced it with 0.7. Their labels contain `t07-s1` to `t07-s3`. They are not comparable with the temperature 0 runs.
- The low-reasoning files record `enableThinking: false`, but the model did reason; see [Reproduce](#reproduce).
- The ledger shows the same model name for both files. The v3.5 runs have `qwen4ud35` in their label, and the seeded December 7 runs `qwen4dec7`.

## Results at temperature 0

All 358 v3.5 cases were scored, with no failed model calls.

| Suite | Measure | Off, Dec 7 | Off, v3.5 | Low, Dec 7 | Low, v3.5 |
|---|---|---:|---:|---:|---:|
| Distill | good lessons | 25/40 | 16/40 | 22/40 | 20/40 |
|  | correct lesson updates | 7/40 | 16/40 | 17/40 | 11/40 |
|  | wrong lessons (lower is better) | 0/16 | 0/16 | 1/16 | 1/16 |
| Reflect | defects fixed | 37/40 | 38/40 | 33/40 | 30/40 |
|  | controls handled correctly | 27/40 | 31/40 | 33/40 | 35/40 |

"Off" and "Low" are the reasoning setting. Case by case:

| | Better with v3.5 | Worse with v3.5 |
|---|---:|---:|
| Distill, reasoning off | 14 | 14 |
| Distill, low reasoning | 12 | 20 |
| Reflect, reasoning off | 8 | 3 |
| Reflect, low reasoning | 5 | 6 |

## Seeded runs

Three runs per file and suite, reasoning off, temperature 0.7, top-p 0.8, top-k 20, with the same three seeds for both files. All 1,074 cases were scored.

| Suite | Measure | Dec 7, seeds 1-3 | Mean | v3.5, seeds 1-3 | Mean |
|---|---|---:|---:|---:|---:|
| Distill | good lessons (of 40) | 21, 22, 23 | 22.0 | 19, 21, 20 | 20.0 |
|  | correct lesson updates (of 40) | 12, 11, 13 | 12.0 | 12, 15, 15 | 14.0 |
|  | wrong lessons (of 16, lower is better) | 1, 0, 0 | 0.3 | 0, 0, 1 | 0.3 |
| Reflect | defects fixed (of 40) | 37, 36, 37 | 36.7 | 38, 38, 36 | 37.3 |
|  | controls handled correctly (of 40) | 25, 23, 27 | 25.0 | 34, 32, 30 | 32.0 |

- **Distill:** good lessons and correct updates together average 34 of 80 for both files.
- **Reflect:** v3.5's lowest controls score is above the December 7 file's highest. Over all 80 cases, 18 were right more often with v3.5 and 7 less often.
- **Variation:** between seeds, 41 of 99 distill cases changed result with the December 7 file and 35 with v3.5. On reflect it was 20 and 12 of 80.
- **Time:** v3.5 took 9.5-9.7 minutes on distill and 4.5 on reflect, against 9.8-9.9 and 4.6-4.7.

Three seeds is a small sample, and every run uses the same cases.

A partial repeat of v3.5 at temperature 0 (both suites with reasoning off, and 84 distill cases with low reasoning) gave the same results as the first run, so it is not published.

## Time and tokens at temperature 0

| | Off, Dec 7 | Off, v3.5 | Low, Dec 7 | Low, v3.5 |
|---|---:|---:|---:|---:|
| Distill, wall time | 10 min | 10 min | 27 min | 34 min |
| Reflect, wall time | 5 min | 5 min | 7 min | 8 min |
| Distill, mean time per call | 1.8 s | 1.7 s | 6.9 s | 8.7 s |
| Reflect, mean time per call | 1.5 s | 1.5 s | 3.3 s | 3.8 s |
| Distill, output tokens per call | 150 | 139 | 676 | 891 |
| Reflect, output tokens per call | 68 | 65 | 248 | 309 |

With low reasoning, 19 distill calls went over 2,000 tokens, against 10 with the December 7 file. The rest averaged 455 tokens against 398.

## Setup

- One NVIDIA RTX 4060 Ti 16 GB. A small embedding server for other work stayed loaded on the card; the evals did not use it.
- [UD-IQ2_XXS at revision `b068eecc`](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/tree/b068eeccbecff93347583944ec4d42bca763b8ce/UD-IQ2_XXS). Only the first shard changed: 12.40 GB (SHA-256 `ec9685f9…`) against 11.88 GB (`a3279790…`). The second shard is identical (`419b9385…`).
- llama.cpp b13719, MTP drafting with up to two tokens, 102,400-token context, two slots, q4_0 KV cache, repeat penalty 1.1, temperature 0 except in the seeded runs.
- One case at a time, complete default public corpora without `--limit`, isolated AKM state per test, AKM's native `Xenova/bge-small-en-v1.5` embedder.

## Limits

These are labeled public and synthetic cases, not a sample of anyone's real bundle. Only the smallest 2-bit file was tested, and only on reflect and distill.

## Reproduce

Use the runner commit above and `akm-cli@0.10.261213` as `AKM_BIN`, and point the model entry at your server. Pass `--corpus public --model <name> --concurrency 1 --semantic` to reflect and distill, and the reasoning setting through `--config-patch` (`none` or `low`):

```json
{"connections":{"default":{"reasoning_effort":"low"}}}
```

Low reasoning also needs the request rewrite described in the [RTX 4060 Ti round](../rtx4060ti-local-models-2026-12-26/README.md#reproduce).

For the seeded runs, put a proxy in front of the server that sets `temperature` 0.7, `top_p` 0.8, `top_k` 20 and `seed` to the run number times 100,000 plus the call number, and leaves the rest of the request alone. Qwen's recommended presence penalty was not set.

Server arguments, besides the model path, host and port:

```
--n-gpu-layers 99 --ctx-size 102400 --parallel 2 --kv-unified
--cache-type-k q4_0 --cache-type-v q4_0 --flash-attn on --cache-ram 0
--fit off --load-mode mmap --lazy-mode on
--override-tensor per_layer_token_embd=CPU --repeat-penalty 1.1 --jinja
--reasoning off --chat-template-kwargs '{"enable_thinking":false}'
--spec-type draft-mtp --spec-draft-n-max 2
```
