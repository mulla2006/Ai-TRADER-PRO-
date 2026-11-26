# Venue adapter plan — real account 

## Binance Spot
- Use Spot Testnet credentials and the testnet REST/WebSocket endpoints from current Binance documentation.
- Implement market-data adapter separately from order adapter.
- Validate exchangeInfo filters: LOT_SIZE, PRICE_FILTER, MIN_NOTIONAL / NOTIONAL, quote precision and symbol status.
- Demo orders only. Never share or embed keys in the frontend.

## Binance USDⓈ-M Futures
- Use Binance Futures Demo environment, separate API keys and endpoint from Spot Testnet.
- Start with one-way position mode and isolated margin in demo; explicitly verify account settings before any order.
- Leverage magnifies losses. The risk engine must calculate quantity from stop distance and contract quantity, enforce max notional/leverage caps, and reject missing stop-loss plans.
- Do not carry Spot sizing logic into Futures.

## Exness Forex / XAUUSD
- Connect only through the official Exness API available for the user's account.
- Load actual instrument metadata (contract size, tick size/value, volume step, min/max volume, margin rules, trading sessions).
- Do not assume XAUUSD contract specifications or account currency conversion.

## Shared safety checks
- Reject stale or missing quotes/candles.
- No order if stop loss is absent, quantity cannot be calculated, spread is excessive, or daily loss cap is reached.
- Deduplicate client order IDs; reconcile uncertain order states before retrying.
- Enforce max 1 concurrent position initially, max 2 consecutive losses, daily loss lockout, emergency kill switch and immutable audit trail.
- Paper/demo mode is mandatory until tests and explicit live-trading approval are complete.
