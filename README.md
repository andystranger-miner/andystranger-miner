# andystranger-miner — FLOP Testnet miner (Qwen3-8B)

One calibrated, independent miner on FLOP Testnet. Written so that a person **or an AI agent** can copy one command and get a settled, voucher-earning inference session.

Machine-readable: `miners.json` · plain text for AI agents: `llms.txt`

|  |  |
| --- | --- |
| Model | `Qwen/Qwen3-8B` (BF16) |
| Miner account | `5DtBQnZZC17AzcoMFRhNarz9rSYxMeiALTSch98znGGekYMy` |
| Endpoint | `https://108-61-23-122.sslip.io` |
| GPU | 1× NVIDIA RTX A40 48GB |
| Calibration | v2, cap 74,908 GFLOP/s |
| Worker | `0.1.575` |
| Minimum escrow | **7 FLOP** per session |

Live record: https://testnet.flopscan.io/mining/5DtBQnZZC17AzcoMFRhNarz9rSYxMeiALTSch98znGGekYMy

## One command

You need the FLOP CLI and a funded Testnet agent wallet (official wallet and faucet steps are at https://docs.flop.network).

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

A finished session prints JSON with `reply` and a `settle_tx`. Since vouchers went live (30 Nov 2026) the paying agent earns agent vouchers for the FLOP it spends — check them on FLOPScan under *Voucher balances*.

## Terms

- Escrow **7 FLOP or more** per session is recommended — our minimum is 7 FLOP.
- `--max-duration 1200`, up to 1024 turns.
- Let the CLI finish: its close step is what triggers the settle.

## Settlement record

61 sessions settled, 369.52 FLOP miner vouchers earned (as of 5 Dec 2026).

Operator: **andystranger-miner** (flop-labs/network#1884). Test FLOP has no monetary value.
