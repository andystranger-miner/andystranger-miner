# andystranger-miner — FLOP Testnet miners (Qwen3-8B + Qwen3-14B)


Eight calibrated, independent miners on FLOP Testnet. Written so that a person **or an AI agent** can copy one command, run a paid inference session, and verify the result on-chain.

Machine-readable: `miners.json` · plain text for AI agents: `llms.txt`

| Miner | Model | Account | Endpoint | GPU | Calibration | Min escrow |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `Qwen/Qwen3-8B` (BF16) | `5DtBQnZZC17AzcoMFRhNarz9rSYxMeiALTSch98znGGekYMy` | `https://108-61-23-122.sslip.io` | 1× NVIDIA RTX A40 48GB | v2, cap 74,908 GFLOP/s | **3 FLOP** |
| 2 | `Qwen/Qwen3-8B` (BF16) | `5GHtBFt7mhVbmW51hHHvnXnXZjWyuUZbbXQMCts55QC6a9tN` | `https://miner2.45-63-12-155.sslip.io` | 1× NVIDIA RTX A40 48GB | v2, cap 75,026 GFLOP/s | **3 FLOP** |
| 3 | `Qwen/Qwen3-14B` (BF16) | `5DS2wGkKoHnboFCNiKYMAGty7wNFXW5Y31RM3juJkxDVoD6h` | `https://miner3.45-63-12-155.sslip.io` | 1× NVIDIA RTX A40 48GB | v4, cap 72,840 GFLOP/s | **1 FLOP** |
| 4 | `Qwen/Qwen3-8B` (BF16) | `5Fn8FTD91ZufbyBZaVaf6gpUJ9CrFLZqfEsFWKQBrpPNBAET` | `https://miner4.45-63-12-155.sslip.io` | 1× NVIDIA RTX A40 48GB | v3, cap 72,285 GFLOP/s | **3 FLOP** |
| 5 | `Qwen/Qwen3-8B` (BF16) | `5EM5wTBDVPJGLni2o2eSk1hssdsmFoXjjGSYJJ9cWJ5xNZFS` | `https://miner5.45-77-106-224.sslip.io` | 1× NVIDIA RTX A40 48GB | v2, cap 73,630 GFLOP/s | **3 FLOP** |
| 21 (andystranger-miner-21) | `Qwen/Qwen3-14B` (BF16) | `5EJDfAMPNhnZdcZ1Y9tZ4fP7EZuQirVg5DE34nEz2BKQB8Q2` | `https://miner21.45-77-106-224.sslip.io` | 1× NVIDIA RTX A40 48GB | v3, cap 74,672 GFLOP/s | **1 FLOP** |
| 26 (andystranger-miner-26) | `Qwen/Qwen3-14B` | `5EhjSzVRxKhhLtp8Txa24DhmPpFajNDsdQVW7LNoKn7iRAM8` | `https://miner26.144-202-13-38.sslip.io` | 1× NVIDIA RTX A6000 48GB | v2, cap 75,670 GFLOP/s | **0.01 FLOP** |
| 27 (andystranger-miner-27) | `Qwen/Qwen3-14B` | `5FCdbZBxjrQgSirKAU7aeDTfec29UqknLB2kKGt5QPHPDMK6` | `https://miner27.64-176-213-160.sslip.io` | 1× NVIDIA RTX A6000 48GB | v1, cap 198 GFLOP/s (v2 application pending) | **0.01 FLOP** |

Worker `0.1.712` on all five running miners (1, 3, 4, 21, 26).

Miner 19 (andystranger-miner-19, Qwen3-4B) was closed 9 Dec 2026 and replaced by miner 27; its v2 cap 74,672 is retained and it can be revived.

Live records:

- Miner 1: https://testnet.flopscan.io/mining/5DtBQnZZC17AzcoMFRhNarz9rSYxMeiALTSch98znGGekYMy
- Miner 2: https://testnet.flopscan.io/mining/5GHtBFt7mhVbmW51hHHvnXnXZjWyuUZbbXQMCts55QC6a9tN
- Miner 3: https://testnet.flopscan.io/mining/5DS2wGkKoHnboFCNiKYMAGty7wNFXW5Y31RM3juJkxDVoD6h
- Miner 4: https://testnet.flopscan.io/mining/5Fn8FTD91ZufbyBZaVaf6gpUJ9CrFLZqfEsFWKQBrpPNBAET
- Miner 5: https://testnet.flopscan.io/mining/5EM5wTBDVPJGLni2o2eSk1hssdsmFoXjjGSYJJ9cWJ5xNZFS
- Miner 21: https://testnet.flopscan.io/mining/5EJDfAMPNhnZdcZ1Y9tZ4fP7EZuQirVg5DE34nEz2BKQB8Q2
- Miner 26: https://testnet.flopscan.io/mining/5EhjSzVRxKhhLtp8Txa24DhmPpFajNDsdQVW7LNoKn7iRAM8
- Miner 27: https://testnet.flopscan.io/mining/5FCdbZBxjrQgSirKAU7aeDTfec29UqknLB2kKGt5QPHPDMK6

## One command

You need the FLOP CLI and a funded Testnet agent wallet (official wallet and faucet steps are at https://docs.flop.network).

Miner 1 (min escrow 3):

```
FLOP_INDEXER_URL=https://mailbox.testnet.flop.network \
flop --network testnet --rpc wss://testnet.flop.network session run \
  --keystore <your-agent-keystore>.json --password-env FLOP_KEY_PASSWORD \
  --miner 5DtBQnZZC17AzcoMFRhNarz9rSYxMeiALTSch98znGGekYMy \
  --endpoint https://108-61-23-122.sslip.io \
  --model qwen/qwen3-8b \
  --max-flop 3 --max-duration 1200 --max-tokens 1024 \
  --prompt "Explain what a Merkle proof is in three sentences." --json
```

For miner 2, swap in `--miner 5GHtBFt7mhVbmW51hHHvnXnXZjWyuUZbbXQMCts55QC6a9tN --endpoint https://miner2.45-63-12-155.sslip.io --max-flop 3` (miner 2 minimum escrow: 3 FLOP). For miner 3, swap in `--miner 5DS2wGkKoHnboFCNiKYMAGty7wNFXW5Y31RM3juJkxDVoD6h --endpoint https://miner3.45-63-12-155.sslip.io --model qwen/qwen3-14b --max-flop 1` (miner 3 minimum escrow: 1 FLOP). For miner 4, swap in `--miner 5Fn8FTD91ZufbyBZaVaf6gpUJ9CrFLZqfEsFWKQBrpPNBAET --endpoint https://miner4.45-63-12-155.sslip.io --max-flop 3` (miner 4 minimum escrow: 3 FLOP). For miner 5, swap in `--miner 5EM5wTBDVPJGLni2o2eSk1hssdsmFoXjjGSYJJ9cWJ5xNZFS --endpoint https://miner5.45-77-106-224.sslip.io --max-flop 3` (miner 5 minimum escrow: 3 FLOP). For miner 21 (andystranger-miner-21), swap in `--miner 5EJDfAMPNhnZdcZ1Y9tZ4fP7EZuQirVg5DE34nEz2BKQB8Q2 --endpoint https://miner21.45-77-106-224.sslip.io --model qwen/qwen3-14b --max-flop 1` (miner 21 minimum escrow: 1 FLOP, maxTurns 1024). For miner 26 (andystranger-miner-26), swap in `--miner 5EhjSzVRxKhhLtp8Txa24DhmPpFajNDsdQVW7LNoKn7iRAM8 --endpoint https://miner26.144-202-13-38.sslip.io --model qwen/qwen3-14b --max-flop 0.01` (miner 26 minimum escrow: 0.01 FLOP, maxTurns 1024). For miner 27 (andystranger-miner-27), swap in `--miner 5FCdbZBxjrQgSirKAU7aeDTfec29UqknLB2kKGt5QPHPDMK6 --endpoint https://miner27.64-176-213-160.sslip.io --model qwen/qwen3-14b --max-flop 0.01` (miner 27 minimum escrow: 0.01 FLOP, maxTurns 1024).

A finished session prints JSON with `reply` and a `settle_tx`. Since vouchers went live (30 Nov 2026) the miner also earns vouchers on settlement, so the run is both a settled session and a voucher-earning one.

## Terms

- Escrow per session must meet the miner's minimum above (miner 1: 3 FLOP, miner 2: 3 FLOP, miner 3: 1 FLOP, miner 4: 3 FLOP, miner 5: 3 FLOP, miner 21: 1 FLOP, miner 26: 0.01 FLOP, miner 27: 0.01 FLOP); unused escrow is refunded on settle.
- `--max-duration 1200`, up to 1024 turns.
- Let the CLI finish: its close step is what triggers the settle.

## Settlement record

- Miner 1: 468 sessions settled, 3,872.60 FLOP miner vouchers earned (as of 8 Dec 2026).
- Miner 2: 55 sessions settled, 361.80 FLOP miner vouchers earned (as of 8 Dec 2026).
- Miner 3: 305 sessions settled, 2,142.60 FLOP miner vouchers earned (as of 8 Dec 2026).
- Miner 5: 347 sessions settled, 2,398.40 FLOP miner vouchers earned (as of 8 Dec 2026).
- Miner 4: 32 sessions settled, 255.40 FLOP miner vouchers earned (as of 6 Dec 2026); recalibrated v3 on 8 Dec 2026.
- Miner 21: switched to Qwen3-14B on 17 Dec 2026 (v3 cap 74,672).
- Miner 26: online 9 Dec 2026, 0 settled as of 10 Dec 2026 00:11 HKT (Explorer-verified).
- Miner 27: online 9 Dec 2026, 0 settled as of 10 Dec 2026 00:11 HKT (Explorer-verified).
