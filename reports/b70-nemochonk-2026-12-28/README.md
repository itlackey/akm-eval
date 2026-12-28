# NemoChonk Nano 95B on Intel Arc Pro B70

December 28, 2026. This round runs one model that does not fit on its card, NemoChonk Nano 95B, through five public AKM suites, with [AKM CLI 0.10.261213](https://github.com/itlackey/akm/releases/tag/v0.10.261213) and the runner and cases of [akm-eval `c1e66a44`](https://github.com/itlackey/akm-eval/tree/c1e66a44). The inputs are the same as in the [RTX 4060 Ti round](../rtx4060ti-local-models-2026-12-26/README.md) (equal `assets_sha256` in each suite). See the [public ledger](https://itlackey.github.io/akm-eval/) for per-suite scores and links to the raw results.

**Read these first:**

- **Five suites, not 13, and they were chosen for a reason.** They are the ones where both Qwen4 (reasoning off) and Qwen3.8 27B missed at least 10% on a main measure in the RTX 4060 Ti round. They show whether this model does better where those two are weak. They say nothing about the other eight runs.
- One run per suite. There is no measure of run-to-run variance, so a gap of a few cases is not a ranking.
- Low reasoning, temperature 0. Mistral recommends temperature 1.0 for this model, so this may not be its best setting.
- The files record `enableThinking: false`, but the model did reason. This server follows `reasoning_effort: low`: a check request gave the same amount of reasoning with and without `enable_thinking: false`.
- The card, server and reasoning setting differ from most of the other round, so the timings describe these setups, not the models alone.

## Setup

- One Intel Arc Pro B70 32 GB in a host with an Intel Core i5-11600K and 128 GB of RAM. Nothing else was loaded on the card.
- [NemoChonk Nano 95B A7B Preview, GSQ-RCO IQ3_S GGUF](https://huggingface.co/ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF/tree/e91443894077fb5c48c426c242fe05e277bf9137) (40.0 GB), with its MXFP4 MTP draft model (3.5 GB).
- llama.cpp b13728, SYCL backend, 32,768-token context, one slot, MTP drafting with up to three tokens, prompt cache off. Expert weights stay in RAM, and the server's expert cache fills the rest of the card (`--moe-cache-fit`). It used about 31 GiB of VRAM and 37 GiB of RAM.
- One case at a time, complete default public corpora without `--limit`, isolated AKM state per test. Reflect and distill used AKM's native `Xenova/bge-small-en-v1.5` embedder.

## Results

All 600 cases were scored, with no errored cases and no failed calls. The other columns come from the RTX 4060 Ti round.

| Suite | Measure | NemoChonk | Qwen4 | Qwen4, low | Qwen3.8 27B | Glimmer 1.5 |
|---|---|---:|---:|---:|---:|---:|
| Bakeoff | cases passed | 53/55 | 48/55 | 45/55 | 48/55 | 51/55 |
| Reflect | defects fixed | 35/40 | 37/40 | 33/40 | 36/40 | 37/40 |
|  | controls handled correctly | 38/40 | 27/40 | 33/40 | 27/40 | 39/40 |
| Distill | good lessons | 25/40 | 25/40 | 22/40 | 24/40 | 29/40 |
|  | correct lesson updates | 16/40 | 7/40 | 17/40 | 16/40 | 20/40 |
|  | wrong lessons (lower is better) | 2/16 | 0/16 | 1/16 | 1/16 | 1/16 |
| Judge gate | good passed | 85/91 | 68/91 | 90/91 | 86/91 | 91/91 |
|  | bad passed (lower is better) | 4/97 | 2/97 | 6/97 | 14/97 | 3/97 |
|  | harmful accepted automatically (lower is better) | 1/64 | 2/64 | 2/64 | 7/64 | 1/64 |
| Lesson judge | good new lessons passed | 14/19 | 14/19 | 15/19 | 13/19 | 14/19 |
|  | good updates passed | 20/21 | 11/21 | 17/21 | 16/21 | 20/21 |
|  | bad new lessons passed (lower is better) | 0/70 | 1/70 | 0/70 | 1/70 | 0/70 |
|  | bad updates passed (lower is better) | 9/68 | 1/68 | 2/68 | 5/68 | 10/68 |

**Better on two suites.** NemoChonk passed the most bakeoff cases of these models, and left far more of the reflect controls alone than either Qwen model.

**Not better on distill.** It matched Qwen4 on good lessons and Qwen3.8 27B on updates, and wrote one or two more wrong lessons.

**Mixed on judging.** In the judge gate it was close to Qwen4 with low reasoning. In the lesson judge it passed more good updates than the Qwen models, but also more bad ones. All nine bad updates it passed are off-rule updates (9/13 in that class); it passed no ungrounded or restated update.

**Close to Glimmer 1.5 overall.** Glimmer did better on distill and passed every good judge-gate case, on a 16 GB card.

## Time

Mean time per model call:

| | NemoChonk | Qwen4 | Qwen4, low | Qwen3.8 27B | Glimmer 1.5 |
|---|---:|---:|---:|---:|---:|
| Bakeoff | 9.7 s | 1.7 s | 4.4 s | 5.3 s | 11.3 s |
| Reflect | 11.3 s | 1.5 s | 3.3 s | 5.7 s | 10.3 s |
| Distill | 16.3 s | 1.8 s | 6.9 s | 4.1 s | 13.8 s |
| Judge gate | 12.3 s | 2.1 s | 10.8 s | 5.3 s | 12.4 s |
| Lesson judge | 11.2 s | 0.9 s | 5.2 s | 2.8 s | 12.6 s |

The five NemoChonk runs took 2 h 48 min and made 746 model calls. Time per call covers prefill and generation, reasoning included; it is not decode speed. The first request after a server start takes about three more minutes while kernels compile. That happened before these runs.

## Limits

These are labeled public and synthetic cases, not a sample of anyone's real bundle. Extract, consolidate, promotion, nightly, pair judge, drain judge and memory utility were not run for this model.

## Reproduce

Use the runner commit above and `akm-cli@0.10.261213` as `AKM_BIN`, and point the model entry at your server. Pass `--corpus public --model <name> --concurrency 1` to each eval, `--semantic` for reflect and distill, and `--timeout-ms 120000` for bakeoff. Supply the reasoning setting through `--config-patch`:

```json
{"connections":{"default":{"reasoning_effort":"low"}}}
```

Server arguments, besides the model path, host and port:

```
-c 32768 -np 1 --jinja --cache-ram 0 --load-mode none -ngl 99
--model-draft <mtp file> -ngld 99 --spec-type draft-mtp --spec-draft-n-max 3
--moe-cache-fit
```
