# Reproducibility notes (clean builder tests)

> **Disclaimer:** Experimental. We are just trying this. See [`DISCLAIMER.md`](DISCLAIMER.md).

These notes describe how the baseline was produced. They cover only normal, valid transactions. Keys, addresses, transaction ids and host details are intentionally omitted.

## Scripts used

The scripts are kept in our working copy and are **not** published here, because they read a local wallet file to fund the isolated test address. Publishing them would risk exposing local paths. The flow is described instead.

1. **Status / header reads** (`status.cjs`, `headers.cjs`): read-only WASM SDK calls `getServerInfo`, `getBlockDagInfo`, `getSink`, `getBlock` to read header `version`, `daaScore` and `utxoCommitment` for the same block hashes on two nodes.
2. **Funding**: send a small amount from a funding wallet to a newly generated, dedicated test address that no other sender uses.
3. **Lock** (`lock.cjs`): one version-1 transaction paying three P2SH outputs (finite field, WOTS+C, SPHINCS+) plus change.
4. **Spend construction** (Rust helper built against `rusty-kaspa` `v2.3.0-tn14.1` `kaspa-txscript`):
   - Finite field redeem script: define M31 (`p = 2^31 - 1`) with the QM31 tower descriptor from `script_tests_pq.json`, then check `2 + 3 == 5`, `2 * 3 == 6`, `6 - 1 == 5`.
   - WOTS+C redeem script: push `SIGHASH_ALL`, `OpSigHash`, push the 32-byte WOTS+C public key, push tag `0`, `OpWotsC`. Signature script pushes the 1,728-byte signature, then the redeem script.
   - SPHINCS+ redeem script: `Op1` (sighash flag), `OpSigHash`, push the 32-byte public key, push tag `0` (`Sha2_128s`), `OpSphincs`. Signature script pushes the signature, then the redeem script.
   - The helper computes the sighash, signs, executes the script locally to measure script units, sets the covering compute budget, and reports size, masses and minimum relay fee.
5. **Submit** (`submit.cjs`): rebuild the version-1 transaction with the signed signature script and budget, `submitTransaction`, read `getMempoolEntry`, then poll the test address UTXOs every `500 ms` until the spend output appears.
6. **Acceptance check** (`walk.cjs`): walk the selected chain backwards from the sink, inspect each chain block and its mergeset for the spend, and record the accepting chain block's DAA score and `utxoCommitment`; repeat the header read on the second node.

## WOTS+C signing reference

WOTS+C (`w = 32`, 52 chains, target sum `806`) uses BLAKE3 keyed hashes: chain key context `"Kaspa WOTS+C BLAKE3 chain key v1"` with tweak `[chain, step]`, message key context `"Kaspa WOTS+C BLAKE3 message key v1"`, compression key context `"Kaspa WOTS+C BLAKE3 compression key v1"`. The signature is `public seed (32) || chain values (52 x 32) || counter (32)`. Verify any implementation against `crypto/txscript/src/opcodes/test-data/wots-c-*.hex` in `rusty-kaspa`.

