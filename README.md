# TN14 QuHash + PQ opcode testing

> **Disclaimer:** Experimental. We are just trying this. See [`DISCLAIMER.md`](DISCLAIMER.md). Testnet-14 (`TN14`) only; `tKAS` has no value; nothing here is a mainnet result or advice.

Clean builder testing of the TN14 QuHash UTXO commitment and the post-quantum opcodes (SPHINCS+, WOTS+C, finite-field operations), following the upstream invitation to builders to experiment and share feedback.

**Status:** baseline measured, and a Mini public round of field, Merkle, and Blake2s spends is logged. Larger SPHINCS+ sets are still a source model, not a live signature. **No final verdict yet.**

## Baseline (2026-12-28)

Full sanitized log: [`tn-master` history of runs](https://github.com/STP-KAS/tn-master/blob/main/history-of-runs/2026-12-28-tn14-quhash-pq-opcodes-baseline.md).

- QuHash: live headers are block version `3`; `utxoCommitment` matched across our two synced public TN14 nodes for the same blocks, including pruning points and the chain blocks that accepted our PQ spends.
- PQ opcodes: one finite-field (M31), one WOTS+C and one SPHINCS+ (`Sha2_128s`) P2SH spend were accepted by the public TN14 mempool and confirmed in about `0.5–1.0 s`.

| Spend | Script units | Compute budget | Signature | Est. size | Compute mass | Transient mass | Storage mass | Min relay fee (sompi) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Finite field (M31) | `14,940` | `1` | none | `286 B` | `746` | `1,144` | `40` | `114,400` |
| WOTS+C | `139,140` | `13` | `1,728 B` | `1,969 B` | `3,629` | `7,876` | `40` | `787,600` |
| SPHINCS+ `Sha2_128s` | `661,140` | `66` | `7,856 B` | `8,097 B` | `15,057` | `32,388` | `15` | `3,238,800` |

## Builder ergonomics notes

- The WASM SDK `2.3.0-tn14.1` exposes the new opcode constants, but no SPHINCS+ / WOTS+C key generation or signing helpers and no sighash export for external signers.
- `script_tests_pq.json` has field, Merkle-fold and Blake2s vectors, but no valid SPHINCS+ or WOTS+C spend vectors.
- RPC/SDK still names the commitment field `utxoCommitment` without naming the scheme, and the upstream TN14 guide does not mention QuHash.

## Mini public round (2026-12-28)

Full sanitized log: [`tn-master` history of runs](https://github.com/STP-KAS/tn-master/blob/main/history-of-runs/2026-12-28-tn14-quhash-pq-scale-mini.md).

- Nine script families (M31 add/sub/inverse, QM31 inverse, field switching, Blake2s, two Merkle folds, and Blake2s then Merkle) were each accepted twice on the public node. Empty-mempool confirmation sat in one poll bucket: 419–425 ms, then 673–681 ms.
- A second copy that reused the same script hash was rejected as already in the mempool. Putting a dropped tag in each redeem script fixed that: 18 addresses, 18 confirmed spends, all in one chain block, p50 338 ms. Still not a loaded rate.
- The twelve SPHINCS+ parameter sets are priced from source. The model matches the published `Sha2_128s` mass and fee. Under that model `Shake128s` and `Shake128f` are compute-bound and the other ten are transient-bound. They were not signed on this host.
- Desk cross-audit of this round is still open.

## At-scale results

_Still open: live signatures for the larger SPHINCS+ sets, a public burst that is not a single empty-mempool block, and the desk cross-audit. No final verdict._

## Reproducibility

See [`REPRODUCE.md`](REPRODUCE.md).

