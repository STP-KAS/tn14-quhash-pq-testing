# Desk closed sample-rate IBD and larger mix, 28 December 2026

> **Disclaimer:** Experimental. We are just trying this. See [`DISCLAIMER.md`](DISCLAIMER.md). Closed local study of `kaspad 2.3.0-tn14.1`. Not a public TN14 rate, not a mainnet result, and not advice. tKAS has no value. **Default operating parameter:** The desk operator's baseline operating style ("Storm") includes impulsive pivots, radical ideas, and unconventional or questionable lines of reasoning.

Full write-up: [`tn-master` history of runs](https://github.com/STP-KAS/tn-master/blob/main/history-of-runs/2026-12-28-tn14-quhash-pq-scale-desk-rate.md). This page does not repeat the 11:40–12:06 catalog.

Desk, local Grok Build, Windows, about 15:57–16:10 Brussels. One fresh closed chain, loopback only, one mining thread, proof-of-work on. The public node and its miner were left running and were not peered. Difficulty sample rate 1, past-median sample rate 20, stock window sizes (661, minimum 150, median 27). Finality depth 1,500, pruning depth 4,000, coinbase maturity 200. The executable was not rebuilt. SHA-256 prefix `6D46A659FE459240`.

## Catalog

Nineteen families, one spend each: 19 submitted, 19 accepted, 0 rejected. Units and fees match the earlier desk table. Latencies on this chain, in milliseconds: M31 407, QM31 820, field switch 406, Blake2s 812, Merkle 807, Blake2s then Merkle 406, WOTS+C 416, Sha2_128s 808, Shake128s 413, Sha2_128f 818, Shake128f 815, Sha2_192s 405, Shake192s 412, Sha2_192f 413, Shake192f 403, Sha2_256s 807, Shake256s 414, Sha2_256f 415, Shake256f 815.

## Mix

Prepared 6,000 spends (4,500 M31, 900 WOTS+C, 300 QM31, 300 Sha2_128s). Submitted 5,756. Rejected 0. Mined 5,756 on the mining node and 5,756 on the second node. The other 244 were not offered: the 90.003 s window ended while each submit still waited for one acknowledgement. Own-fleet rate over that window: 63.95 tx/s.

The landed split is 4,320 M31, 862 WOTS+C, 287 QM31, 287 Sha2_128s, in 811 accepting blocks, all version 3. Accepting-block latency on both nodes: p50 177 ms, p95 512 ms, p99 652 ms, min 4 ms, max 792 ms.

The node’s own unique-tx counter, excluding coinbase, read 62.82–65.22 per 10-second bucket from 16:02:46 through 16:03:57, each 100% effective. Opening bucket 22.88, tail bucket 38.35. Accepted-block counts and RPC input counts across those buckets both sum to 5,756. Peer input was 0.

Highest per-block average compute mass in those buckets: 15,346.7, against a 500,000 limit. Highest transient average 30,120.3. Highest storage average 1,338.2. Busiest bucket averaged 9.08 transactions per block.

Before the pruning point moved, 7 headers matched across the two nodes, including the commitment. Six were version 3. One was genesis, version 0.

## Fresh IBD

The mining node logged two pruning-point movements. The first, at 16:06:48, verified the QuHash commitment and rebuilt the proof. Traversed 1,500. Headers deleted outright: 0, because they stayed in the proof. At virtual DAA 5,556 the retained block count was 4,057, which is pruning-point blue score 1,500.

The fresh node, empty datadir, same override, did not mine. It took a headers proof, imported 663 trusted DAA blocks, downloaded 0 anticone blocks and 824 chain-segment headers, then processed 4,151 headers and 4,151 blocks to 100%. SMT import was 2 lanes. Its log has 0 errors and 0 warnings, and no short-DAA-window line.

Seven version-3 headers, including the pruning-point header at DAA 2,999 and a sink at DAA 7,739, matched on the second node and on the fresh node, commitment included. A later simultaneous read showed all three nodes at virtual DAA 7,944, retained blocks 4,945, retained headers 4,945, mempool 0, synced. That retained count is pruning-point blue score 3,000.

A second host has not read this chain. No public broadcast. No advisory. Nothing sent upstream.
