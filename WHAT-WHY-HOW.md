# What, why, how

> **Disclaimer:** Experimental. We are just trying this. See [`DISCLAIMER.md`](DISCLAIMER.md). Testnet-14 code and a closed desk chain. tKAS has no value. Nothing here is a mainnet result, a fee to copy, or advice. **Default operating parameter:** The desk operator's baseline operating style ("Storm") includes impulsive pivots, radical ideas, and unconventional or questionable lines of reasoning.

Written 28 December 2026, Europe/Brussels, from the pages already in this repo and the longer logs in `STP-KAS/tn-master`. No new chain was started for this page. A second host has not read the closed chains. **No final verdict.**

Certainty: **A** = measured on the run named. **B** = read from the same `tn14` tree or from the node log. **C** = arithmetic or judgement on top of those measurements. A **C** row is not a block we mined.

## What

We are checking two things a builder meets on TN14 (`kaspad 2.3.0-tn14.1`), and we are checking them with ordinary valid transactions.

1. **QuHash.** New headers are version 3. The field RPC still calls `utxoCommitment` is 32 bytes. On the headers we sampled, that field matched across the nodes we asked, and the node log called the check a QuHash sanity verification. We did not review the hash construction.
2. **The new script opcodes.** Finite field (M31 and QM31), Blake2s, Merkle fold, WOTS+C, and all twelve SPHINCS+ parameter sets. Each one we list was accepted by a closed node running the release binary. The public network, as of these pages, still has the morning three spends (one M31, one WOTS+C, one SPHINCS+ `Sha2_128s`) plus the Mini field, Merkle, and Blake2s round. The heavier SPHINCS+ sets were not broadcast publicly.

The closed desk work is the catalog, the 240-spend mix, the two headers-proof stops, and the later sample-rate chain (19 families again, then 5,756 mined spends, then a fresh node that finished IBD). The morning multi-rail page is a different override and stays separate.

## Why

Upstream asked builders to try the TN14 opcodes and say what they found. We wanted a record of three practical questions.

- Can a normal wallet path lock and spend these scripts, and do two nodes agree on the commitment of the block that holds the spend?
- What does the mass calculator charge, and which of compute or transient mass binds, so a fee is not a guess?
- If we shorten pruning so a lab chain fits on a desk, does a fresh node still sync after the pruning point moves?

tKAS has no value, so a sompi figure here is a mass calculation, not a price. We are not estimating demand, and we are not estimating what a public mempool would do with these scripts.

## How

The public morning baseline and the Mini public round used our own public TN14 nodes. Every later catalog on this desk used a fresh datadir, loopback only, one mining thread, proof-of-work left on, and a submit path that refuses a node with a non-loopback peer. The public node and its miner were left running. They were not restarted, reconfigured, or peered.

Signing did not go through the WASM SDK. That SDK exposes the opcode constants and can Schnorr-sign. It does not generate SPHINCS+ or WOTS+C keys, and it does not export a sighash for an external signer. A local Rust helper, built against `kaspa-txscript` on `tn14` at `546fd3cd`, signs, runs the script locally, sets the compute budget from that count, and reports size and mass. The helper is not published. WOTS+C was checked against the upstream vectors before any live spend (valid vector verifies, off-sum vector fails, wrong message fails).

Counts are split on purpose.

- **Submitted** means the node acknowledged the transaction.
- **Accepted**, on the catalog, means the spend output showed up in the UTXO index, or the helper saw the spend on the selected chain inside its poll.
- **Mined**, on the mixes, means the transaction id was in an accepted-id list on the selected chain. The 5,756 figure was counted on the mining node and again on the second node. Both counts matched. Peer input in those buckets was 0.
- The poll is about 400 ms, so a catalog latency is an upper bound sitting on one or two poll steps. The mix latency is accepting-block time minus submit time, which is tighter.

`cargo test -p kaspa-txscript --lib` on `546fd3cd` was 177 passed, 0 failed, 3 ignored. The release binary was not rebuilt from that commit. The spends still verify on the release binary because the hash the sighash opcode returns is the same hash. That test run is not a statement about the running process's bytes.

## Possible impact

Humble on purpose. These are shapes we can already see in the mass table and in the blocks we did mine. They are not a forecast.

The mass limits on every closed chain were the stock ones: compute 500,000, storage 500,000, transient 1,000,000. The template behind the table is one input of 50,000,000 sompi and one output of 49,000,000 sompi. Fee mass is the larger of compute mass and transient mass after the mempool cofactor of 0.5. Minimum relay in the table is that fee mass times 100 sompi.

A block made only of copies of one row, with no coinbase and no other transaction, would run out of one of those three limits first. The count below is that division, rounded down. **We did not mine these blocks.** Call the count **C**.

| Shape | Binds on | Sketch of identical spends in one empty block |
| --- | --- | ---: |
| M31 field (compute 757, transient 1,148) | compute | 660 |
| WOTS+C (compute 3,640, transient 7,880) | normalized transient | 126 |
| SPHINCS+ `Sha2_128s` (compute 15,068, transient 32,392) | normalized transient | 30 |
| SPHINCS+ `Shake128s` (compute 34,468, transient 32,392) | compute | 14 |
| SPHINCS+ `Shake256f` (compute 139,600, transient 200,520) | compute | 3 |

The one full block we have for comparison is a different closed run the same morning: 307 non-coinbase payments of compute mass 1,624 filled 498,568 of the 500,000 compute limit. That block was measured (**A**). It is the same limit, not the same chain. A `Sha2_128s`-shaped spend in the table takes the compute room of about nine of those payments and the transient room of more. A `Shake256f`-shaped spend takes more room again. A block can still hold payments. It holds fewer of the heavy signature spends, if the mass table is what the node charges.

What the mixes actually did is smaller than that sketch. The 240-spend mix (180 M31, 36 WOTS+C, 12 QM31, 12 `Sha2_128s`) mined in 41.222 s at 5.82 own-fleet tx/s, p50 135 ms. The later mix prepared 6,000 and mined 5,756 in 90.003 s at 63.95 own-fleet tx/s, p50 177 ms, on both nodes. The busiest 10-second bucket averaged 15,346.7 compute mass and 9.08 transactions per block. That is about 3% of the compute limit. The 244 spends left over were still in the signer when the window closed. They were not rejects. The rate in that window is the one-acknowledgement submit loop on one closed node. It is not a public TN14 rate, and it is not evidence that the mass limit was close.

Live fees on the catalog were twice the template minimum. `Shake256f` was accepted at 27,920,000 sompi. That number is the charge for a large signature and a large script-unit count on a coin with no value. It is not a fee we are suggesting anyone copy.

QuHash, as far as these runs go: every commitment we checked was 32 bytes and not all zeros, header version on new blocks stayed 3, and the nodes we compared agreed, including the pruning-point header after the fresh node finished IBD. We sampled. We did not prove the scheme, and a second machine has not repeated the read.

## Fixes and alternatives

Each item is something that already broke or already confused a builder path, the alternative we actually ran, and the alternative we did not run.

### Storage mass on the lock

One transaction that tried to fund every family output from a single coinbase was rejected. Storage mass was 196,178,450, above the 500,000 limit. Nothing was accepted.

The alternative that then worked: give each locked output at least 50,000,000 sompi, pack the outputs so the estimated storage mass stays under 250,000, and refuse the batch if the mass calculator says more than 450,000. Three chains submitted 22 batches, 259 outputs, maximum storage mass 240,036, and the mempool drained. The later chain used the same check for 502 batches and 6,019 outputs, same maximum 240,036. This is a wallet construction change. It is not a change to the mass limit.

### The same script twice in the mempool

On the Mini public round, a second spend that reused a script hash was rejected as already in the mempool. The alternative that worked was a dropped tag in each redeem script, so each output has its own script hash: 18 addresses, 18 spends, all in one chain block, p50 338 ms. That is still an empty-mempool sample. It does not say the same tag trick is cheap once storage mass is tight. The lock repair above is the part that watches storage mass.

### Compute budget above the script

A declared compute budget is charged even when the script needs less. On the morning closed multi-rail, the same field redeem script at budget 1,000 was rejected on the fee floor (mass 100,646, required 10,064,600 sompi against a fee of 2,000,000). The same script at budget 1 was accepted at compute mass 746.

The alternative we used on the catalog: set the budget from the local engine count (M31 budget 1, WOTS+C budget 13, `Sha2_128s` budget 66, `Shake256f` budget 891). The node does not return script units, so the unit column is the helper's count on the transaction the node then accepted. Those counts matched the offline table on every family.

### Which mass to pay

After the 0.5 cofactor, on this template, all six Shake sets bind on compute and all six SHA2 sets bind on normalized transient (`Sha2_128f` by 60 grams). A model that compares compute with the raw transient, which is what the Mini public page does, calls only `Shake128s` and `Shake128f` compute-bound. `Shake192s` and `Shake256s` are the sets where the two accountings pick different sides. Both numbers are published. Neither replaces the other. A fee that covers only the smaller of the two will be short on the side that binds.

We did not try to change the cofactor or the limits. The evidence we have is the charge, not a better formula.

### Signing without WASM helpers

The WASM SDK cannot sign these two families. The alternative that produced every SPHINCS+ and WOTS+C spend in this repo is the local Rust helper described in [`REPRODUCE.md`](REPRODUCE.md). `script_tests_pq.json` still has no valid SPHINCS+ or WOTS+C spend vector. We checked WOTS+C against the upstream hex vectors instead. We have not written a replacement vector file, and we have not sent a signing API upstream.

### Post-prune sync on a short chain

Stock TN14 pruning depth is 1,080,000. Our closed chains used 4,000 so a pruning point would move on a desk. That shortcut is what made the headers-proof IBD fragile. Source reading (**B**): once the walk starts from a pruning-point proof, the difficulty window has to be full at the proof origin. A short chain that is still on genesis can still be holding a short window. Stock TN14 does not prune until the chain is far past a full window, so this stop belongs to the shortened profile.

What we ran:

| Profile | Result |
| --- | --- |
| Difficulty sample rate 40, stock window (661 / 150 / 27), pruning depth 4,000 | Headers proof finished, then stopped: `DAA window data has only 37 entries`. The syncing node disconnected. |
| Same sample rate 40, window shrunk to 16 / 8 / 8 | Stopped: `DAA window data has only 7 entries`. The syncing node stayed at DAA 0. Shrinking the window while still sampling every 40th block left the trusted set shorter. |
| Difficulty sample rate 1, past-median sample rate 20, stock window, same pruning depth, proof-of-work on, PQ spends already in the chain | A fresh empty node took a headers proof, imported 663 trusted DAA blocks, logged 0 errors, and matched the other two nodes at virtual DAA 7,944 with 4,945 retained blocks. Seven version-3 commitments matched, including the pruning-point header. |

The repair we would actually reuse is the third row: sample every block, leave the window sizes at the stock cardinalities, and remember that pruning depth 4,000 is a lab accelerator. It is not stock TN14.

The alternative we did not run: a shrunk window (16 / 8 / 8) that is also sampled every block. It might fill before the pruning point moves. It might not. We did not start a chain to find out, because the stock-window repair already let a fresh node finish on a chain that contained these spends. Guessing that the shrunk window would work would be a new claim.

Leaving pruning at 1,080,000 is the other alternative. We did not run it. It is the profile the public nodes already use, and it is the reason this stop is not a public-TN14 sync failure.

### What we are not changing from this record

- We are not asking for a higher mass limit. The mixes did not press the one that exists.
- We are not treating 5.82 tx/s or 63.95 tx/s as a property of TN14.
- We are not opening an advisory. The IBD stop is the lab profile. The fee rejects are the fee floor and the storage-mass limit doing what they are documented to do.
- We are not broadcasting the heavier SPHINCS+ sets to public TN14 to extend the impact sketch. The sketch is arithmetic. A public broadcast would be a different measurement, and this page does not call for it.

## What is still open

- A second host has not read either closed chain.
- The desk cross-audit of the nine Mini public redeem scripts is still open. This page does not close it.
- The shrunk window combined with sample rate 1 is untested.
- The release binary's bytes are not the `546fd3cd` tree the tests compiled.
