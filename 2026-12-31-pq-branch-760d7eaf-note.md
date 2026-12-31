# Note: rusty-kaspa `pq` branch update `760d7eaf` (31 December 2026)

> **Experimental only. Not a product.** See [`DISCLAIMER.md`](DISCLAIMER.md). This note only compares source changes with the results already recorded in this repo. No new chain was started and no transaction was sent for it.

## What changed upstream

- `tn14` head `546fd3cd` (27 Dec 2026, PR #1233, "Cache signature hashes per input and sighash type").
- `pq` head `760d7eaf` (31 Dec 2026, PR #1234, "Deprecate OpZkPrecompile to OpTrue"). `pq` is `tn14` plus this one commit.
- `master` is still at `v2.3.0` (`2607c462`, 16 Dec 2026).

PR #1234: when post-quantum opcodes are enabled, `OpZkPrecompile` (`0xa6`) still reads and checks the tag, but it no longer verifies the proof and no longer charges the tag cost. It removes exactly the tag's arguments from the stack and pushes true. Invalid tags, missing arguments and invalid counts still fail. With post-quantum opcodes disabled, the old verification is unchanged.

PR #1233: the script engine caches the signature hash per input and sighash type inside one script. The hash itself is unchanged. `OpSphincs` and `OpWotsC` take the message hash from the stack, so a normal post-quantum spend that runs `OpSigHash` once does not gain from the cache; repeated `OpSigHash` calls in one script can.

## Which earlier results need re-checking

The runs recorded here used the `kaspad 2.3.0-tn14.1` release binary (`e14645cb`), with a signer built against `tn14` at `546fd3cd`.

| Recorded result | Needs re-check on `760d7eaf`? | Why |
| --- | --- | --- |
| Public baseline: one finite-field, one WOTS+C and one SPHINCS+ `Sha2_128s` spend accepted | No, as far as these pages show | Neither commit changes these opcodes' results or the returned sighash |
| Mini public field, Merkle and Blake2s spends | No, as far as these pages show | Same |
| Desk closed catalog: 19 families, all twelve SPHINCS+ sets, script units, masses, fees | No for acceptance and pricing | Script-unit prices are unchanged by #1233 and #1234 |
| Desk closed mixed and pipelined windows (5,756, 12,000 and 24,000 mined spends) | Not for acceptance counts | These are acceptance and latency records on `v2.3.0-tn14.1`; they are not CPU measurements of sighash |
| QuHash commitment and version-3 header checks | No | Neither commit touches QuHash |
| `cargo test -p kaspa-txscript --lib` on `546fd3cd` (177 passed) | Optional | Re-running on `760d7eaf` would confirm the new `OpZkPrecompile` tests pass; not done here |
| Any statement about `OpZkPrecompile` behaviour on TN14 | Yes, if one exists | Behaviour after the post-quantum fork changed in #1234. No page in this repo was found that tests `OpZkPrecompile` |

Not measured here: validation CPU with and without the #1233 cache. A planned closed-lab check is drafted as Stage 12 (MC-20) in [STP-KAS/kaspa-dagknight-study](https://github.com/STP-KAS/kaspa-dagknight-study).

Scope: this note is a source comparison only. It does not re-run any earlier test.
