# Skill 8: Smart Contract Risk Scanner — Evidence File

## Origin
- **Type:** Custom build
- **Build Basis:** GoPlus Security API + De.Fi Scanner API
- **Chains Supported:** Ethereum, BNB Chain, Solana, Base, Polygon, Arbitrum

## Capabilities
- Queries both GoPlus Security API and De.Fi Scanner API in parallel for the target contract
- Synthesizes results into a plain-English risk report (no Solidity knowledge required)
- Report covers: owner privileges, blacklist/whitelist functions, mint capabilities, proxy upgrade risks, rug-pull attack surface
- Returns a 1–10 risk score with specific red flags highlighted and explained
- Includes audit certification status (CertiK, Hacken, OtterSec, etc.)

## Proof of Demand
- GoPlus Security API: **20,000,000+ API calls per day** ([gopluslabs.io](https://gopluslabs.io)) — the de-facto security check layer for the entire industry
- De.Fi Scanner: **1,000,000+ users** on free model — confirms mass-market demand for accessible contract security
- Google Search: **8,000+/month** for "smart contract audit" ([Google Keyword Planner](https://ads.google.com))
- CertiK cumulative revenue: **$300M+** from contract audits — shows the financial value users place on security verification

## Monetization
- **Visibility:** Private — holder-gated
- **Share Threshold:** 5 shares
- **Justification:** GoPlus Pro costs $199+/month. De.Fi Scanner free tier has rate limits and no synthesis layer. 5 shares (low barrier, one-time cost) replaces a $199/month subscription for on-demand contract scanning. Paired with Skill 1 (Honeypot Detector), creates a complete pre-trade security suite.

## Implementation Notes
Calls GoPlus API endpoint `/api/v1/token_security/{chain_id}` and De.Fi Scanner's contract analysis endpoint in parallel. Merges responses and passes the raw JSON to the LLM layer for plain-English synthesis. Cache results per contract address for 1 hour to reduce API calls on frequently-queried contracts.
