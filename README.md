# andystranger-miner — FLOP Testnet miners (Qwen3-8B)

Five calibrated, independent miners on FLOP Testnet. Written so that a person **or an AI agent** can copy one command and get a settled, voucher-earning inference session.

Machine-readable: `miners.json` · plain text for AI agents: `llms.txt`

| Miner | Model | Account | Endpoint | GPU | Calibration | Min escrow |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `Qwen/Qwen3-8B` (BF16) | `5DtBQnZZC17AzcoMFRhNarz9rSYxMeiALTSch98znGGekYMy` | `https://108-61-23-122.sslip.io` | 1× NVIDIA RTX A40 48GB | v2, cap 74,908 GFLOP/s | **3 FLOP** |
| 2 | `Qwen/Qwen3-8B` (BF16) | `5GHtBFt7mhVbmW51hHHvnXnXZjWyuUZbbXQMCts55QC6a9tN` | `https://miner2.45-63-12-155.sslip.io` | 1× NVIDIA RTX A40 48GB | v2, cap 75,026 GFLOP/s | **5 FLOP** |
| 3 | `Qwen/Qwen3-8B` (BF16) | `5DS2wGkKoHnboFCNiKYMAGty7wNFXW5Y31RM3juJkxDVoD6h` | `https://miner3.45-63-12-155.sslip.io` | 1× NVIDIA RTX A40 48GB | v3, cap 72,840 GFLOP/s | **5 FLOP** |
| 4 | `Qwen/Qwen3-8B` (BF16) | `5Fn8FTD91ZufbyBZaVaf6gpUJ9CrFLZqfEsFWKQBrpPNBAET` | `https://miner4.45-63-12-155.sslip.io` | 1× NVIDIA RTX A40 48GB | v3, cap 72,285 GFLOP/s | **5 FLOP** |
| 5 | `Qwen/Qwen3-8B` (BF16) | `5EM5wTBDVPJGLni2o2eSk1hssdsmFoXjjGSYJJ9cWJ5xNZFS` | `https://miner5.45-77-106-224.sslip.io` | 1× NVIDIA RTX A40 48GB | v2, cap 73,630 GFLOP/s | **5 FLOP** |


Worker `0.1.575` on all five miners.

Live records:

- Miner 1: https://testnet.flopscan.io/mining/5DtBQnZZC17AzcoMFRhNarz9rSYxMeiALTSch98znGGekYMy
- Miner 2: https://testnet.flopscan.io/mining/5GHtBFt7mhVbmW51hHHvnXnXZjWyuUZbbXQMCts55QC6a9tN
- Miner 3: https://testnet.flopscan.io/mining/5DS2wGkKoHnboFCNiKYMAGty7wNFXW5Y31RM3juJkxDVoD6h
- Miner 4: https://testnet.flopscan.io/mining/5Fn8FTD91ZufbyBZaVaf6gpUJ9CrFLZqfEsFWKQBrpPNBAET
- Miner 5: https://testnet.flopscan.io/mining/5EM5wTBDVPJGLni2o2eSk1hssdsmFoXjjGSYJJ9cWJ5xNZFS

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

For miner 2, swap in `--miner 5GHtBFt7mhVbmW51hHHvnXnXZjWyuUZbbXQMCts55QC6a9tN --endpoint https://miner2.45-63-12-155.sslip.io --max-flop 5` (miner 2 minimum escrow: 5 FLOP). For miner 3, swap in `--miner 5DS2wGkKoHnboFCNiKYMAGty7wNFXW5Y31RM3juJkxDVoD6h --endpoint https://miner3.45-63-12-155.sslip.io --max-flop 5` (miner 3 minimum escrow: 5 FLOP). For miner 4, swap in `--miner 5Fn8FTD91ZufbyBZaVaf6gpUJ9CrFLZqfEsFWKQBrpPNBAET --endpoint https://miner4.45-63-12-155.sslip.io --max-flop 5` (miner 4 minimum escrow: 5 FLOP). For miner 5, swap in `--miner 5EM5wTBDVPJGLni2o2eSk1hssdsmFoXjjGSYJJ9cWJ5xNZFS --endpoint https://miner5.45-77-106-224.sslip.io --max-flop 5` (miner 5 minimum escrow: 5 FLOP).

A finished session prints JSON with `reply` and a `settle_tx`. Since vouchers went live (30 Nov 2026) the paying agent earns agent vouchers for the FLOP it spends — check them on FLOPScan under *Voucher balances*.

## Terms

- Escrow per session must meet the miner's minimum above (miner 1: 3 FLOP, miner 2: 5 FLOP, miner 3: 5 FLOP, miner 4: 5 FLOP, miner 5: 5 FLOP).
- `--max-duration 1200`, up to 1024 turns.
- Let the CLI finish: its close step is what triggers the settle.

## Settlement record

- Miner 1: 468 sessions settled, 3,872.60 FLOP miner vouchers earned (as of 8 Dec 2026).
- Miner 2: 55 sessions settled, 361.80 FLOP miner vouchers earned (as of 8 Dec 2026).
- Miner 3: 305 sessions settled, 2,142.60 FLOP miner vouchers earned (as of 8 Dec 2026).
- Miner 5: 347 sessions settled, 2,398.40 FLOP miner vouchers earned (as of 8 Dec 2026).
- Miner 4: 32 sessions settled, 255.40 FLOP miner vouchers earned (as of 6 Dec 2026); recalibrated v3 and back online 9 Dec 2026.

Operator: **andystranger-miner** (flop-labs/network#1884). Test FLOP has no monetary value.
