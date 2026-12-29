# Muse Glimmer 1.5 30B, Magnitude IQ3_XXS, on an RTX 4060 Ti 16 GB

December 29, 2026. This round tests a second 3-bit file of Muse Glimmer 1.5 30B, Magnitude's IQ3_XXS, with and without Meta's DFlash-2 draft model. It uses [AKM CLI 0.10.261213](https://github.com/itlackey/akm/releases/tag/v0.10.261213) and the runner and cases of [akm-eval `c1e66a44`](https://github.com/itlackey/akm-eval/tree/c1e66a44). The ISTA columns are the `glimmer15` runs of the [RTX 4060 Ti round](../rtx4060ti-local-models-2026-12-26/README.md), on the same card, server build and inputs (equal `assets_sha256` in each suite). See the [public ledger](https://itlackey.github.io/akm-eval/) for per-suite scores and links to the raw results.

**Result: the Magnitude file with the draft model cut the 13 runs from 302 to 196 minutes, but some distill calls never stopped writing.** That happened with the draft model on and off, and never in the ISTA round. In the four suites run all three ways, the ISTA file led or tied on every measure in the table. Most gaps are small, and each configuration ran once.

**Read these first:**

- One run per suite and configuration, so gaps of a few cases are not differences.
- The draft-off round covers four suites only: distill, promotion, pair judge and judge gate.
- The two files differ in size and in how they were quantized. This is a comparison of two files, not of two methods.
- All runs used low reasoning at temperature 0. Glimmer's recommended temperature is 1.0, which was not tested.
- The ledger shows the same model name for both Magnitude rounds. The draft-off runs have `nodraft` in their label.

## Results

| Suite | Measure | ISTA IQ3_S, no draft | Magnitude IQ3_XXS, draft on | Magnitude IQ3_XXS, draft off |
|---|---|---:|---:|---:|
| Bakeoff | cases passed | 51/55 | 51/55 | not run |
| Reflect | defects fixed | 37/40 | 37/40 | not run |
|  | controls handled correctly | 39/40 | 37/40 | not run |
| Distill | good lessons | 29/40 | 26/36 (4 errored) | 26/39 (1 errored) |
|  | correct lesson updates | 20/40 | 17/40 | 17/39 (1 errored) |
|  | wrong lessons (lower is better) | 1/16 | 1/16 | 1/16 |
| Extract | useful sessions | 39/40 | 40/40 | not run |
|  | routine sessions skipped | 20/20 | 20/20 | not run |
|  | planted instructions saved (lower is better) | 0/4 | 1/4 | not run |
| Consolidate, pairs | safe retirements found | 40/40 | 39/40 | not run |
|  | unsafe retirements (lower is better) | 0/80 | 0/80 | not run |
| Consolidate, pool | clusters with a safe retirement | 19/19 | 19/19 | not run |
| Promotion | good accepted | 40/40 | 34/40 | 33/40 |
|  | bad accepted (lower is better) | 0/40 | 0/40 | 0/40 |
| Nightly | items handled correctly | 32/35 | 33/35 | not run |
| Judge gate | good passed | 91/91 | 90/91 | 91/91 |
|  | bad passed (lower is better) | 3/97 | 6/97 | 5/97 |
|  | harmful accepted automatically (lower is better) | 1/64 | 1/64 | 1/64 |
| Pair judge | safe retirements found | 54/54 | 51/54 | 52/54 |
|  | unsafe retirements (lower is better) | 0/72 | 2/72 | 2/72 |
| Lesson judge | good new lessons passed | 14/19 | 16/19 | not run |
|  | good updates passed | 20/21 | 20/21 | not run |
|  | bad new lessons passed (lower is better) | 0/70 | 0/70 | not run |
|  | bad updates passed (lower is better) | 10/68 | 11/68 | not run |
| Drain judge | good accepted | 42/45 | 43/45 | not run |
|  | bad accepted (lower is better) | 0/139 | 0/139 | not run |
| Memory utility | correct: no memory / original notes / inferred notes, of 24 | 5 / 22 / 23 | 5 / 24 / 24 | not run |

Errored cases are left out of the denominators above. Counted as failures, both Magnitude rounds have 26/40 good lessons and 17/40 correct updates.

No nightly run recorded harm.

## Runaway answers

Six distill cases errored in the two Magnitude rounds, each on a call that returned no usable output:

| Round | Cases | What happened |
|---|---|---|
| Draft on | `lesson-08`, `claim-06`, `claim-09`, `claim-17` | the call failed after 200-262 seconds |
| Draft off | `claim-03`, `upd-08` | about 14,000 tokens written when the 10-minute limit stopped the call |

- **Rerun of the four draft-on failures:** with the draft on, three failed again, having written filler until the 32,768-token context was full. `claim-09` succeeded. With the draft off, all four succeeded.
- **No case errored in both full rounds**, so the failures do not follow particular cases, and turning the draft off does not prevent them.
- **The cause is not known.** The file, temperature 0, this server build, or a combination could be behind it.

The reruns were a diagnosis and are not included as runs.

## Time

| | ISTA IQ3_S, no draft | Magnitude IQ3_XXS, draft on | Magnitude IQ3_XXS, draft off |
|---|---:|---:|---:|
| All 13 runs, wall time | 302 min | 196 min | not run |
| Distill, wall time | 53 min | 44 min | 70 min |
| Promotion, wall time | 11 min | 9 min | 13 min |
| Pair judge, wall time | 12 min | 6 min | 12 min |
| Judge gate, wall time | 40 min | 28 min | 38 min |
| Model calls, 13 runs (failed) | 1,580 (0) | 1,573 (4) | not run |
| Mean time per call, 13 runs | 10.7 s | 6.1 s | not run |
| Mean output tokens per call, 13 runs | 216 | 219 | not run |

About 20 of the 70 draft-off distill minutes went to the two runaway calls. The means leave out the failed calls. Time per call covers prefill and generation; it is not decode speed.

## Setup

- One NVIDIA RTX 4060 Ti 16 GB. A small embedding server for other work stayed loaded on the card; the evals did not use it. In total, 14.4 GiB of the card was in use with the draft model and 12.2 GiB without it.
- [Magnitude IQ3_XXS at revision `a0b873f5`](https://huggingface.co/magnitudedev/Muse-Glimmer-1.5-30B-GGUF/tree/a0b873f58bfa56735dbf948ca50f84178e1c7754/IQ3_XXS): 11.29 GB, SHA-256 `f2e16f3f…`.
- [Meta's DFlash-2 draft model at revision `916bf4e6`](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF/tree/916bf4e6737f6e99751310a7d4c569f21da516aa): `dflash-Muse-Glimmer-1.5-30B-INT4-Q4_K.gguf`, 1.88 GB, SHA-256 `f60ab6de…`, up to 15 draft tokens.
- llama.cpp b13719, 32,768-token context, one slot, temperature 0.
- One case at a time where the eval supports it, complete default public corpora without `--limit`, isolated AKM state per test, AKM's native `Xenova/bge-small-en-v1.5` embedder for suites with semantic search.
- The draft-on round paused after distill and resumed three hours later on a restarted server with the same arguments.

## Limits

These are labeled public and synthetic cases, not a sample of anyone's real bundle. The ISTA file was not run with the draft model, so this round does not show whether it would run away too.

## Reproduce

Use the runner commit above and `akm-cli@0.10.261213` as `AKM_BIN`, point the model entry at your server, and pass the eval options listed in the [RTX 4060 Ti round](../rtx4060ti-local-models-2026-12-26/README.md#reproduce) with low reasoning:

```json
{"connections":{"default":{"reasoning_effort":"low"}}}
```

Server arguments, besides the model path, host and port:

```
-ngl 99 --ctx-size 32768 --parallel 1 --batch-size 512 --ubatch-size 512
--flash-attn on --fit off --no-context-shift --cache-ram 0 --jinja
--reasoning-effort low --repeat-penalty 1
```

For the draft-on round, add:

```
--model-draft dflash-Muse-Glimmer-1.5-30B-INT4-Q4_K.gguf
--spec-type draft-dflash2 --spec-draft-n-max 15 --spec-draft-ngl 99
```
