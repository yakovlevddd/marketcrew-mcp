# MarketCrew — live market data & stock analysis

Stock prices, charts and technical analysis for 1,200+ US stocks, ETFs, indices, futures and crypto, inside Claude, ChatGPT and other AI assistants. Ask about RSI, MACD, moving averages, support and resistance levels, earnings dates, market breadth, the VIX, bitcoin funding rates or the latest market news. The answer is built from current market data.

- **No account, no API key.** Connect and ask.
- **Read-only:** 16 tools that read market data. Nothing places trades or touches a brokerage account.
- **Coverage:** the full S&P 500 and Nasdaq-100, popular ETFs (SPY, QQQ, sector and bond ETFs) and large foreign ADRs; major indices (S&P 500, Nasdaq-100, Dow, Russell 2000, DAX, Nikkei, the VIX); futures (E-mini S&P 500 and Nasdaq-100, gold, silver, copper, WTI and Brent crude, natural gas); major currency pairs; bitcoin, ether, solana, XRP and BNB. Quotes refresh every 15 minutes during US market hours.

## Connect

- **Claude:** open [MarketCrew in the Claude directory](https://claude.ai/directory/connectors/marketcrew) and click Connect.
- **ChatGPT:** open [MarketCrew in the ChatGPT plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6adaf4980784819188aebb300d31db0e) and click Connect.
- **Other assistants and code editors:** see [all the ways to connect](https://marketcrew.ai/connect).

## What you can ask

| Question | What comes back |
|---|---|
| Is NVDA overbought after this run? | Live price, RSI, MACD, trend against the 50- and 200-day moving averages |
| Where's the next support on SPY? | Support and resistance levels with how often price held at each |
| Why did TSLA drop today? | Recent stock news with summaries and links to the original sources |
| When does AAPL report earnings? | Next earnings date, 52-week high and low, market cap, sector |
| Is gold beating the S&P 500? | Relative strength of any two tickers as a price ratio |
| Is the market risk-on or risk-off? | S&P 500 market breadth, put/call ratios, the VIX, intermarket ratios |
| What's the state of bitcoin? | BTC dominance, funding rates, open interest, spot bitcoin and ether ETF flows, Fear & Greed |
| Which semiconductor stocks are oversold? | A screen of the tracked universe by theme, sector, RSI, moving averages, performance, earnings date and more |
| What usually happens after a 52-week high? | Historical base rates for the event, with sample sizes |

## Tools

| Tool | What it returns |
|---|---|
| `get_instrument_info` | Stock, ETF or crypto quote: price, recent changes, session state, 52-week range, market cap, sector, next earnings date |
| `get_price_history` | Daily price history (OHLCV) for a ticker |
| `get_technical_indicators` | RSI, MACD, SMA 50/200, ATR, ADX, Stochastic, volume trend, golden and death crosses, RSI divergence |
| `get_key_levels` | Support and resistance levels and how many times price reacted at each |
| `get_relative_strength` | Price ratio of two tickers against its 50- and 200-day averages, with RSI and a verdict on which side leads |
| `find_stocks` | Stock screener: filter stocks, ETFs and crypto by theme, sector, market cap, performance, RSI, moving averages, 52-week range, unusual volume, analyst upside, earnings or ex-dividend date |
| `get_event_stats` | Historical forward returns after the technical events active on a ticker today |
| `get_market_breadth` | Share of S&P 500 members above their 50- and 200-day moving averages |
| `get_sentiment_data` | Cboe put/call ratios and the VIX, with contrarian extremes flagged |
| `get_intermarket` | Risk-on or risk-off posture from price-ratio lenses: bonds vs stocks, credit, small vs large caps, gold, the dollar |
| `get_macro_context` | Treasury yields, the 2s10s spread, CPI, sector performance and sector P/E |
| `get_crypto_context` | BTC and ETH dominance, funding rates, open interest, stablecoin ratio, spot ETF flows, Fear & Greed |
| `public_instrument_news` | Recent news for a ticker with summaries and source links |
| `public_search_news` | Search recent market news by topic |
| `get_ta_methodology` | Reference passages on reading technical indicators |
| `get_monitoring_options` | How to set up price alerts with MarketCrew |

Answers include a link to the instrument's page on the MarketCrew website with an interactive chart.

## Skills

As a Claude plugin, MarketCrew adds four skills on top of the connector:

- **stock-check:** price, trend, RSI and MACD, support and resistance, next earnings date and news for one ticker
- **market-check:** risk-on or risk-off posture, market breadth, put/call ratios, the VIX and the macro backdrop
- **crypto-check:** bitcoin and ether price and levels, dominance, funding, open interest and ETF flows
- **compare-assets:** which of two assets is leading, through their price ratio

## Limits

Fair-use rate limits apply per client. Prices are delayed up to 15 minutes. Options chains and most non-US listings are not covered.

## Links

- [Website](https://marketcrew.ai)
- [Support](https://marketcrew.ai/support)
- [Privacy policy](https://marketcrew.ai/privacy)
- [Terms](https://marketcrew.ai/terms)

Research and education, not investment advice.

## License

The files in this repository are MIT-licensed. The MarketCrew service and its data are covered by the [terms](https://marketcrew.ai/terms).
