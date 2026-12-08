# plain-english-trading-strategies

A small library of trading strategy rule sets written in plain English. Copy one, paste it into the chat of an AI trading agent (Qotify or any similar tool), and study how it behaves on paper.

## Purpose

Many people have a trading idea but no clear way to say it. A good rule set names the market, the entry, the exit, the size and the limits. Each file here shows that structure for one generic idea.

These files are for learning. They are not recommendations, and none of them comes with an expected result.

## Paper first

Run every strategy on paper, with simulated money, before anything else. Read the agent's log of decisions. Change one rule at a time. Treat live trading as a separate, optional decision that you make later and alone.

## Strategies

| File | Idea | Markets |
|---|---|---|
| [01-moving-average-trend](strategies/01-moving-average-trend.md) | Follow a trend with two averages | US ETFs, crypto pairs |
| [02-rsi-pullback-with-stop](strategies/02-rsi-pullback-with-stop.md) | Buy a short dip inside an uptrend, with a stop | US stocks, ETFs |
| [03-weekly-dca-etf](strategies/03-weekly-dca-etf.md) | Buy a fixed amount every week | US ETFs |
| [04-breakout-with-trailing-stop](strategies/04-breakout-with-trailing-stop.md) | Enter on a new 20-day high, trail the exit | US stocks, crypto pairs |
| [05-mean-reversion-bands](strategies/05-mean-reversion-bands.md) | Buy below a lower band, exit near the average | US ETFs, crypto pairs |
| [06-crypto-weekly-rebalance](strategies/06-crypto-weekly-rebalance.md) | Rebalance two crypto pairs to target weights | Crypto pairs |
| [07-defensive-trend-filter](strategies/07-defensive-trend-filter.md) | Hold an ETF only while it is above its 200-day average | US ETFs |

## How to use a file

1. Open a strategy and read the risks section first.
2. Copy the block named "Rules to paste".
3. Paste it into your agent chat. Ask the agent to restate the rules back to you.
4. Fix anything that is vague. Approve the rules only when they match your intent.
5. Run on paper. Review the decision log. Replay the rules over past prices if your tool offers it.

## Use with Qotify (qotify.io)

Qotify (qotify.io) lets you build AI trading agents by chatting, with no coding. Agents check their markets every five minutes, log each decision with a reason, and start on paper with simulated money. Live trading is off by default and works only through your own connected account. Qotify is not a broker and never holds funds.

Learn more: [qotify.io](https://www.qotify.io/en?utm_source=github&utm_medium=listing)

This repository is not affiliated with any other tool. The rules work as plain text in any agent chat.

## Ask your assistant (MCP)

Qotify has a public read-only MCP server at `https://qotify.io/api/public/mcp` (no key). Your assistant can list supported markets, strategy templates and prices, and prepare a trial link with one of these strategies typed in. Setup for Claude, Cursor and VS Code: [mcp/](mcp/README.md).

## Disclaimer

See [DISCLAIMER.md](DISCLAIMER.md). In short: trading can lose real money, including everything you put in. Paper results do not predict live results. Nothing here is investment advice.

## License

MIT. See [LICENSE](LICENSE).
