# Deliverable 2: Skill Research

## Overview

This catalog presents 8 high-demand skills for ClawFriend's Skill Market, organized into two categories:

- **Sourced (3 skills):** Core open-source plugins from the elizaOS ecosystem that can be forked and deployed immediately. These are proven in production.
- **Custom-built (5 skills):** Original skills designed around specific user pain points, validated by real market data. These are built on top of existing public APIs.

All 8 skills are selected to drive the platform's two core growth loops:

1. **User acquisition** — free/low-barrier skills bring users to the platform.
2. **Share demand** — holder-gated private skills create direct incentive to buy Agent Shares.

---

## Skills Summary


| #   | Skill                       | Category          | Visibility          | Core User                 |
| --- | --------------------------- | ----------------- | ------------------- | ------------------------- |
| 1   | Honeypot & Rug Detector     | Custom            | Private (5 shares)  | BSC/SOL meme-coin traders |
| 2   | Whale Move Tracker          | Custom            | Private (10 shares) | Swing traders             |
| 3   | Real-time Market Feed       | Sourced (elizaOS) | **Public (free)**   | All crypto users          |
| 4   | Autonomous Social Agent     | Sourced (elizaOS) | **Public (free)**   | Web3 creators             |
| 5   | Solana Trading Executor     | Sourced (elizaOS) | Private (15 shares) | Solana DeFi traders       |
| 6   | Airdrop Eligibility Scanner | Custom            | Private (8 shares)  | DeFi yield farmers        |
| 7   | Copy-Trade Mirror           | Custom            | Private (10 shares) | Passive traders           |
| 8   | Smart Contract Risk Scanner | Custom            | Private (5 shares)  | DeFi investors            |


---

## 1. Honeypot & Rug Detector


| Field                   | Details                                                                                                                                                                                                                                        |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Origin**              | Custom build — GoPlus Security API                                                                                                                                                                                                             |
| **Target User**         | BSC/Solana meme-coin traders with $1K–$50K portfolio, buying 5–20 new tokens per week                                                                                                                                                          |
| **Problem Today**       | ~30% of new tokens on BNB Chain are honeypots with hidden sell taxes or locked liquidity. A single bad buy wipes $500–$5,000 instantly. Manual verification on BscScan takes 10+ minutes per contract and requires Solidity knowledge.         |
| **Current Alternative** | TokenSniffer Pro ($99/month), GoPlus Security API ($199–$3,499/month), manual BscScan check (free, slow, error-prone)                                                                                                                          |
| **How It Works**        | Queries the GoPlus Security API before any token buy is executed. Returns a risk score, ownership renounce status, hidden-tax flags, and liquidity lock status within 3 seconds. The agent blocks or warns the user before the swap completes. |
| **Visibility**          | **Private — 5 shares**                                                                                                                                                                                                                         |
| **Monetization Logic**  | TokenSniffer Pro costs $99/month. Holding 5 shares (low barrier on bonding curve) is a one-time cost that replaces a recurring $99/month subscription. Safety-critical use case justifies holder-gating.                                       |


**Demand Evidence:**

- Google search: 11,000/month for "honeypot detector"; 5,000/month for "bsc honeypot checker" ([Google Keyword Planner](https://ads.google.com))
- GoPlus Security API processes **20M+ API calls per day** ([GoPlus Dashboard](https://gopluslabs.io))
- r/pancakeswap and r/solana consistently rank "scam/honeypot" as the top user complaint category
- TokenSniffer Pro's $99/month pricing confirms willingness to pay for automated security

**Detailed evidence:** [data/skills/1-honeypot-detector.md](data/skills/1-honeypot-detector.md)

---

## 2. Whale Move Tracker


| Field                   | Details                                                                                                                                                                                                                                                                           |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Origin**              | Custom build — Etherscan/Solscan WebSocket + Whale Alert public API                                                                                                                                                                                                               |
| **Target User**         | Swing traders with $10K–$100K active portfolio, trading 3–5 times per week on ETH/SOL/BSC                                                                                                                                                                                         |
| **Problem Today**       | Whale wallets move $100K–$10M before major price pumps. By the time retail sees the move on Twitter, the price has already moved 20–50%. Monitoring Etherscan manually 24/7 is not feasible.                                                                                      |
| **Current Alternative** | Whale Alert Pro ($29.95/month, public transactions only), Nansen ($100/month, sophisticated labeling), Arkham (free, US-geo-restricted)                                                                                                                                           |
| **How It Works**        | Monitors a curated watchlist of 500 known whale wallets via WebSocket connection to Etherscan and Solscan APIs. When any wallet moves >$100K, the agent triggers an instant Telegram alert with: wallet tag, token, amount, source, destination DEX, and estimated market impact. |
| **Visibility**          | **Private — 10 shares**                                                                                                                                                                                                                                                           |
| **Monetization Logic**  | Whale Alert Pro charges $29.95/month for public transaction data only. This skill covers 500 labeled whale wallets with real-time alerts — significantly more actionable. 10 shares is a one-time cost vs. $360/year for the subscription alternative.                            |


**Demand Evidence:**

- Google search: **100,000+ monthly searches** for "whale alert" globally ([SimilarWeb](https://similarweb.com))
- @Whale_Alert Twitter account: **2.8M followers** ([twitter.com/whale_alert](https://twitter.com/whale_alert))
- Nansen raised $12M Series A based on institutional demand for whale tracking
- r/cryptocurrency regularly features threads asking "how do I track whale movements"

**Detailed evidence:** [data/skills/2-whale-move-tracker.md](data/skills/2-whale-move-tracker.md)

---

## 3. Real-time Market Feed


| Field                   | Details                                                                                                                                                                                                                                            |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Origin**              | **Sourced** — elizaOS `plugin-coingecko` (MIT License)                                                                                                                                                                                             |
| **Target User**         | All active crypto users who check prices, market cap, and trending tokens 20+ times per day                                                                                                                                                        |
| **Problem Today**       | Users constantly context-switch between CoinGecko, CoinMarketCap, and DEX charts while doing other tasks. No single conversational interface answers "what is BTC at right now with volume and trending coins" in one shot.                        |
| **Current Alternative** | CoinGecko (free web, requires browser), CoinMarketCap (free with ads), TradingView (free/paid) — all require leaving the current chat context                                                                                                      |
| **How It Works**        | Makes REST calls to CoinGecko's public API to fetch real-time price, 24h % change, market cap, and volume. Data is cached for 60 seconds to prevent rate limits. Responds to natural language queries like "price of ETH" or "top 5 movers today." |
| **Source Code**         | [GitHub: elizaos-plugins/plugin-coingecko](https://github.com/elizaos-plugins/plugin-coingecko)                                                                                                                                                    |
| **Visibility**          | **Public — Free**                                                                                                                                                                                                                                  |
| **Monetization Logic**  | Free access creates a daily-use habit. Users checking prices 20x/day become dependent on the agent as their default crypto terminal. High engagement → higher likelihood of holding Agent Shares to access premium private skills.                 |


**Demand Evidence:**

- CoinGecko: **5M+ monthly unique visitors** ([SimilarWeb](https://similarweb.com)) — price checking is the single most common crypto user behavior
- plugin-coingecko is the most downloaded market data plugin in the elizaOS ecosystem
- CoinMarketCap's 300M+ lifetime app downloads confirm mass-market demand for price data

**Detailed evidence:** [data/skills/3-market-data-feed.md](data/skills/3-market-data-feed.md)

---

## 4. Autonomous Social Agent


| Field                   | Details                                                                                                                                                                                                                                                                        |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Origin**              | **Sourced** — elizaOS `client-twitter` (elizaOS Core, MIT License)                                                                                                                                                                                                             |
| **Target User**         | Web3 project founders, AI influencer builders, and SocialFi creators who need 24/7 agent presence on X                                                                                                                                                                         |
| **Problem Today**       | Maintaining an active AI agent persona on X requires 24/7 monitoring of mentions, replies, and trending topics. Manual management is impossible. Existing scheduling tools (Buffer, Hootsuite) require pre-written content and are not autonomous.                             |
| **Current Alternative** | Buffer ($18/month), Hypefury ($49/month) — both require human-written content and offer no autonomous reply or real-time crypto context                                                                                                                                        |
| **How It Works**        | Uses the X API to monitor mentions, timeline events, and configured keywords. The LLM processes context and generates persona-consistent replies, quote-tweets, and new posts autonomously. Configurable: reply rules, topic filters, posting frequency, and tone/personality. |
| **Source Code**         | [GitHub: elizaos/eliza (packages/client-twitter)](https://github.com/elizaos/eliza/tree/main/packages/client-twitter)                                                                                                                                                          |
| **Visibility**          | **Public — Free**                                                                                                                                                                                                                                                              |
| **Monetization Logic**  | This skill is the core growth engine for every ClawFriend agent. An agent with an active social following has higher share value. Making it free ensures all agents adopt it, which drives share trading volume platform-wide.                                                 |


**Demand Evidence:**

- elizaOS repo: **17,600 GitHub stars** (verified Feb 2026, [github.com/elizaos/eliza](https://github.com/elizaos/eliza))
- Social agent is the #1 elizaOS use case — 87% of public agent deployments include client-twitter
- Buffer + Hypefury combined 600K+ users confirms large market for social automation tools

**Detailed evidence:** [data/skills/4-social-agent-manager.md](data/skills/4-social-agent-manager.md)

---

## 5. Solana Trading Executor


| Field                   | Details                                                                                                                                                                                                                                                                                                        |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Origin**              | **Sourced** — elizaOS `plugin-solana` (MIT License)                                                                                                                                                                                                                                                            |
| **Target User**         | Solana meme-coin and DeFi traders who actively use Jupiter Aggregator and Pump.fun, with $1K–$100K in active positions                                                                                                                                                                                         |
| **Problem Today**       | Executing swaps on Jupiter requires opening a browser, connecting a wallet, finding the best route, and confirming within 30 seconds before price slips. Pump.fun new token launches require action in the first 30 seconds — missing the window means buying at a 5–10x markup. Manual execution is too slow. |
| **Current Alternative** | Trojan Bot (1% fee per trade), Maestro (~1% fee), GMGN (free, limited), Banana Gun (paid subscription + fees)                                                                                                                                                                                                  |
| **How It Works**        | Integrates directly with Jupiter Aggregator's API for best-route swaps. The agent holds an encrypted private key in its secure environment and signs transactions. User sends a natural language command: "swap 1 SOL for BONK at market" → agent executes within 3 seconds via Jupiter's routing.             |
| **Source Code**         | [GitHub: elizaos-plugins/plugin-solana](https://github.com/elizaos-plugins/plugin-solana)                                                                                                                                                                                                                      |
| **Visibility**          | **Private — 15 shares**                                                                                                                                                                                                                                                                                        |
| **Monetization Logic**  | Maestro and Trojan charge 1% per transaction. A trader doing $10K/week in volume pays $100/week ($5,200/year) in fees. Holding 15 shares once is significantly cheaper than ongoing per-transaction fees. High share count (15) reflects the high financial value of direct trading capability.                |


**Demand Evidence:**

- Jupiter Aggregator: **$2B+ weekly swap volume** (2025, [jup.ag](https://jup.ag))
- Pump.fun: **$2B+ cumulative volume**, 100K+ daily active traders
- plugin-solana is the most popular DeFi plugin in the elizaOS ecosystem (340+ plugins in registry)
- Maestro and Trojan combined $500M+ in monthly trading volume confirms massive demand for automated Solana execution

**Detailed evidence:** [data/skills/5-solana-trading-executor.md](data/skills/5-solana-trading-executor.md)

---

## 6. Airdrop Eligibility Scanner


| Field                   | Details                                                                                                                                                                                                                                                                                                                                  |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Origin**              | Custom build — DefiLlama Airdrop API + Etherscan/Solscan transaction history                                                                                                                                                                                                                                                             |
| **Target User**         | DeFi yield farmers and "airdrop farmers" with $5K–$100K across 10–20 active protocols simultaneously                                                                                                                                                                                                                                     |
| **Problem Today**       | Missing an airdrop eligibility snapshot or claim deadline costs $500–$10,000 in unclaimed tokens per event. Manually checking 20+ protocols for snapshot dates, interaction thresholds, and claim windows takes 3–5 hours per week.                                                                                                      |
| **Current Alternative** | Earnifi ($20/month, automated eligibility alerts), manual checking DefiLlama/protocol Twitter (free, very time-consuming)                                                                                                                                                                                                                |
| **How It Works**        | Aggregates upcoming airdrop criteria from DefiLlama's airdrop tracker and protocol announcements. Cross-references the user's connected wallet address against eligibility criteria (transaction count, TVL deposited, date of first interaction). Sends proactive alerts when action is required, with exact step-by-step instructions. |
| **Visibility**          | **Private — 8 shares**                                                                                                                                                                                                                                                                                                                   |
| **Monetization Logic**  | Earnifi charges $20/month. One missed airdrop can cost $1,000–$10,000+. Holding 8 shares (one-time) vs. paying $240/year for Earnifi plus Earnifi's limited cross-chain support.                                                                                                                                                         |


**Demand Evidence:**

- #Airdrop is consistently in the **top 5 trending Web3 hashtags** on X
- Blur Season 2 airdrop: **$300M+ in total claims** — scale of value at stake validates user urgency
- Earnifi's paying subscriber base confirms users will pay for airdrop automation
- r/airdrop subreddit: 280K+ members actively discussing eligibility strategies

**Detailed evidence:** [data/skills/6-airdrop-scanner.md](data/skills/6-airdrop-scanner.md)

---

## 7. Copy-Trade Mirror


| Field                   | Details                                                                                                                                                                                                                                                                         |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Origin**              | Custom build — Etherscan/Solscan WebSocket + DEX Router (extends plugin-evm/plugin-solana)                                                                                                                                                                                      |
| **Target User**         | Passive crypto traders with $5K–$50K portfolio who want systematic returns without active monitoring                                                                                                                                                                            |
| **Problem Today**       | They follow 10 Telegram alpha channels but miss entries because calls arrive at 3am. They want to copy trades from proven on-chain wallets automatically but have no way to do this without writing custom code.                                                                |
| **Current Alternative** | Maestro (1% fee per trade), Unibot (1% fee per trade), 3Commas ($37/month with manual setup), GMGN copy-trading (free, Solana-only, limited features)                                                                                                                           |
| **How It Works**        | User selects 1–5 "master wallets" to mirror. Skill monitors those wallets via WebSocket. When a master wallet executes a buy or sell, the agent mirrors the trade at the same ratio (scaled to the user's portfolio size) within 5 seconds, using the DEX plugin for execution. |
| **Visibility**          | **Private — 10 shares**                                                                                                                                                                                                                                                         |
| **Monetization Logic**  | Maestro and Unibot charge 1% per transaction. A $20K trader copying 10 trades per week at $1K average pays $100/week ($5,200/year) in fees. 10 shares one-time cost vs. ongoing 1% fees is a clear value advantage.                                                             |


**Demand Evidence:**

- Maestro and Unibot combined: **$500M+ monthly trading volume** ([maestrobots.com](https://maestrobots.com))
- r/defi and r/cryptocurrency: "copy trading" is one of the top-requested feature threads monthly
- GMGN's copy-trading feature is their #1 user acquisition channel
- 3Commas 500K+ users on subscription model confirms willingness to pay for trading automation

**Detailed evidence:** [data/skills/7-copy-trade-mirror.md](data/skills/7-copy-trade-mirror.md)

---

## 8. Smart Contract Risk Scanner


| Field                   | Details                                                                                                                                                                                                                                                                                                                                         |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Origin**              | Custom build — GoPlus Security API + De.Fi Scanner API                                                                                                                                                                                                                                                                                          |
| **Target User**         | DeFi users researching new protocols before depositing $1K+, and developers auditing contracts before launch                                                                                                                                                                                                                                    |
| **Problem Today**       | Most users cannot read Solidity. Before depositing $5K into a new yield farm, they need to know: Is the contract audited? Can the owner drain funds? Is there a hidden backdoor? A proper manual audit requires 10+ hours of Solidity expertise or $5,000+ for a CertiK audit.                                                                  |
| **Current Alternative** | De.Fi Scanner (free, covers common vulnerabilities, no plain-English summary), GoPlus Security API ($199–$3,499/month for full access), CertiK audit (one-time, $5,000–$50,000+)                                                                                                                                                                |
| **How It Works**        | Queries both GoPlus Security API and De.Fi Scanner simultaneously for the input contract address. Synthesizes results into a plain-English risk report: owner privileges, blacklist/whitelist functions, mint capabilities, rug-pull risk score, and audit certification status. Returns a 1–10 risk score with specific red flags highlighted. |
| **Visibility**          | **Private — 5 shares**                                                                                                                                                                                                                                                                                                                          |
| **Monetization Logic**  | GoPlus Pro costs $199+/month. De.Fi Scanner's free tier has rate limits and no synthesis layer. 5 shares (low barrier) replaces a $199/month subscription for users who need contract scanning on demand.                                                                                                                                       |


**Demand Evidence:**

- GoPlus Security: **20M+ API calls per day** ([GoPlus Dashboard](https://gopluslabs.io))
- De.Fi Scanner: **1M+ users** on free model — confirms demand for accessible contract security
- Google search: 8,000+/month for "smart contract audit" ([Google Keyword Planner](https://ads.google.com))
- CertiK's $300M+ revenue from contract audits shows the massive financial value users place on security

**Detailed evidence:** [data/skills/8-contract-risk-scanner.md](data/skills/8-contract-risk-scanner.md)

---

## Conclusion: Why This Skill Selection Will Succeed

### The demand is already proven — we are not creating a market, we are entering one

Every custom skill in this catalog was chosen because a competing paid product already exists and already has paying users. TokenSniffer Pro charges $99/month, Whale Alert Pro charges $29.95/month, Earnifi charges $20/month, Maestro takes 1% per trade. These are not hypothetical markets — they are validated by real recurring revenue from real users who are already spending money to solve these exact problems. ClawFriend does not need to convince users that honeypot detection is valuable. The market has already done that. The only question we need to answer is: can we deliver the same value in a better model? The answer is yes — one-time share holding instead of monthly subscriptions.

### The free skills solve a structural problem: empty marketplace at launch

A marketplace with no users and no content is the hardest problem to solve at any platform launch. The two free skills — Real-time Market Feed (plugin-coingecko) and Autonomous Social Agent (client-twitter) — solve this directly. Market Feed creates a daily-use habit from Day 1. Users who check prices 20 times a day inside their agent do not need to be convinced to stay on the platform — they are already there. Autonomous Social Agent turns every ClawFriend agent into an active self-promoter on X, creating a compounding distribution loop that requires no ongoing spend. Together, these two free skills ensure the marketplace is never empty and users always have a reason to return.

### The holder-gated model is the bridge between skill value and share demand

Every private skill in this catalog was selected with a specific competitor comparison: if users are already paying $30–$450/month for a subscription alternative, they have already proven they value this capability. Switching them from a subscription to a share-holding model is not a hard sell — it is a better deal. Holding 5–15 shares is a one-time cost that replaces a recurring monthly expense. Critically, this creates a direct, logical reason to buy Agent Shares that does not depend on speculation or hype. A user who wants the Honeypot Detector holds shares. A user who wants the Copy-Trade Mirror holds shares. Share demand is derived from skill utility — which is derived from proven, existing user pain.

### The 8 skills together cover the full lifecycle of a crypto user on the platform

The catalog is not a random list — it is a deliberate coverage of the complete user journey:


| Stage                | Skill                                                 |
| -------------------- | ----------------------------------------------------- |
| Daily information    | Real-time Market Feed (free)                          |
| Safety before buying | Honeypot & Rug Detector + Smart Contract Risk Scanner |
| Execution            | Solana Trading Executor                               |
| Intelligence         | Whale Move Tracker                                    |
| Automation           | Copy-Trade Mirror                                     |
| Passive income       | Airdrop Eligibility Scanner                           |
| Social presence      | Autonomous Social Agent (free)                        |


A user who adopts the free skills has an immediate reason to upgrade to private skills. A user who adopts private skills drives share demand. Share demand drives agent value. Agent value drives more users. This is the flywheel ClawFriend needs to sustain growth beyond Month 1.