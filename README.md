# andystranger-miner — FLOP Testnet miners (Qwen3-8B)

Four calibrated, independent miners on FLOP Testnet. Written so that a person **or an AI agent** can copy one command and get a settled, voucher-earning inference session.

Machine-readable: `miners.json` · plain text for AI agents: `llms.txt`

| Miner | Model | Account | Endpoint | GPU | Calibration | Min escrow |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `Qwen/Qwen3-8B` (BF16) | `5DtBQnZZC17AzcoMFRhNarz9rSYxMeiALTSch98znGGekYMy` | `https://108-61-23-122.sslip.io` | 1× NVIDIA RTX A40 48GB | v2, cap 74,908 GFLOP/s | **3 FLOP** |
| 3 | `Qwen/Qwen3-8B` (BF16) | `5DS2wGkKoHnboFCNiKYMAGty7wNFXW5Y31RM3juJkxDVoD6h` | `https://miner3.45-63-12-155.sslip.io` | 1× NVIDIA RTX A40 48GB | v3, cap 72,840 GFLOP/s | **5 FLOP** |
| 5 | `Qwen/Qwen3-8B` (BF16) | `5EM5wTBDVPJGLni2o2eSk1hssdsmFoXjjGSYJJ9cWJ5xNZFS` | `https://miner5.45-77-106-224.sslip.io` | 1× NVIDIA RTX A40 48GB | v2, cap 73,630 GFLOP/s | **5 FLOP** |
| 22 | `Qwen/Qwen3-8B` (BF16) | `5HjKEtUfLY9zQFwYoU1WN5FTJzNRiAfYCW1yvqwZRMQcnuso` | `https://miner22.64-176-213-160.sslip.io` | 1× NVIDIA RTX A40 48GB | v2, cap 74,090 GFLOP/s | **1 FLOP** |

Miner 4 (`5Fn8FTD91ZufbyBZaVaf6gpUJ9CrFLZqfEsFWKQBrpPNBAET`) is currently stopped — its v1 cap was voided when its GPU was re-declared on 6 Dec 2026; it returns to this list once it receives a new calibration.

Worker `0.1.575` on all four miners.

Live records:

- Miner 1: https://testnet.flopscan.io/mining/5DtBQnZZC17AzcoMFRhNarz9rSYxMeiALTSch98znGGekYMy
- Miner 3: https://testnet.flopscan.io/mining/5DS2wGkKoHnboFCNiKYMAGty7wNFXW5Y31RM3juJkxDVoD6h
- Miner 5: https://testnet.flopscan.io/mining/5EM5wTBDVPJGLni2o2eSk1hssdsmFoXjjGSYJJ9cWJ5xNZFS
- Miner 22: https://testnet.flopscan.io/mining/5HjKEtUfLY9zQFwYoU1WN5FTJzNRiAfYCW1yvqwZRMQcnuso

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

For miner 3, swap in `--miner 5DS2wGkKoHnboFCNiKYMAGty7wNFXW5Y31RM3juJkxDVoD6h --endpoint https://miner3.45-63-12-155.sslip.io --max-flop 5` (miner 3 minimum escrow: 5 FLOP). For miner 5, swap in `--miner 5EM5wTBDVPJGLni2o2eSk1hssdsmFoXjjGSYJJ9cWJ5xNZFS --endpoint https://miner5.45-77-106-224.sslip.io --max-flop 5` (miner 5 minimum escrow: 5 FLOP). For miner 22, swap in `--miner 5HjKEtUfLY9zQFwYoU1WN5FTJzNRiAfYCW1yvqwZRMQcnuso --endpoint https://miner22.64-176-213-160.sslip.io --max-flop 1` (miner 22 minimum escrow: 1 FLOP).

A finished session prints JSON with `reply` and a `settle_tx`. Since vouchers went live (30 Nov 2026) the paying agent earns agent vouchers for the FLOP it spends — check them on FLOPScan under *Voucher balances*.

## Terms

- Escrow per session must meet the miner's minimum above (miner 1: 3 FLOP, miner 3: 5 FLOP, miner 5: 5 FLOP, miner 22: 1 FLOP).
- `--max-duration 1200`, up to 1024 turns.
- Let the CLI finish: its close step is what triggers the settle.

## Settlement record

- Miner 1: 445 sessions settled, 3,683.50 FLOP miner vouchers earned (as of 8 Dec 2026).
- Miner 3: 287 sessions settled, 2,040.80 FLOP miner vouchers earned (as of 8 Dec 2026).
- Miner 5: 336 sessions settled, 2,316.70 FLOP miner vouchers earned (as of 8 Dec 2026).
- Miner 22: 32 sessions settled, 129.70 FLOP miner vouchers earned (as of 8 Dec 2026).
- Miner 4: 32 sessions settled, 255.40 FLOP miner vouchers earned (as of 6 Dec 2026) — currently stopped, see above.

Operator: **andystranger-miner** (flop-labs/network#1884). Test FLOP has no monetary value.
