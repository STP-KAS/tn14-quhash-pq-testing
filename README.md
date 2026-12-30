> **Experimental only. Not a product.**
>
> Do not use wallet integrations on this GitHub. STP remains a clown. [DISCLAIMER.md](DISCLAIMER.md)

# TN14 QuHash + PQ opcode testing

> **Disclaimer:** Experimental. We are just trying this. See [`DISCLAIMER.md`](DISCLAIMER.md). Testnet-14 (`TN14`) only; `tKAS` has no value; nothing here is a mainnet result or advice.

Clean builder testing of the TN14 QuHash UTXO commitment and the post-quantum opcodes (SPHINCS+, WOTS+C, finite-field operations), following the upstream invitation to builders to experiment and share feedback.

The longer note is [What, why, how](WHAT-WHY-HOW.md): what was measured, why we ran it, how the counts were split, a humble impact sketch from the mass table, and the fixes and alternatives that were actually tried. No new chain was started for that page.

**Status:** baseline measured, a Mini public round of field, Merkle, and Blake2s spends is logged, and a desk closed chain has accepted one live spend of every SPHINCS+ set. A later closed chain with the sample-rate profile mined 5,756 spends of a mixed set and a fresh node matched after pruning. That same chain then mined a pipelined 12,000-spend window and a 24,000-spend window, 0 rejected on both nodes. The public network still has the morning `Sha2_128s` spend only. **No final verdict yet.**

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

## Desk closed catalog (2026-12-28)

Full sanitized log: [this repo](2026-12-28-desk-scale.md) and [`tn-master` history of runs](https://github.com/STP-KAS/tn-master/blob/main/history-of-runs/2026-12-28-tn14-quhash-pq-scale-desk.md).

A closed TN14-code chain, `kaspad 2.3.0-tn14.1`, one mining thread, loopback only, about 11:40–12:06 Brussels. The public node was left running and was not a target.

- Nineteen families, including all twelve SPHINCS+ sets, were each accepted on three fresh chains: 19 submitted, 19 accepted, 0 rejected. Script units for M31, WOTS+C, and `Sha2_128s` match the morning baseline (14,940, 139,140, 661,140). The heaviest set, `Shake256f`, was accepted at 27,920,000 sompi.
- A 240-spend mix (180 M31, 36 WOTS+C, 12 QM31, 12 `Sha2_128s`) was submitted and mined with 0 rejects in 41.222 s. That is 5.82 own-fleet tx/s over that closed window. Accepting-block latency was p50 135 ms, p95 362 ms, p99 528 ms.
- Two headers-proof IBDs after the pruning point moved stopped with a short DAA window (37 entries, then 7). A third chain, synced while it still retained every block, matched 6 headers, including the commitment.
- `cargo test -p kaspa-txscript --lib` on `tn14` at `546fd3cd`: 177 passed, 0 failed, 3 ignored. One mining standardness test passed. No advisory was opened.

The sample-rate follow-up is [this repo](2026-12-28-desk-scale-rate.md) and [`tn-master` history of runs](https://github.com/STP-KAS/tn-master/blob/main/history-of-runs/2026-12-28-tn14-quhash-pq-scale-desk-rate.md).

Still open: a second host reading either closed chain, the desk cross-audit of the Mini public redeem scripts, and any public confirmation of the heavier sets. No final verdict.

## Desk closed sample-rate follow-up (2026-12-28)

Full sanitized log: [this repo](2026-12-28-desk-scale-rate.md) and [`tn-master` history of runs](https://github.com/STP-KAS/tn-master/blob/main/history-of-runs/2026-12-28-tn14-quhash-pq-scale-desk-rate.md).

Same binary, one mining thread, loopback only, about 15:57–16:10 Brussels. Difficulty sample rate 1, past-median sample rate 20, stock window sizes. Proof-of-work stayed on.

- Nineteen families accepted again: 19 submitted, 19 accepted, 0 rejected.
- Of 6,000 prepared mixed spends, 5,756 were submitted and 5,756 were mined, 0 rejected, in 90.003 s. That is 63.95 own-fleet tx/s over that window. The other 244 were still in the signer when the window closed. Accepting-block latency was p50 177 ms, p95 512 ms, p99 652 ms.
- Average compute mass in the busiest 10-second bucket was 15,346.7, against a 500,000 block limit.
- A fresh node took a headers proof after the pruning point had moved, imported 663 trusted DAA blocks, and matched the other two nodes at virtual DAA 7,944 with 4,945 retained blocks. Seven version-3 commitments matched, including the pruning-point header.

## Desk closed pipelined windows (2026-12-28)

Full sanitized log: [this repo](2026-12-28-desk-scale-pipeline.md) and [`tn-master` history of runs](https://github.com/STP-KAS/tn-master/blob/main/history-of-runs/2026-12-28-tn14-quhash-pq-scale-desk-pipeline.md).

Same chain, resumed, same profile, 48 submits in flight, about 17:31–17:41 Brussels.

- 12,000 prepared, 12,000 submitted, 12,000 mined on each node, 0 rejected, in a 3.371 s submit call (3,559.8 offered tx/s). Accepting-block latency p50 957 ms, p95 2,548 ms, p99 4,149 ms. The unique-tx counter put all 12,000 in one snapshot at 1,199.85.
- 24,000 prepared, 24,000 submitted, 24,000 mined on each node, 0 rejected, in an 8.818 s submit call (2,721.7 offered tx/s). Accepting-block latency p50 918 ms, p95 3,116 ms, p99 4,655 ms. Unique-tx snapshots were 2,040.44 then 356.45, and the accepted counts sum to 24,000.
- Peer input was 0. Both nodes verified the QuHash commitment at the pruning point that moved during the second window. The busiest snapshot's average transient mass was 813,083.5 against a 1,000,000 block maximum.

Still open: a second host reading the chain, the desk cross-audit of the Mini public redeem scripts, and any public confirmation of the heavier sets. No final verdict.

## Reproducibility

See [`REPRODUCE.md`](REPRODUCE.md).

---

> **Standard disclaimer.** This GitHub, not the topic above.
>
> Intentions are good; thought process is questionable. STP remains delusional. Si vis pacem, para bellum.
>
> Intern at https://sixpack.wtf/  
> X: https://x.com/StppStp · GitHub: https://github.com/STP-KAS
