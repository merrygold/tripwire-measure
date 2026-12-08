# Tripwire Measure

Evaluator entry for `MINING_HASHPRICE_VERIFY`: a truth source, a comparator module, and a benchmark on real paid answers.

## What is here

| Part | File | State |
|---|---|---|
| Truth source | `truth/hashprice-gauge.yaml` | Written and pointing at the live Gauge. `hashprice-truth.jsonl` was uploaded to the network's evaluation pool on 16 November and admitted (one row; the pool needs five independent contributors before a snapshot, so it is not yet eligible). The upload tool signs rows from a wallet key kept in the app repo's `.env` — see https://github.com/merrygold/telegraph-hackathon-season2. `node --env-file=<path to .env> upload.mjs MINING_HASHPRICE_VERIFY_GENERAL hashprice-truth.jsonl` is a dry run; add `--send` to upload. |
| Comparator | `comparator/src/lib.rs`, built to `tripwire_measure.wasm` (1,967 bytes) | Built and checked against the reference rule |
| Runnable endpoint | `runnable.mjs` | Live at https://measure.129.121.144.223.sslip.io. Runs the same `.wasm` file and serves it for download. |
| Benchmark | `benchmark.mjs`, result in `benchmark.md` | Regenerated 30 November 2026 over the ledger. Of the 15 answers where the network chose the miner, our measurement scores 9 of them 0 |
| Upload tool | `upload.mjs` | Signs and posts material. Dry run by default. |

## Why this family

The family does have traffic routed on a wrong answer: the miner with the most routed traffic was 29% off the block it was asked about, and the per-block readers score 10,000 (see the benchmark below). Tripwire pays out on this number, so it is the family where a wrong answer costs the most. Since 5 December 2026 the docs state that **comparator modules are no longer accepted for any intent kind** — deterministic intents are scored by the node's built-in checker, and judgment families take LoRA "Evaluator adapters" — which is the settled form of what bounty issue #171 described (the bare family name `MINING_HASHPRICE_VERIFY` is classed judgment while the intent `MINING_HASHPRICE_VERIFY_GENERAL` is deterministic). We registered our comparator anyway (see below) so the artifact is on-chain and independently checkable; the truth source and the benchmark do not depend on any of it. (The pool holds 426 rows from 3 contributors. Row contents are private, so we cannot say whether any of them is a working truth source.)

## What the benchmark shows

`benchmark.md` scores each paid miner answer against the truth source with the comparator (RelTol, 50 bps assumed).

Baseline: the family has no champion, so today's ranking comes from the node's generic fallback scorer. We let the network choose the miner 15 times. Our measurement scores 9 of those answers 0:

- The miners that read the block's own reward and difficulty score 10,000 on every block (71083: 7 answers, mean 10,000; 74183 and 1900999013: one each).
- TxLens (9002) rounds to whole sats: mean 9,167.
- The top-routed miner PREFLIGHT (20260828) answered 55,046 for a block whose value is 42,706.575305 — 29% off — and scored 0 on both 16 November attempts.
- ChainSight (302) scored 0: it answered 46,871 for a block whose value is 42,706.575305, with no block height.
- Two more answers carried no number at all and score 0.

So the measurement separates the miners that answer for the block asked from those that do not.

## Check it yourself

```
npm install
npm run build        # needs Rust with the wasm32-unknown-unknown target
npm run check        # 12,444 cases against the reference rule, two identical runs, 0 imports, prints the keccak256 hash
node runnable.mjs    # http://localhost:8789/runnable
curl -X POST localhost:8789/runnable -d '{"batch":[{"ground_truth_value":1000,"miner_value":1005,"spec":[1,10]}]}'
```

The benchmark needs Gauge: `GAUGE_URL=https://gauge.129.121.144.223.sslip.io node benchmark.mjs > benchmark.md`. On Windows PowerShell, `>` writes UTF-16 — redirect with `Out-File -Encoding utf8` or capture with `[IO.File]::WriteAllText` instead.

The comparator is **registered on-chain**: module registration **1284** on the live Diamond `0x72a70e949362670Bf8bceAd24eFC5b8f950aa08b` (8 December 2026, tx [`0x2f91e086…8ba507c`](https://sepolia.etherscan.io/tx/0x2f91e086d225218be9dd644ee5112ca871ec772307c635891723dd5638ba507c), $0.10 test-USDC bond held by the contract). Status: `GET https://devnode.telegraphprotocol.com/engine/validator/v1/wasm/1284`. Since the docs retire comparator modules outright, the registration is expected to end `rejected` with that recorded reason rather than serve traffic; it stands as the on-chain record of the artifact. (An earlier registration, id 502 on 30 November, tx `0xbb27c9e0…02e404`, went to the retired pre-17-November Diamond and was never watched by any node — 1284 replaces it.) This repo is the evaluator's own public repository for the Season II submission. The other two entries by the same builder: [Tripwire](https://github.com/merrygold/telegraph-hackathon-season2), the app that buys two paid answers per check (live at https://tripwire.129.121.144.223.sslip.io), and [Gauge](https://github.com/merrygold/gauge), the miner.

## The rule the comparator implements

From the Telegraph docs. Scores are basis points, 0 to 10,000.

| Code | Name | Error |
|---|---|---|
| 0 | Exact | 10,000 if equal, else 0 |
| 1 | AbsTol | `|miner - truth|` |
| 2 | RelTol | `|miner - truth| x 10000 / max(|truth|, 1)`, truncated |
| 3 | PassFail | Same as Exact |

For codes 1 and 2 the score is `10000 x (2 x tolerance - error) / (2 x tolerance)` with integer division, 0 once the error reaches twice the tolerance. A tolerance of 0 or less scores only an exact match. Unknown codes behave as Exact. All arithmetic is 128-bit, so values at 1e18 do not overflow.

One reading we had to choose: with RelTol and a tolerance of 0 or less, a miner value that differs from the truth by less than one basis point scores 0 here (not equal, so not an exact match).
