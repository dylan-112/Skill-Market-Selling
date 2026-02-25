# Skill 6: Airdrop Eligibility Scanner — Evidence File

## Origin
- **Type:** Custom build
- **Build Basis:** DefiLlama Airdrop API + Etherscan/Solscan transaction history APIs
- **Chains Supported:** Ethereum, Solana, BNB Chain, Arbitrum, Base, Optimism

## Capabilities
- Aggregates upcoming airdrop criteria from DefiLlama's airdrop tracker and protocol announcements
- Cross-references connected wallet transaction history against eligibility requirements (tx count, TVL deposited, date of first interaction, holding duration)
- Proactive alerts when action is needed to maintain or achieve eligibility (e.g., "make 1 more transaction on Arbitrum before March 15")
- Post-snapshot claim alerts with step-by-step claiming instructions
- Tracks eligibility across up to 20 protocols simultaneously per wallet

## Proof of Demand
- #Airdrop: consistently **top 5 trending Web3 hashtags** on X throughout 2024–2025
- Blur Season 2 airdrop: **$300M+ in total claims** distributed — scale of value at stake creates urgent user need
- Earnifi: **$20/month** subscription service for airdrop alerts — confirms willingness to pay ([earni.fi](https://earni.fi))
- r/airdrop subreddit: **280,000+ members** actively discussing eligibility strategies and missed claims

## Monetization
- **Visibility:** Private — holder-gated
- **Share Threshold:** 8 shares
- **Justification:** Earnifi costs $20/month ($240/year). This skill covers multi-chain eligibility that Earnifi does not. One missed airdrop can cost $1,000–$10,000+. Holding 8 shares once is cheaper than 3 months of Earnifi.

## Implementation Notes
Calls DefiLlama's `/airdrops` API endpoint to pull current and upcoming airdrop criteria. Queries Etherscan/Solscan for wallet transaction history. Cross-checks locally against eligibility rules. Schedules proactive alerts via the agent notification layer (Telegram). Refresh eligibility check daily.
