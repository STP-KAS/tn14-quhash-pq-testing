# Desk closed pipelined mix on the sample-rate chain, 28 December 2026

> **Disclaimer:** Experimental. We are just trying this. See [`DISCLAIMER.md`](DISCLAIMER.md). Closed local study of `kaspad 2.3.0-tn14.1`. Not a public TN14 rate, not a mainnet result, and not advice. tKAS has no value. **Default operating parameter:** The desk operator's baseline operating style ("Storm") includes impulsive pivots, radical ideas, and unconventional or questionable lines of reasoning.

Full write-up: [`tn-master` history of runs](https://github.com/STP-KAS/tn-master/blob/main/history-of-runs/2026-12-28-tn14-quhash-pq-scale-desk-pipeline.md). This page does not repeat the 15:57–16:10 catalog or the 5,756 sequential mix.

Desk, local Grok Build, Windows. The same closed chain as the sample-rate follow-up, resumed on its existing datadirs, loopback only, one mining thread, proof-of-work on. The public node and its miner were left running and were not peered. The profile is unchanged: difficulty sample rate 1, past-median sample rate 20, stock window sizes, finality depth 1,500, pruning depth 4,000. The `kaspad` executable was not rebuilt. SHA-256 prefix `6D46A659FE459240`. The signer was rebuilt so 48 submits stay in flight. It pauses new submits while the mempool count is above 4,000 and resumes at or under 2,000. Signer SHA-256 prefix `3A46D7D51F77A4D3`. The signer is not published.

Fees are the catalog fees: M31 151,400 sompi, QM31 193,000, WOTS+C 788,000, SPHINCS+ `Sha2_128s` 3,239,200. One fee per family.

## 12,000 spends

Lock: 1,002 batches, 12,019 outputs, maximum storage mass 240,037. Mempool 0 at virtual DAA 14,339. Prepared 12,000 in 148,235 ms. Submitted 12,000 in 3,371 ms. Rejected 0. Mined 12,000 on the mining node and 12,000 on the second node. One pause, at mempool count 4,025. Offered rate over the 3.371 s submit call: 3,559.8 tx/s.

The landed split is 9,000 M31, 1,800 WOTS+C, 600 QM31, 600 `Sha2_128s`, in 49 accepting blocks, all version 3. Accepting-block latency on both nodes: p50 957 ms, p95 2,548 ms, p99 4,149 ms, min 22 ms, max 5,074 ms.

The node's unique-tx counter, excluding coinbase, read 1,199.85 at 17:31:24, 100% effective, 12,000 in via RPC, 0 via the peer, 12,000 out via accepted blocks. The next snapshot was coinbase only. That 1,199.85 reading is one 10-second snapshot. Average mass in it was 21,970.7 storage / 251,918.4 compute / 494,394.3 transient, across 102 blocks at 133.37 transactions per block. Body transactions in the snapshot were 13,604, which includes coinbases and copies. The unique accepted count is 12,000.

Seven version-3 headers matched on the second node, commitment included. DAA scores: 10,604, 13,950, 13,951, 13,952, 13,953, 13,954, 14,938.

## 24,000 spends

Lock: 2,002 batches, 24,019 outputs, maximum storage mass 240,036. Mempool 0 at virtual DAA 20,553. Prepared 24,000 in 325,934 ms. Submitted 24,000 in 8,818 ms. Rejected 0. Mined 24,000 on each node. Pauses at mempool counts 4,059, 4,181, 4,032, and 4,079. Offered rate over the 8.818 s submit call: 2,721.7 tx/s.

The landed split is 18,000 M31, 3,600 WOTS+C, 1,200 QM31, 1,200 `Sha2_128s`, in 97 accepting blocks, all version 3. Accepting-block latency on both nodes: p50 918 ms, p95 3,116 ms, p99 4,655 ms, min 23 ms, max 8,806 ms.

Unique-tx snapshots, both 100% effective, peer input 0:

| Snapshot | Unique tx/s | RPC in | Accepted out | Average mass (storage / compute / transient) |
| --- | ---: | ---: | ---: | --- |
| 17:41:44 (10.01 s) | 2,040.44 | 23,587 | 20,431 | 36,127.2 / 414,165.5 / 813,083.5 |
| 17:41:54 (10.01 s) | 356.45 | 413 | 3,569 | 6,381.1 / 73,110.8 / 143,699.9 |

RPC in sums to 24,000. Accepted out sums to 24,000. The first snapshot processed 111 blocks at 218.03 transactions per block. The second processed 100 blocks at 38.93. The 2,040.44 reading is one snapshot, and the following snapshot holds the rest. The mass fields are averages per block. The 813,083.5 transient average is the closest of these averages to the 1,000,000 block maximum. The 414,165.5 compute average is against a 500,000 maximum.

The mining node moved its pruning point at 17:41:38 and verified the QuHash commitment. Traversal 6,292, bodies pruned 964, header proof 33,120 with 5,329 unique headers. The second node logged the same verification. Both nodes later agreed at virtual DAA 21,888 with 5,309 retained blocks, then at the sample both were at virtual DAA 22,345 with 4,266 retained blocks, mempool 0, synced.

Seven version-3 headers matched, commitment included. The sink is DAA 22,343. The pruning-point header in the sample is DAA 18,079. The other five are DAA 20,642 through 20,646.

A second host has not read this chain. No fresh IBD was run for these two windows. No public broadcast. No advisory. Nothing sent upstream.
