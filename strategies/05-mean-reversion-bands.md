# Mean reversion with bands

> Educational example. Not investment advice. Run on paper first.

## Idea

Buy when the price is unusually low against its recent average, and exit when it returns near that average.

## Rules to paste

```text
Watch QQQ. Compute the 20-day average and the standard deviation of the last 20 daily closes.
If the price is more than 2 standard deviations below the 20-day average and I hold no position, buy with 5% of the paper balance.
Sell when the price returns to the 20-day average.
Also sell if the price falls 6% below my entry price.
```

## Markets

US ETFs, or liquid crypto pairs such as BTC/USD.

## What to watch in paper trading

- Whether entries cluster in one falling stretch.
- How the stop compares with the average-return exit.
- How long positions stay open.

## Risks and limits

- A price far below its average can keep moving away from it.
- In a strong downtrend this rule can enter again and again.
- The stop limits one trade, not a series of trades.
- You can lose real money, including everything you put in. Paper results do not predict live results.
- US stock data from IEX may be delayed up to 15 minutes, and IEX is one exchange, not a consolidated quote.
- Rules checked every five minutes cannot react to faster moves.
