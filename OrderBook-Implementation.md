# What's an order book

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

# Matching engine

Usually paper trading fills all order you raised, while in live trading, some orders can be cancelled due to liquidity reasons. Either case it's the exchange's job to match orders and determine whether my order can be filled. In backtesting, modelized simulation on matching system is a niche. It's also expensive to buy level 2 data just to simulate order matching. Therefore to keep things simple, `MatchingEngine` executes order randomly.