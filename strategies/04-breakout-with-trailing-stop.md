# Breakout with a trailing stop

> Educational example. Not investment advice. Run on paper first.

## Idea

Enter when the price makes a new 20-day high, and exit when it falls a set percentage from its highest price since entry.

## Rules to paste

```text
Watch NVDA. If the price closes above its highest close of the last 20 days and I hold no position, buy with 5% of the paper balance.
After entry, track the highest price since entry.
Sell if the price falls 8% below that highest price.
Do not hold more than one position in this market.
```

## Markets

US stocks, or crypto pairs such as ETH/USD.

## What to watch in paper trading

- How many breakouts fail and reverse quickly.
- How much of a move the trailing stop gives back before it exits.
- Whether the 8% distance fits how volatile the market is.

## Risks and limits

- Breakouts often fail.
- A trailing stop can exit on a short dip that then recovers.
- Volatile markets can gap past the stop level.
- You can lose real money, including everything you put in. Paper results do not predict live results.
- US stock data from IEX may be delayed up to 15 minutes, and IEX is one exchange, not a consolidated quote.
- Rules checked every five minutes cannot react to faster moves.
