# Wind-down: freqtrade is no longer maintained (1 January 2027)

**Decision (Madan, 1 Jan 2027):** this repo is not active and will not be maintained any further.

## Where it ended
- Hybrid Sleeve trading system on Freqtrade. **Dry-run only. It never placed a live order.**
- Last champion strategy: `TrendFollowingMaxDD` (long-only, BTC/ETH/BNB, 4h, leverage 1, $250 wallet, 1 open trade).
- Last recorded backtest with protections: +9.29%, profit factor 1.27, max drawdown 9.75% (README, 9 Sep 2026). The scoreboard is `docs/ITERATE_SCOREBOARD.md`.
- Last code change on `main`: 5 Oct 2026.

## What was left open (all closed, not merged)
- PR #9 parallel backtest sweep, #10 decision gate and hard limits, #11 two best paper arms side by side. Closed on 1 Jan 2027 as not pursued.
- Open issues #4 to #7 were backlog ideas and operating rules for the parked work. They are not being worked.

## If someone restarts it
- Treat the numbers above as unverified: they are backtests on one period, not live results.
- Nothing here has a live-trading approval. Any live use needs a fresh risk decision from Madan.
- The scoreboard and the closed PRs are the starting point. Do not reuse the dry-run host or any API keys: none are kept in this repo.
