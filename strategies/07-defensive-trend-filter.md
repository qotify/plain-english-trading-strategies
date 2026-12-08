# Defensive trend filter

> Educational example. Not investment advice. Run on paper first.

## Idea

Hold a broad ETF only while it trades above its 200-day average, and hold cash otherwise.

## Rules to paste

```text
Watch SPY. If the price closes above its 200-day average and I hold no position, buy with 50% of the paper balance.
If the price closes below its 200-day average, sell the whole position and stay in cash.
After any sale, wait three days before buying again.
```

## Markets

US ETFs.

## What to watch in paper trading

- How many times the price crosses the average in a year. Frequent crossings mean frequent trades.
- Whether the three-day wait helps or just delays entries.
- How the agent logs the reason on each cross.

## Risks and limits

- The 200-day average lags, so exits come after a drop has started.
- Frequent crossings in a flat market can produce many small losses.
- Staying in cash can miss later rises.
- You can lose real money, including everything you put in. Paper results do not predict live results.
- US stock data from IEX may be delayed up to 15 minutes, and IEX is one exchange, not a consolidated quote.
- Rules checked every five minutes cannot react to faster moves.
