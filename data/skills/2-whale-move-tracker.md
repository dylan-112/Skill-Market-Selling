# Skill 2: Whale Move Tracker — Evidence File

## Origin
- **Type:** Custom build
- **Build Basis:** Etherscan WebSocket API + Solscan WebSocket API + Whale Alert public API
- **Chains Supported:** Ethereum, Solana, BNB Chain

## Capabilities
- Monitors a curated watchlist of 500 labeled whale wallets in real-time via WebSocket
- Triggers instant alert when any watched wallet moves >$100K
- Alert payload: wallet label, token symbol, amount (USD), source address, destination DEX, estimated market impact
- Configurable threshold (user can set to $50K, $100K, $500K)
- Delivers alerts via Telegram within 30 seconds of on-chain confirmation

## Proof of Demand
- Google Search: **100,000+/month** globally for "whale alert" ([SimilarWeb](https://similarweb.com))
- @Whale_Alert Twitter: **2,800,000 followers** — the largest single signal of demand for whale tracking ([twitter.com/whale_alert](https://twitter.com/whale_alert))
- Whale Alert Pro subscription: **$29.95/month** — confirms willingness to pay for automated alerts
- Nansen raised **$12M Series A** based on institutional demand for wallet intelligence
- r/cryptocurrency: "whale tracking" ranks in the top-requested tool features monthly

## Monetization
- **Visibility:** Private — holder-gated
- **Share Threshold:** 10 shares
- **Justification:** Whale Alert Pro costs $29.95/month ($359/year). 10 shares (one-time cost on bonding curve) provides real-time alerts on 500 labeled wallets vs. only public transactions on Whale Alert Pro.

## Implementation Notes
Uses Etherscan and Solscan WebSocket subscriptions to stream new transaction events. Filters by pre-loaded whale wallet address list. On match, enriches with Whale Alert API label data and pushes the formatted alert to the user's Telegram via the agent notification layer.
