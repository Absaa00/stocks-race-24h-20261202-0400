# NVDAx Momentum Pyramid — +$9.35 on the Dev Window, 31 Trades, 0.87% Max Drawdown

[![make.fun](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/Absaa00/stocks-race-24h-20261202-0400/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/Absaa00/stocks-race-24h-20261202-0400/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400)

A trend-following trading bot for the [make.fun bounty "Race a tokenized stock trading bot live for 24 hours"](https://make.fun/bounty/stocks-race-24h-20261202-0400). It trades four tokenized US stocks (NVDAx, QQQx, SPYx, TSLAx) on 1-minute bars from their Raydium CLMM pools on Solana, with $1,000 of paper money. Simulation only — no real money is traded.

## The bot in numbers (dev window, 1 Dec 2026, 1,440 bars)

- **Net PnL +$9.35** on $1,000 (return +0.93%), verified by `makefun grade-local`
- **31 filled trades** over 2 symbols (NVDAX +$7.42, TSLAX +$1.93; QQQX/SPYX never signalled)
- **Maximum drawdown 0.87%** — far inside the 25% guardrail
- **Fees $4.56**; net PnL at 2x fees still +$4.80
- **Win rate 25%** — few winners, but the winners are 3-4x the losers
- **Deterministic**: the L1 regrade reproduces the action log byte for byte

## Strategy

Trend-following, few but selective trades — "sedikit tapi dalam":

1. A 60-bar return above a per-symbol threshold opens a first leg of 12.5% of equity; a second 12.5% leg follows 5 bars later while the signal persists. NVDAX, the most volatile symbol, uses a 60 bps threshold; the other three use 100 bps.
2. When the 120-bar return reaches +100 bps the trend is confirmed and the bot pyramids a further 25% (position capped at 50% of equity).
3. It banks half the position at +200 bps over the average entry price, then lets the rest run under a 150 bps trailing stop, exiting in two legs (half now, the rest 5 bars later).
4. It exits in full when the 120-bar return fades to zero or below — a dead trend is closed, not ridden down. A 30-bar cooldown follows every full exit.
5. No new entries in the last 40 bars of the window.

A full-size round trip costs ~30–42 bps in fees, slippage and price impact, so entries only fire on confirmed multi-hour moves. The parameters sit on a broad plateau (neighbouring settings all land between +$5 and +$10 with 17–38 trades), not on a single lucky spike.

## Files

- `main.py` — the bot (Python 3.13, standard library only, integer math, deterministic)
- `vendor/makefun_bars.py` — the kit's `agent-fun/bars-replay/v1` protocol shim, copied verbatim from the competition kit
- `LICENSE` — MIT

## Run it

The bot speaks `agent-fun/bars-replay/v1` on stdin/stdout (hello, batches, done) and is graded with the competition kit:

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot . --driver docker
```

## License

MIT — see [LICENSE](LICENSE).
