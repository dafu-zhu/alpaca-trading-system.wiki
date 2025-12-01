## What's an order book

An order book is a real-time list of buy and sell orders for a financial instrument, organized by price level. It's what exchanges use to match buyers and sellers.

Previously I was implementing OrderBook wrong:
- My approach: after strategy generates signal and gives out order, put all validate orders in order book
- Correct way: fetch level 2 data from market, put them in order book

In my previous approach I always matching my own order againt myself. To simulate backtesting perfectly right will need level 2 historical data from the market, which is expensive. An alternative way is to simulate a spread for the top 5 orders in level 2 based on the historical market price. This should be good enough since I'm not monitoring an exchange system. Improvement can be done later on a better model to simulate market orders.

For implementation
```
HistoricalGateway -> MarketOrderBook -> OrderBook -> Strategy -> MatchingEngine -> Portfolio updates
```

MarketOrderBook generates an OrderBook object, then MatchingEngine takes in an order and match it against the existing order book. 

## Real Market Order Failure Scenarios

1. Insufficient Liquidity

  Order size exceeds available liquidity at desired price level

  - Order: Buy 1000 @ $100
  - Book: Only 300 available @ $100
  - Result: Partial fill (300) or rejection (depends on TIF)

2. Time-In-Force (TIF) Constraints

  Different order durations:

  - IOC (Immediate or Cancel): Fill what you can immediately, cancel rest
  - FOK (Fill or Kill): Fill completely or reject entirely
  - GTC (Good Till Cancel): Stays in book until filled or cancelled
  - DAY: Expires at end of trading day

3. Slippage Limits

  Price moves unfavorably beyond acceptable threshold
  - Order: Market buy with 2% max slippage
  - Best ask moves from $100 to $103 during execution
  - Result: REJECTED (3% > 2% limit)

4. Risk Management Failures

  RiskEngine already has basic checks (risk_engine.py:16-26):

  - Position limits exceeded
  - Order size too large
  - Insufficient margin/capital

5. Market Conditions

  - Circuit breakers / trading halts
  - Volatility-based rejections
  - Market closed

Key Components

1. Enhanced Order Class (order.py:18-39)
  - Added OrderType (MARKET, LIMIT) and TimeInForce (GTC, IOC, FOK, DAY)
  - Added max_slippage_pct for market order protection
  - Added rejection_reason to track why orders fail
  - New reject() method for proper failure handling

2. Matching Engine (matching_engine.py:27-327)

  Simulates realistic order execution with these failure modes:

  - Insufficient liquidity - Not enough shares available
  - Slippage protection - Execution price too far from expected
  - FOK rejection - Can't fill complete quantity
  - IOC partial fills - Fill what's available, cancel rest
  - Liquidity factor - Simulates competing orders (set < 1.0)

3. Market Order Book Simulator (market_simulator.py:28-355)

  Generates synthetic order books from price/volume data:

  - Realistic spreads - Based on volatility and liquidity
  - Power-law depth - More volume near best prices
  - Market conditions - High/normal/low liquidity profiles
  - Queue simulation - simulate_partial_fills() for realistic positioning