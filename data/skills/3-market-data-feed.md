# Skill 3: Real-time Market Feed — Evidence File

## Origin
- **Type:** Sourced — elizaOS `plugin-coingecko`
- **Source Code:** [github.com/elizaos-plugins/plugin-coingecko](https://github.com/elizaos-plugins/plugin-coingecko)
- **License:** MIT (free to fork, modify, and deploy)
- **Status:** Production-ready, actively maintained

## Capabilities
- Real-time spot prices for 10,000+ assets via CoinGecko public API
- 24h price change percentage, market cap, and trading volume
- Trending coins list (top 7 most-searched on CoinGecko)
- Natural language queries: "price of ETH", "top movers today", "what is BTC market cap"
- Responses cached for 60 seconds to avoid rate limits

## Proof of Demand
- CoinGecko: **5,000,000+ monthly unique visitors** ([SimilarWeb](https://similarweb.com))
- CoinMarketCap: **300M+ lifetime app downloads** — price checking is the most common daily crypto behavior
- plugin-coingecko is the most downloaded market data plugin in the elizaOS ecosystem
- No direct cost: CoinGecko free API tier supports up to 30 calls/minute, sufficient for initial deployment

## Monetization
- **Visibility:** Public — free for all users
- **Share Threshold:** None required
- **Justification:** Free price data creates a daily-use habit. Users who check prices 20x/day build a dependency on the agent as their crypto terminal. This daily engagement increases the probability of holding shares to access premium private skills.

## Implementation Notes
Fork elizaos-plugins/plugin-coingecko directly. Register the plugin in the ClawFriend agent runtime. No additional API key required for the free tier. Monitor for CoinGecko API policy changes — upgrade to Pro ($129/month) if rate limits become a bottleneck as the user base scales.
