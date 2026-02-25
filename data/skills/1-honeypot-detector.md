# Skill 1: Honeypot & Rug Detector — Evidence File

## Origin
- **Type:** Custom build
- **Build Basis:** GoPlus Security API (public, freemium tier)
- **Chains Supported:** BNB Chain, Ethereum, Solana, Base, Polygon

## Capabilities
- Detects contracts with disabled sell functions (honeypot) before the user buys
- Flags hidden sell taxes >10% embedded in contract bytecode
- Confirms whether contract ownership has been renounced
- Verifies liquidity lock status and lock duration
- Returns a plain-English risk summary with a 1–10 risk score

## Proof of Demand
- Google Search: **11,000/month** for "honeypot detector"; **5,000/month** for "bsc honeypot checker" ([Google Keyword Planner](https://ads.google.com))
- GoPlus Security API: **20,000,000+ API calls per day** ([gopluslabs.io](https://gopluslabs.io))
- TokenSniffer Pro pricing: **$99/month** — confirms users pay for automated security
- r/pancakeswap: scam/honeypot posts are the highest-volume complaint category on the subreddit

## Monetization
- **Visibility:** Private — holder-gated
- **Share Threshold:** 5 shares
- **Justification:** Replaces $99/month TokenSniffer. Holding 5 shares once is cheaper than a single month of the nearest competitor.

## Implementation Notes
Calls GoPlus Security API endpoint `/api/v1/token_security/{chain_id}` before executing any token swap. If risk score ≥7, the agent blocks the transaction and lists the specific red flags. Score 4–6 triggers a warning requiring explicit user confirmation before proceeding.
