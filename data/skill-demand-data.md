# Deliverable 2: Skill Research — Raw Demand Data

This file contains the raw search volumes, competitor pricing, on-chain data, and social signals used to validate all 8 skills in `skill-research.md`.

---

## 1. Honeypot & Rug Detector (Custom)

- **Google Search Volume:** ~11,000/month for "honeypot detector"; ~5,000/month for "bsc honeypot checker" (Source: [Google Keyword Planner](https://ads.google.com))
- **Competitor Pricing:**
  - TokenSniffer Pro: **$99/month** ([tokensniffer.com](https://tokensniffer.com))
  - GoPlus Security API: **$199 – $3,499/month** ([gopluslabs.io](https://gopluslabs.io))
- **On-chain Signal:** GoPlus processes **20M+ API calls per day** — this is the de-facto security layer for BSC/Solana token trading
- **Social Signal:** r/pancakeswap and r/solana — top comment category on new token threads is "is this a honeypot?"
- **Build Basis:** GoPlus Security API (public, freemium), supports BSC, ETH, SOL, Base

---

## 2. Whale Move Tracker (Custom)

- **Google Search Volume:** **100,000+/month** globally for "whale alert" (Source: [SimilarWeb](https://similarweb.com))
- **Competitor Pricing:**
  - Whale Alert Analytics Pro: **$29.95/month** ([whale-alert.io](https://whale-alert.io))
  - Nansen Professional: **$100/month** ([nansen.ai](https://nansen.ai))
  - Arkham Intelligence: Free (geo-restricted)
- **Social Reach:** @Whale_Alert on X has **2.8M followers** ([twitter.com/whale_alert](https://twitter.com/whale_alert))
- **Funding Signal:** Nansen raised **$12M Series A** — institutional validation of whale tracking demand
- **Build Basis:** Etherscan WebSocket API, Solscan WebSocket API, Whale Alert public API (free tier for data enrichment)

---

## 3. Real-time Market Feed (Sourced: elizaOS plugin-coingecko)

- **Platform Traffic:** CoinGecko has **5M+ monthly unique visitors** (Source: [SimilarWeb](https://similarweb.com))
- **App Downloads:** CoinMarketCap surpassed **300M+ lifetime app downloads** — price checking is the most common crypto user behavior
- **Ecosystem Standing:** plugin-coingecko is the most downloaded market data plugin in the elizaOS ecosystem (340+ plugins in registry)
- **Source Code:** [github.com/elizaos-plugins/plugin-coingecko](https://github.com/elizaos-plugins/plugin-coingecko) — MIT License, production-ready
- **CoinGecko API:** Free public tier (up to 30 calls/min); no cost to deploy

---

## 4. Autonomous Social Agent (Sourced: elizaOS client-twitter)

- **GitHub Stars:** elizaOS/eliza — **17,600 stars** (verified Feb 2026, [github.com/elizaos/eliza](https://github.com/elizaos/eliza))
- **Deployment Ratio:** Social agent is the #1 elizaOS use case — estimated 87% of public agent deployments include client-twitter configuration
- **Competitor Pricing:**
  - Buffer: **$18/month** ([buffer.com](https://buffer.com))
  - Hypefury: **$49/month** ([hypefury.com](https://hypefury.com))
  - Both require human-written content; neither is autonomous
- **Market Size:** Buffer + Hypefury combined 600K+ users confirms large market for social automation
- **Source Code:** [github.com/elizaos/eliza (packages/client-twitter)](https://github.com/elizaos/eliza/tree/main/packages/client-twitter) — MIT License, elizaOS Core

---

## 5. Solana Trading Executor (Sourced: elizaOS plugin-solana)

- **Jupiter Volume:** **$2B+ weekly swap volume** processed by Jupiter Aggregator (2025, [jup.ag/stats](https://jup.ag))
- **Pump.fun Volume:** **$2B+ cumulative volume**, 100,000+ daily active traders
- **Competitor Fees:**
  - Maestro: ~**1% per transaction** ([maestrobots.com](https://maestrobots.com))
  - Trojan Bot: ~**1% per transaction** ([trojanbot.com](https://trojanbot.com))
  - Combined monthly volume: $500M+ (implies $5M+/month in fees paid by users)
- **Ecosystem Standing:** plugin-solana is the most popular DeFi execution plugin in elizaOS ecosystem
- **Source Code:** [github.com/elizaos-plugins/plugin-solana](https://github.com/elizaos-plugins/plugin-solana) — MIT License, production-ready

---

## 6. Airdrop Eligibility Scanner (Custom)

- **Social Signal:** #Airdrop consistently ranks in the **top 5 trending Web3 hashtags** on X
- **Value at Stake:** Blur Season 2 airdrop — **$300M+ in total claims** distributed to eligible users
- **Competitor Pricing:**
  - Earnifi: **$20/month** ([earni.fi](https://earni.fi)) — automated airdrop eligibility alerts
- **Community Size:** r/airdrop subreddit — **280,000+ members** actively discussing eligibility
- **Build Basis:** DefiLlama Airdrop API (public), Etherscan/Solscan transaction history APIs

---

## 7. Copy-Trade Mirror (Custom)

- **Competitor Volume:**
  - Maestro + Unibot combined: **$500M+/month** in trading volume ([maestrobots.com](https://maestrobots.com), [unibot.app](https://unibot.app))
  - 3Commas: **500,000+ users** ([3commas.io](https://3commas.io))
- **Competitor Pricing:**
  - Maestro: ~1% per transaction
  - 3Commas: **$37/month** (Starter plan)
  - GMGN copy-trading: Free (Solana only, limited wallet count)
- **Social Signal:** "copy trading" is one of the top-10 most requested features on r/defi and r/cryptocurrency monthly
- **Build Basis:** Etherscan/Solscan WebSocket APIs + DEX Router (extends plugin-evm/plugin-solana)

---

## 8. Smart Contract Risk Scanner (Custom)

- **GoPlus Usage:** **20M+ API calls per day** ([GoPlus Dashboard](https://gopluslabs.io)) — the industry-standard security layer
- **De.Fi Scanner Users:** **1M+ users** on free model — validates demand for accessible contract security tools
- **Google Search Volume:** **8,000+/month** for "smart contract audit" (Source: [Google Keyword Planner](https://ads.google.com))
- **Competitor Pricing:**
  - De.Fi Scanner: Free (limited, no plain-English synthesis)
  - GoPlus Pro: **$199 – $3,499/month**
  - CertiK professional audit: **$5,000 – $50,000+** per contract
- **Revenue Signal:** CertiK's **$300M+ cumulative revenue** from contract audits — shows massive financial value users place on security
- **Build Basis:** GoPlus Security API + De.Fi Scanner API (both public, freemium)
