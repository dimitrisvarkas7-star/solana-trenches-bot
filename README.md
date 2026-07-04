# Solana Trenches Bot — Real-Time pump.fun Copy-Trading Engine

**A production-grade, event-driven copy-trading system for Solana.** It watches "smart money" wallets over WebSocket streams and mirrors their pump.fun bonding-curve trades in real time — with a latency-aware paper-trading engine, a 3-layer missed-sell detection system, and a validation-first workflow: nothing goes live before the paper engine (real latency, fee and slippage modeling) says it should.

> 🔒 **The source code is private.** This page is an engineering showcase.
> Access to the full codebase (~6,500 lines of Python) is available on request for clients and technical reviewers.

![Python](https://img.shields.io/badge/Python-3.12-blue) ![Solana](https://img.shields.io/badge/Solana-mainnet-purple) ![asyncio](https://img.shields.io/badge/async-asyncio-green) ![Source](https://img.shields.io/badge/source-private-lightgrey)

---

## What it does

- **Tracks pro trader wallets live** via Helius `logsSubscribe` WebSocket — no polling, push-based, ~50ms detection.
- **Zero-RPC buy detection:** mint + price are parsed directly from the pump.fun `TradeEvent` in the WS logs. RPC is only a fallback — saves hundreds of ms per signal.
- **Pure mirror strategy:** enters when the whale buys, exits when the whale sells (mint-matched). Multi-position per wallet, DCA guard, position caps.
- **Risk layer:** dynamic sizing (6% of equity per trade, clamped 0.1–0.8 SOL), stale-position backstop (double-confirmed on-chain), "dead-bag" cleanup for rugged tokens.
- **Live execution:** builds the current pump.fun instruction (13 accounts), signs locally, submits via Jito bundles with priority fees, confirms and retries.
- **Migration-aware exits:** Jupiter v6 swap fallback when a token has migrated off the bonding curve to Raydium.
- **Telegram alerts, structured logging, crash-safe persistence** (coalesced off-loop state saves).

## Architecture

```mermaid
flowchart LR
    WS["Helius WebSocket<br/>logsSubscribe"] --> WT["WalletTracker<br/>per-wallet ordered dispatch<br/>+ gap recovery"]
    WT -->|"zero-RPC TradeEvent parse"| ROUTER["Signal Router"]
    ROUTER --> RISK["Risk Layer<br/>dynamic sizing · DCA guard · caps"]
    RISK --> PAPER["Paper Executor<br/>latency-aware fills,<br/>real slippage model"]
    RISK --> LIVE["Live Executor<br/>pump.fun ix build · Jito bundles"]
    LIVE --> CHAIN[("Solana mainnet")]
    WT --> SELL1["Sell L1: whale Sell instruction (~50ms)"]
    AW["AccountWatcher<br/>accountSubscribe"] --> SELL2["Sell L2: ATA balance-decrease push (~100ms)"]
    HM["Health Monitor"] --> SELL3["Sell L3: on-chain poll fallback"]
    SELL1 & SELL2 & SELL3 --> EXIT["Mirror exit"]
```

**3-layer missed-sell detection** — the part I'm most proud of. A copy-trader that misses the whale's *exit* holds a bag to zero. Three independent layers guarantee the exit signal:

| Layer | Mechanism | Latency |
|---|---|---|
| 1 | `Instruction: Sell` parsed from whale's WS logs | ~50 ms |
| 2 | Native push on ANY token-account balance decrease | ~100 ms |
| 3 | Periodic position health poll (last resort) | seconds |

**Anti-deadlock design:** per-wallet `asyncio.Lock` held only during state mutation — never during I/O. Price resolution runs outside locks with a 2s hard timeout and guaranteed fallback, so a hung RPC can never freeze a position.

## Latency-aware paper trading

Most paper trading lies to you. This engine doesn't:

- Fills are simulated **at the price after a configurable copy-delay** (`PAPER_LATENCY_SEC`), on both entry and exit — killing the fake "all-win" results naive paper modes produce.
- Real fee model: priority fees + Jito tips + pump.fun 1%/side.
- Slippage modeled at 15% (1500 bps) — trench reality.

## Sample session (paper)

```
19:32:58  ==================================================================
19:32:58    TRENCHES COPY BOT · PAPER MODE  (virtual SOL, no on-chain tx)
19:32:58  ==================================================================
19:32:58    Buy size      : 6% equity [0.10-0.80]  Slippage : 15.0% (1500 bps)
19:32:58    Jito tip      : 0.0010 SOL             Priority : 2000000 µlam/CU
19:32:58    Sell detect   : Instruction: Sell (whale WS logs ONLY)
19:32:58    Stuck backstop: after 30min stuck (double-confirmed)
19:32:58    Dead-bag exit : close if held >60min & down >60%
19:32:58    Raydium exit  : Jupiter v6 swap fallback when curve migrated
19:32:58  ------------------------------------------------------------------
19:32:58    Tracking 4 pro wallet(s):  JIJO · CENTED · THEO · FFEJ
19:32:58  ------------------------------------------------------------------
19:32:58    TOTAL EQUITY  :     1.3940 SOL
19:32:58    P&L (equity)  : +0.3940 SOL  (+39.4%)
19:32:58    Closed trades : 62  (W:26 L:35  WR 42.6%)
19:32:58    Fees paid     : 0.6400 SOL  (priority + Jito)
```

## On-chain research the bot produced

Beyond trading, the system doubled as a research instrument. Original market-microstructure findings, all verified on-chain:

1. **Leaderboard PnL is misleading for copy-trading.** GMGN/Nansen show a trader's *total* profit across all venues. On-chain verification of ~25 "profitable" wallets showed nearly all of that profit comes from **Raydium/migrated tokens** — not the bonding-curve trades a copier would mirror.
2. **Latency is the dominant cost on sub-minute trades.** A copier enters after the leader and exits after the leader; on fast bonding-curve scalps that delay is structural, not a bug. A serious copy-trading product must target slower, larger moves (migrated tokens) — which is exactly what this engine's Raydium expansion path was designed for.
3. **Returns concentrate in outliers.** Copy-trading P&L is driven by a few big winners — so sizing, slot management and rug-cleanup (the dynamic sizing + dead-bag logic above) matter more than entry timing.

This validation-first loop — measure, verify on-chain, let data set the roadmap — is built into every system I ship. The engine (WS pipeline, position state machine, risk layer, executors) is strategy-agnostic and reusable for any wallet-tracking or DEX-automation product.

## Tech stack

`Python 3.12` · `asyncio` · `websockets` · Helius RPC/WS · PumpPortal Local API · Jito bundles · Jupiter v6 · Telegram Bot API

## About

Built solo by **Dimitris Varkas** — self-taught developer from Crete, Greece, building trading automation and Solana tooling.
📫 Want a bot like this (or the source)? Reach me via [Superteam Earn](https://earn.superteam.fun/) or GitHub issues.

*© 2026 Dimitris Varkas. All rights reserved. No license is granted for reuse of the concepts-as-code described here.*
