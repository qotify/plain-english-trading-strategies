# Weekly rebalance of two crypto pairs

> Educational example. Not investment advice. Run on paper first.

## Idea

Hold two crypto pairs at fixed target weights and bring them back to target once a week.

## Rules to paste

```text
Track a paper portfolio of BTC/USD and ETH/USD with target weights of 60% and 40%.
Every Sunday at the first check, compute the current weights.
If either weight differs from its target by more than 5 percentage points, trade the difference to return to 60% and 40%.
Otherwise do nothing and log that no rebalance was needed.
```

## Markets

Crypto pairs.

## What to watch in paper trading

- How often the 5-point band triggers.
- Whether the rebalancing trades are small or large.
- How the paper balance moves compared with simply holding both.

## Risks and limits

- Rebalancing sells what rose and buys what fell. That can help or hurt.
- Both assets can fall at the same time.
- Real fees and spreads reduce the results of frequent trades.
- You can lose real money, including everything you put in. Paper results do not predict live results.
- US stock data from IEX may be delayed up to 15 minutes, and IEX is one exchange, not a consolidated quote.
- Rules checked every five minutes cannot react to faster moves.
