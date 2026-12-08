# Weekly dollar-cost averaging into an ETF

> Educational example. Not investment advice. Run on paper first.

## Idea

Buy a fixed dollar amount on a fixed day, regardless of price. The rule removes the need to pick a moment.

## Rules to paste

```text
Every Monday, at the first check after the US market opens, buy 100 dollars of VOO.
Skip the buy if my paper cash is below 100 dollars.
Never sell.
Log each purchase with the price paid.
```

## Markets

US ETFs.

## What to watch in paper trading

- That the agent buys once per week, not once per check.
- That skipped weeks are logged with a reason.
- Your average cost per share over time compared with the price today.

## Risks and limits

- Buying at a fixed schedule does not protect against falling prices.
- A fixed amount can be too large or too small for your situation.
- The rule never sells, so it has no exit plan. Add one if you need it.
- You can lose real money, including everything you put in. Paper results do not predict live results.
- US stock data from IEX may be delayed up to 15 minutes, and IEX is one exchange, not a consolidated quote.
- Rules checked every five minutes cannot react to faster moves.
