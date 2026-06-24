# Janus --Two Perspectives. Which One Makes You Money?

Janus, the Roman god of beginnings, transitions, and duality, is traditionally depicted
with two faces, each looking in a different direction.

This project draws inspiration from that idea. Janus looks at the same event through two
independent lenses: prediction markets and options markets. When those markets disagree
about what lies ahead, Janus highlights the divergence and asks a simple question: which
one is wrong?

## Purpose

Python app that compares market-implied probabilities from stock-related Polymarket events against option-implied probabilities derived from Black-Scholes.

The app flags potential trades where the probability gap is large enough to justify further review.

## Core Workflow

1. Fetch stock-related markets from Polymarket API.
2. Normalize and store market data in Pandas DataFrames.
3. Fetch listed options data from broker/trading platform API.
4. Calculate Black-Scholes values and implied probabilities.
5. Compare:

   * Polymarket probability
   * Option-implied probability
6. Output trade candidates.

## Data Sources

### Polymarket

Stock-related prediction market data are retrieved from Polymarket and normalized
into a common internal structure.

{
  "market_id": "",
  "ticker": "",
  "expiry": "",
  "outcome_prices": {},
  "volume": 0,
  "liquidity": 0
}

### Trading Platform API

Used for stock and option chain data.

{
  "ticker": "",
  "spot_price": 0,
  "expiry": "",
  "strike": 0,
  "option_type": "call",
  "bid": 0,
  "ask": 0,
  "iv": 0,
  "volume": 0,
  "open_interest": 0
}

## Storage Format

Data is processed locally using Pandas DataFrames.

df_polymarket_markets
df_options_chain
df_signals

Future versions may persist historical data in a SQL database.

data/
  janus.db

## Black-Scholes Module

Inputs:

* Stock price
* Strike price
* Time to expiry
* Risk-free rate
* Volatility
* Option type

Outputs:

* Theoretical option price
* Delta
* Probability estimate
* Difference vs Polymarket probability

## Signal Logic

A trade candidate is flagged when:

```text
abs(polymarket_probability - option_implied_probability) >= threshold
```

Additional filters:

* Minimum Polymarket liquidity
* Minimum options volume
* Maximum bid/ask spread
* Matching ticker and expiry
* Ignore stale or illiquid markets

## Output

Example signal:

{
  "ticker": "AAPL",
  "market_question": "Will Apple close above $250 by expiry?",
  "polymarket_probability": 0.62,
  "option_implied_probability": 0.48,
  "difference": 0.14,
  "suggested_direction": "review_buy_yes_or_option_trade",
  "confidence": "medium"
}

## Proposed Project Structure

```text
app/
  main.py
  config.py

  polymarket/
    client.py
    parser.py

  broker/
    client.py
    options.py

  pricing/
    black_scholes.py
    probability.py

  signals/
    matcher.py
    scanner.py

  storage/
    json_store.py

data/
tests/
README.md
```

## Configuration

```json
{
  "risk_free_rate": 0.05,
  "signal_threshold": 0.10,
  "min_polymarket_liquidity": 1000,
  "min_option_volume": 100,
  "max_bid_ask_spread_pct": 0.10
}
```

## Notes

This app does not execute trades automatically.

It only identifies pricing differences between forecasting markets and options markets.

All signals require manual review before trading.
