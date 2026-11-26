# Demo validation checklist

Do not enable live trading from this prototype. Use only demo/test environments.

## Configuration assertions
- [ ] `/demo/risk-profile` returns 0.5% risk and 2x Futures demo leverage.
- [ ] `$100` reference balance yields a `$0.50` maximum planned loss per trade.
- [ ] Daily drawdown lockout triggers at the configured `$3` cap.
- [ ] Two consecutive losses pause new entries.
- [ ] Only one concurrent position is permitted.
- [ ] Every candidate order has a stop-loss plan before sizing.
- [ ] Missing or stale candle/quote data blocks new entries.

## Strategy validation
- [ ] H1 trend filter and M15 entry conditions are specified before backtesting.
- [ ] Include spread, fees, funding (Futures), slippage and execution latency.
- [ ] Backtest across trending, ranging and high-volatility regimes.
- [ ] Use out-of-sample / walk-forward evaluation; avoid tuning on the test set.
- [ ] Run paper trading long enough to cover multiple market regimes.
- [ ] Reconcile order state after timeouts; never blindly retry an uncertain order.

## Safety
- [ ] Binance Spot and Futures use separate adapters and credentials.
- [ ] Exness instrument contract metadata is fetched from the official account/API.
- [ ] API keys stay on the backend; no withdrawal permission.
- [ ] Kill switch and immutable audit log are tested.
- [ ] Live order endpoint remains locked.
