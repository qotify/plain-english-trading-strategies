# RSI pullback with a stop

> Educational example. Not investment advice. Run on paper first.

## Idea

Buy a short drop inside a longer uptrend, and cap the loss with a stop.

## Rules to paste

```text
Watch AAPL. If the 14-day RSI drops below 30 while the price is above its 200-day average, and I hold no position, buy with 5% of the paper balance.
Sell when the 14-day RSI rises above 55.
Also sell if the price falls 4% below my entry price.
After any sale, do not enter again for two days.
```

## Markets

US stocks and ETFs. Crypto pairs can use the same wording with a wider stop.

## What to watch in paper trading

- How often the stop fires compared with the RSI exit.
- Whether the two-day pause avoids repeat entries.
- Whether the RSI level is reached at all. If it rarely is, the agent will rarely trade.

## Risks and limits

- A falling price can keep falling after the entry.
- A stop can sell at a worse price than the stop level, especially in fast markets.
- A 5% size is an example. Pick a size you can afford to lose.
- You can lose real money, including everything you put in. Paper results do not predict live results.
- US stock data from IEX may be delayed up to 15 minutes, and IEX is one exchange, not a consolidated quote.
- Rules checked every five minutes cannot react to faster moves.
