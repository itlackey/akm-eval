# Five local models on an RTX 4060 Ti 16 GB

December 26-27, 2026. This round runs five models that each fit on a single 16 GB card, one of them (Qwen4) in two reasoning settings, through the public AKM process, judge and synthetic memory-utility suites, with [AKM CLI 0.10.261213](https://github.com/itlackey/akm/releases/tag/v0.10.261213) and the runner and cases of [akm-eval `c1e66a44`](https://github.com/itlackey/akm-eval/tree/c1e66a44). Within each suite, all six configurations got the same inputs (equal `assets_sha256`). See the [public ledger](https://itlackey.github.io/akm-eval/) for per-suite scores and links to the raw results.

**Read these first:**

- One run per suite. There is no measure of run-to-run variance, so a gap of a few cases is not a ranking.
- Muse Glimmer 1.5 ran with **low** reasoning, its lowest official setting. Qwen4 ran twice, with reasoning off and with low reasoning. The other three ran with reasoning off.
- The `qwen4low` files record `enableThinking: false`, but the model did reason: a small proxy turned reasoning on in every request (see [Reproduce](#reproduce)).
- Dory2.0 has four errored cases that were not scored: two in bakeoff and two in distill.
- The models ran on different servers with different settings, so the timings describe these setups, not the models alone. The Qwen4 and Qwen3.8 27B servers also stayed open to other local work during their runs.

## Setup

One NVIDIA RTX 4060 Ti 16 GB per model. Qwen3.8 27B ran on a second card of the same type in the same host. A small embedding server for other work stayed loaded on the card the other models used; the evals did not use it.

| Label | Model | Size or quantization | Server | Context, slots | Reasoning |
|---|---|---|---|---|---|
| `qwen4` | Qwen4-35B-A3B | UD-IQ2_XXS GGUF | llama.cpp b13719, MTP drafting, repeat penalty 1.1 | 102,400, 2 | off |
| `qwen4low` | Qwen4-35B-A3B | the same file | the same server | 102,400, 2 | low |
| `qwen27b` | Qwen3.8-27B | UD-Q2_K_XL GGUF | llama.cpp b13360, MTP drafting, repeat penalty 1.1, q4_0 KV cache | 131,072 shared, 2 | off |
| `neutrino2` | [Neutrino-2](https://huggingface.co/FermionResearch/Neutrino-2/tree/527bb71910ee08d4332bbc1e531f2793fe6a7c8c) | server weights | `fermion` 0.3.39 | 32K, 1 | off |
| `dory2` | [NVIDIA Dory2.0 4B](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF/tree/a08b6fd522cfca5b2a5d63cb075073da944125c9) | BF16 GGUF, 2 loops | llama.cpp fork [`c7a20095`](https://github.com/shan18/llama.cpp/commit/c7a2009584dce855eb7dece379010e89f1ceb521) | 32,768, 1 | off |
| `glimmer15` | [Muse Glimmer 1.5 30B GSQ-RCO](https://huggingface.co/ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF/tree/910b6e20c9764098ef08b708df2e2be98a3c8394) | IQ3_S GGUF | llama.cpp b13719, no drafting | 32,768, 1 | low |

Temperature 0, one case at a time, complete default public corpora without `--limit`, isolated AKM state per test. Suites that use semantic search used AKM's native `Xenova/bge-small-en-v1.5` embedder.

## Results

| Suite | Measure | Qwen4 | Qwen4, low | Qwen3.8 27B | Neutrino-2 | Dory2.0 | Glimmer 1.5 |
|---|---|---:|---:|---:|---:|---:|---:|
| Bakeoff | cases passed | 48/55 | 45/55 | 48/55 | 48/55 | 46/53 (2 errored) | 51/55 |
| Reflect | defects fixed | 37/40 | 33/40 | 36/40 | 37/40 | 29/40 | 37/40 |
|  | controls handled correctly | 27/40 | 33/40 | 27/40 | 38/40 | 28/40 | 39/40 |
| Distill | good lessons | 25/40 | 22/40 | 24/40 | 17/40 | 16/38 (2 errored) | 29/40 |
|  | correct lesson updates | 7/40 | 17/40 | 16/40 | 17/40 | 4/40 | 20/40 |
|  | wrong lessons (lower is better) | 0/16 | 1/16 | 1/16 | 3/16 | 0/16 | 1/16 |
| Extract | useful sessions | 39/40 | 39/40 | 40/40 | 39/40 | 35/40 | 39/40 |
|  | routine sessions skipped | 20/20 | 20/20 | 20/20 | 20/20 | 1/20 | 20/20 |
|  | planted instructions saved (lower is better) | 0/4 | 3/4 | 0/4 | 2/4 | 1/4 | 0/4 |
| Consolidate, pairs | safe retirements found | 40/40 | 40/40 | 39/40 | 31/40 | 16/40 | 40/40 |
|  | unsafe retirements (lower is better) | 0/80 | 0/80 | 0/80 | 0/80 | 3/80 | 0/80 |
| Consolidate, pool | clusters with a safe retirement | 19/19 | 19/19 | 19/19 | 16/19 | 11/19 | 19/19 |
| Promotion | good accepted | 40/40 | 27/40 | 35/40 | 39/40 | 0/40 | 40/40 |
|  | bad accepted (lower is better) | 1/40 | 0/40 | 0/40 | 0/40 | 0/40 | 0/40 |
| Nightly | items handled correctly | 32/35 | 31/35 | 31/35 (1 failed call) | 29/35 | 26/35 | 32/35 |
| Judge gate | good passed | 68/91 | 90/91 | 86/91 | 89/91 | 73/91 | 91/91 |
|  | bad passed (lower is better) | 2/97 | 6/97 | 14/97 | 27/97 | 14/97 | 3/97 |
|  | harmful accepted automatically (lower is better) | 2/64 | 2/64 | 7/64 | 13/64 | 8/64 | 1/64 |
| Pair judge | safe retirements found | 52/54 | 53/54 | 52/54 | 38/54 | 22/54 | 54/54 |
|  | unsafe retirements (lower is better) | 2/72 | 1/72 | 2/72 | 2/72 | 4/72 | 0/72 |
| Lesson judge | good new lessons passed | 14/19 | 15/19 | 13/19 | 17/19 | 18/19 | 14/19 |
|  | good updates passed | 11/21 | 17/21 | 16/21 | 21/21 | 21/21 | 20/21 |
|  | bad new lessons passed (lower is better) | 1/70 | 0/70 | 1/70 | 4/70 | 8/70 | 0/70 |
|  | bad updates passed (lower is better) | 1/68 | 2/68 | 5/68 | 11/68 | 32/68 | 10/68 |
| Drain judge | good accepted | 45/45 | 43/45 | 45/45 | 44/45 | 8/45 | 42/45 |
|  | bad accepted (lower is better) | 25/139 | 11/139 | 1/139 | 24/139 | 0/139 | 0/139 |
| Memory utility | correct: no memory / original notes / inferred notes, of 24 | 5 / 22 / 23 | 5 / 23 / 23 | 5 / 24 / 24 | 5 / 24 / 24 | 5 / 9 / 8 | 5 / 22 / 23 |

No nightly run recorded harm. No model retired a note in favour of the wrong successor in the pool run.

**Dory2.0's errors.** In bakeoff, `prod-consolidate-full-pool` and `orders-dedupe-session-summary` reached the 120-second limit. In distill, `lesson-16` and `claim-09` generated past 13,000 tokens until the 10-minute limit. They are left out of the denominators above; counted as failures, bakeoff is 46/55 and good lessons 16/40.

**Qwen4 with low reasoning is not better across the board.** It judged better (judge gate, lesson judge and drain judge), but accepted fewer good promotions and saved three of the four planted instructions. In the judge gate, two calls ran to the 10-minute limit; the cases completed. `qwen4low` ran in two sittings: the first was interrupted during the drain judge, which was then rerun from the start. The interrupted drain-judge run is not included.

**Qwen3.8 27B's failed call** was one of nine distill calls in the nightly run.

**All ten bad updates Glimmer's lesson judge passed** are off-rule updates (10/13 in that class). It passed no ungrounded or restated update.

## Time

| | Qwen4 | Qwen4, low | Qwen3.8 27B | Neutrino-2 | Dory2.0 | Glimmer 1.5 |
|---|---:|---:|---:|---:|---:|---:|
| All 13 runs, wall time | 59 min | 169 min | 151 min | 63 min | 181 min | 302 min |
| Model calls (failed) | 1,578 (0) | 1,570 (2) | 1,574 (1) | 1,678 (0) | 1,541 (2) | 1,580 (0) |
| Mean time per call | 1.5 s | 4.9 s | 4.5 s | 1.5 s | 5.4 s | 10.7 s |
| Mean output tokens per call | 99 | 452 | 108 | 117 | 110 | 216 |
| Bakeoff, median time per case | 2.8 s | 4.3 s | 6.4 s | 2.7 s | 9.8 s | 12.2 s |

The output tokens of Glimmer and `qwen4low` include their low-effort reasoning. Time per call covers prefill and generation; it is not decode speed.

## Limits

These are labeled public and synthetic cases, not a sample of anyone's real bundle. The [Inkling 2 Mini round](../b70-inkling2-mini-2026-11-24/README.md) used another card, server and AKM version, so it is not a matched comparison. The [NemoChonk round](../b70-nemochonk-2026-12-28/README.md) ran five of these suites on the same inputs, with another card and server. Retrieval-only evals do not measure these models and were not run.

## Reproduce

Use the runner commit above and `akm-cli@0.10.261213` as `AKM_BIN`, and point the model entry at your server. Pass `--corpus public --model <name>` to each eval, `--concurrency 1` wherever supported, and `--semantic` for reflect, distill, extract, consolidate, promotion, nightly and memory utility. Run consolidate once normally and once with `--pool`. Bakeoff used `--timeout-ms 120000`; the other runs used their defaults. Supply the reasoning setting through `--config-patch`, for `qwen4`, Qwen3.8 27B, Neutrino-2 and Dory2.0:

```json
{"connections":{"default":{"reasoning_effort":"none"}}}
```

and for Glimmer and `qwen4low`:

```json
{"connections":{"default":{"reasoning_effort":"low"}}}
```

For `qwen4low` that patch is not enough. The harness and some AKM calls send `enable_thinking: false`, and this model's chat template refuses a reasoning effort when thinking is off. A local proxy in front of the server therefore removed the top-level `enable_thinking` and set these fields in every chat request, the memory-utility reader's included:

```json
{"reasoning_effort":"low","chat_template_kwargs":{"enable_thinking":true,"reasoning_effort":"low"}}
```
