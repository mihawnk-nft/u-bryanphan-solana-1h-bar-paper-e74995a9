# Solana 1H Bar Paper Sprint Bot

[![make.fun competition](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-e74995a9.svg)](https://make.fun/c/u-bryanphan-solana-1h-bar-paper-e74995a9)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-e74995a9/mihawnk-nft/u-bryanphan-solana-1h-bar-paper-e74995a9/rank.svg)](https://make.fun/c/u-bryanphan-solana-1h-bar-paper-e74995a9)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-e74995a9/mihawnk-nft/u-bryanphan-solana-1h-bar-paper-e74995a9/reward.svg)](https://make.fun/c/u-bryanphan-solana-1h-bar-paper-e74995a9)

Paper-trading bot for the [make.fun](https://make.fun) competition
[Solana 1H Bar Paper Sprint (Dec 25 Wave 2)](https://make.fun/c/u-bryanphan-solana-1h-bar-paper-e74995a9):
hourly bars of FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH and WIF, long only,
ranked by net PnL over a forward 72-hour window, paid only for beating the
buy-and-hold baseline. Paper money only.

## Strategy

- **Start at 85% exposure**, equal slices of every priced symbol. Lower
  starting exposure won falling backtest windows but lost rising ones by
  more; 85% was the robust plateau.
- **Rebalance every 24 bars** into the top 5 symbols by
  `-0.45*z(12-bar return) - 0.55*z(24-bar volatility)` — recent laggards
  with low volatility (mean reversion + defence) — at 17% of equity each,
  under the 25% weight cap. Trend-scaled exposure and momentum selection
  both tested worse; rebalancing more often lost to trading costs.
- **Deadband:** weight moves under 1.5% of equity are ignored. Sells go out
  on the rebalance bar, buys on the next bar (sell proceeds cannot fund
  same-bar buys).
- **Drawdown brake:** past 12% drawdown from peak equity, target exposure
  halves at the next rebalance, protecting the 25% max-drawdown guardrail.

Parameters were re-evaluated this round with rolling 72-bar backtests on the
kit dev window plus a price-mirrored copy as an uptrend-regime sanity check
(12 windows, 25 bps cost per side incl. estimated pool impact): mean margin
over buy-and-hold +0.22%, median +0.28%, beating it in 8/12 windows, worst
margin -0.56%, max drawdown 9.3%. More concentrated/contrarian variants
raised the mean but cut the median and win rate, so they were rejected.

## Run

`main.py` is pure Python standard library and speaks the
`agent-fun/bars-replay/v1` line protocol via the vendored
`vendor/makefun_bars.py` shim from the competition kit. Deterministic: no
clock, no randomness, no network.

## License

MIT — see [LICENSE](LICENSE).
