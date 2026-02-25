# Skill 7: Copy-Trade Mirror — Evidence File

## Origin
- **Type:** Custom build
- **Build Basis:** Etherscan/Solscan WebSocket APIs + DEX Router (extends plugin-evm/plugin-solana)
- **Chains Supported:** Ethereum, Solana, BNB Chain, Base

## Capabilities
- User selects 1–5 "master wallets" to mirror (public wallet addresses)
- Monitors master wallets via WebSocket for new buy/sell transactions
- Mirrors the trade at the same token with proportional sizing (user's portfolio size / master's portfolio size)
- Execution within 5 seconds of master wallet on-chain confirmation
- Configurable: max trade size per copy, stop-loss per position, token blacklist (e.g., exclude meme-coins)
- Full trade log with performance tracking vs. master wallet

## Proof of Demand
- Maestro + Unibot combined: **$500M+/month** in copy-trading volume ([maestrobots.com](https://maestrobots.com), [unibot.app](https://unibot.app))
- 3Commas: **500,000+ users** on subscription model, $37/month Starter plan ([3commas.io](https://3commas.io))
- GMGN copy-trading feature: #1 user acquisition driver for the platform (Solana-only)
- r/defi and r/cryptocurrency: "copy trading" consistently appears in top-10 most-requested feature discussions monthly

## Monetization
- **Visibility:** Private — holder-gated
- **Share Threshold:** 10 shares
- **Justification:** Maestro and Unibot charge 1% per transaction. A $20K trader copying 10 trades/week at $1K average = $100/week = $5,200/year in fees. Holding 10 shares once eliminates ongoing transaction fees. Significantly better value than any existing competitor's pricing.

## Implementation Notes
Reuses WebSocket infrastructure from the Whale Move Tracker skill for monitoring target wallets. When a copy-trade trigger fires, routes the execution through plugin-evm (for EVM chains) or plugin-solana (for Solana). Add a 1-block delay to reduce front-running risk on the master wallet. User must authorize the skill with a spending limit before activation.
