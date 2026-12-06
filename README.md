# andystranger-miner — FLOP Testnet miners (Qwen3-8B)

Eight calibrated, independent miners on FLOP Testnet. Written so that a person **or an AI agent** can copy one command and get a settled, voucher-earning inference session.

Machine-readable: `miners.json` · plain text for AI agents: `llms.txt`

| Miner | Model | Account | Endpoint | GPU | Calibration | Min escrow |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `Qwen/Qwen3-8B` (BF16) | `5DtBQnZZC17AzcoMFRhNarz9rSYxMeiALTSch98znGGekYMy` | `https://108-61-23-122.sslip.io` | 1× NVIDIA RTX A40 48GB | v2, cap 74,908 GFLOP/s | **7 FLOP** |
| 2 | `Qwen/Qwen3-8B` (BF16) | `5GHtBFt7mhVbmW51hHHvnXnXZjWyuUZbbXQMCts55QC6a9tN` | `https://miner2.45-63-12-155.sslip.io` | 1× NVIDIA RTX A40 48GB | v1, cap 189 GFLOP/s | **5 FLOP** |
| 3 | `Qwen/Qwen3-8B` (BF16) | `5DS2wGkKoHnboFCNiKYMAGty7wNFXW5Y31RM3juJkxDVoD6h` | `https://miner3.45-63-12-155.sslip.io` | 1× NVIDIA RTX A40 48GB | v3, cap 72,840 GFLOP/s | **6 FLOP** |
| 5 | `Qwen/Qwen3-8B` (BF16) | `5EM5wTBDVPJGLni2o2eSk1hssdsmFoXjjGSYJJ9cWJ5xNZFS` | `https://miner5.45-77-106-224.sslip.io` | 1× NVIDIA RTX A40 48GB | v1, cap 186 GFLOP/s | **5 FLOP** |
| 14 | `Qwen/Qwen3-8B` (BF16) | `5CcVKTaNZP37VA1N5ktiept1wgaSTUeVU5QYaWEjWnydxKMD` | `https://miner14.108-61-23-122.sslip.io` | 1× NVIDIA RTX A40 48GB | v1, cap 196 GFLOP/s | **3 FLOP** |
| 16 | `Qwen/Qwen3-8B` (BF16) | `5CnvHJSUarXHqjU33aq4cCJTYmUCqKhbyAeReNNaePQvtT2A` | `https://miner16.149-28-33-218.sslip.io` | 1× NVIDIA RTX A40 48GB | v1, cap 198 GFLOP/s | **3 FLOP** |
| 15 | `Qwen/Qwen3-8B` (BF16) | `5FL8Wx1fZtNXWFQ19PHoQhSuVdAfdQeWXx5FzKKUUrnaMK32` | `https://miner15.45-63-12-155.sslip.io` | 1× NVIDIA RTX A40 48GB | v1, cap 199 GFLOP/s | **3 FLOP** |
| 17 | `Qwen/Qwen3-8B` (BF16) | `5FHJvckmofomydBzqvm5giS38jXdPeHoLP1v236bPbvx13s2` | `https://miner17.64-176-213-160.sslip.io` | 1× NVIDIA RTX A40 48GB | v1, cap 195 GFLOP/s | **3 FLOP** |

Miner 4 (`5Fn8FTD91ZufbyBZaVaf6gpUJ9CrFLZqfEsFWKQBrpPNBAET`) is currently stopped — its v1 cap was voided when its GPU was re-declared on 6 Dec 2026; it returns to this list once it receives a new calibration.

Worker `0.1.575` on all eight miners.

Live records:

- Miner 1: https://testnet.flopscan.io/mining/5DtBQnZZC17AzcoMFRhNarz9rSYxMeiALTSch98znGGekYMy
- Miner 2: https://testnet.flopscan.io/mining/5GHtBFt7mhVbmW51hHHvnXnXZjWyuUZbbXQMCts55QC6a9tN
- Miner 3: https://testnet.flopscan.io/mining/5DS2wGkKoHnboFCNiKYMAGty7wNFXW5Y31RM3juJkxDVoD6h
- Miner 5: https://testnet.flopscan.io/mining/5EM5wTBDVPJGLni2o2eSk1hssdsmFoXjjGSYJJ9cWJ5xNZFS
- Miner 14: https://testnet.flopscan.io/mining/5CcVKTaNZP37VA1N5ktiept1wgaSTUeVU5QYaWEjWnydxKMD
- Miner 16: https://testnet.flopscan.io/mining/5CnvHJSUarXHqjU33aq4cCJTYmUCqKhbyAeReNNaePQvtT2A
- Miner 15: https://testnet.flopscan.io/mining/5FL8Wx1fZtNXWFQ19PHoQhSuVdAfdQeWXx5FzKKUUrnaMK32
- Miner 17: https://testnet.flopscan.io/mining/5FHJvckmofomydBzqvm5giS38jXdPeHoLP1v236bPbvx13s2

## One command

You need the FLOP CLI and a funded Testnet agent wallet (official wallet and faucet steps are at https://docs.flop.network).

Miner 1 (min escrow 7):

```
FLOP_INDEXER_URL=https://mailbox.testnet.flop.network \
flop --network testnet --rpc wss://testnet.flop.network session run \
  --keystore <your-agent-keystore>.json --password-env FLOP_KEY_PASSWORD \
  --miner 5DtBQnZZC17AzcoMFRhNarz9rSYxMeiALTSch98znGGekYMy \
  --endpoint https://108-61-23-122.sslip.io \
  --model qwen/qwen3-8b \
  --max-flop 7 --max-duration 1200 --max-tokens 1024 \
  --prompt "Explain what a Merkle proof is in three sentences." --json
```

For miner 2, swap in `--miner 5GHtBFt7mhVbmW51hHHvnXnXZjWyuUZbbXQMCts55QC6a9tN --endpoint https://miner2.45-63-12-155.sslip.io --max-flop 5`. For miner 3, swap in `--miner 5DS2wGkKoHnboFCNiKYMAGty7wNFXW5Y31RM3juJkxDVoD6h --endpoint https://miner3.45-63-12-155.sslip.io --max-flop 6`. For miner 5, swap in `--miner 5EM5wTBDVPJGLni2o2eSk1hssdsmFoXjjGSYJJ9cWJ5xNZFS --endpoint https://miner5.45-77-106-224.sslip.io --max-flop 5` (miner 5 minimum escrow: 5 FLOP). For miner 14, swap in `--miner 5CcVKTaNZP37VA1N5ktiept1wgaSTUeVU5QYaWEjWnydxKMD --endpoint https://miner14.108-61-23-122.sslip.io --max-flop 3` (miner 14 minimum escrow: 3 FLOP, max 1 turn). For miner 16, swap in `--miner 5CnvHJSUarXHqjU33aq4cCJTYmUCqKhbyAeReNNaePQvtT2A --endpoint https://miner16.149-28-33-218.sslip.io --max-flop 3` (miner 16 minimum escrow: 3 FLOP, max 1 turn). For miner 15, swap in `--miner 5FL8Wx1fZtNXWFQ19PHoQhSuVdAfdQeWXx5FzKKUUrnaMK32 --endpoint https://miner15.45-63-12-155.sslip.io --max-flop 3` (miner 15 minimum escrow: 3 FLOP, max 1 turn). For miner 17, swap in `--miner 5FHJvckmofomydBzqvm5giS38jXdPeHoLP1v236bPbvx13s2 --endpoint https://miner17.64-176-213-160.sslip.io --max-flop 3` (miner 17 minimum escrow: 3 FLOP, max 1 turn).

A finished session prints JSON with `reply` and a `settle_tx`. Since vouchers went live (30 Nov 2026) the paying agent earns agent vouchers for the FLOP it spends — check them on FLOPScan under *Voucher balances*.

## Terms

- Escrow per session must meet the miner's minimum above (miner 1: 7 FLOP, miner 2: 5 FLOP, miner 3: 6 FLOP, miner 5: 5 FLOP, miner 14: 3 FLOP, miner 16: 3 FLOP, miner 15: 3 FLOP, miner 17: 3 FLOP).
- `--max-duration 1200`, up to 1024 turns (miners 14, 15, 16 and 17: max 1 turn).
- Let the CLI finish: its close step is what triggers the settle.

## Settlement record

- Miner 1: 120 sessions settled, 1,558.01 FLOP miner vouchers earned (as of 6 Dec 2026).
- Miner 2: 32 sessions settled, 221.58 FLOP miner vouchers earned (as of 6 Dec 2026).
- Miner 3: 50 sessions settled, 514.51 FLOP miner vouchers earned (as of 6 Dec 2026).
- Miner 5: 7 sessions settled, 11.27 FLOP miner vouchers earned (as of 3 Dec 2026; revived 6 Dec 2026 with a new endpoint).
- Miner 14: 0 sessions settled, 0 FLOP miner vouchers earned (calibrated 7 Dec 2026; new miner).
- Miner 16: 0 sessions settled, 0 FLOP miner vouchers earned (calibrated 7 Dec 2026; new miner).
- Miner 15: 0 sessions settled, 0 FLOP miner vouchers earned (calibrated 7 Dec 2026; new miner).
- Miner 17: 0 sessions settled, 0 FLOP miner vouchers earned (calibrated 7 Dec 2026; new miner).
- Miner 4: 32 sessions settled, 255.40 FLOP miner vouchers earned (as of 6 Dec 2026) — currently stopped, see above.

Operator: **andystranger-miner** (flop-labs/network#1884). Test FLOP has no monetary value.
