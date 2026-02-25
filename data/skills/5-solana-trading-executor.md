# Skill 5: Solana Trading Executor — Evidence File

## Origin
- **Type:** Sourced — elizaOS `plugin-solana`
- **Source Code:** [github.com/elizaos-plugins/plugin-solana](https://github.com/elizaos-plugins/plugin-solana)
- **License:** MIT (free to fork, modify, and deploy)
- **Status:** Production-ready, most popular DeFi plugin in elizaOS ecosystem

## Capabilities
- Natural language token swaps via Jupiter Aggregator API (best-route execution)
- Automated SOL and SPL token transfers to any wallet address
- Token launch on Pump.fun or Raydium with configurable parameters
- Real-time portfolio balance monitoring
- Encrypted private key management inside the agent's secure environment
- Execution latency: ~3 seconds from command to on-chain confirmation

## Proof of Demand
- Jupiter Aggregator: **$2B+ weekly swap volume** (2025, [jup.ag](https://jup.ag))
- Pump.fun: **$2B+ cumulative trading volume**, 100,000+ daily active traders
- Maestro + Trojan trading bot combined volume: **$500M+/month** — all at 1% fee (users pay $5M+/month in fees to competitors)
- plugin-solana is the most popular DeFi execution plugin in the elizaOS ecosystem (340+ plugins in registry)

## Monetization
- **Visibility:** Private — holder-gated
- **Share Threshold:** 15 shares
- **Justification:** Maestro and Trojan charge 1% per transaction. A trader with $10K/week volume pays $100/week ($5,200/year) in fees. Holding 15 shares once eliminates ongoing per-transaction costs. The high share threshold (15) reflects the high financial value of direct trading capability and creates strong bonding curve demand.

## Implementation Notes
Fork elizaos-plugins/plugin-solana. Configure Jupiter API integration with a platform-level API key. Agent holds user's private key in an encrypted keystore (not exposed to other agents or users). Users must explicitly authorize the skill before the agent can sign any transaction. Add a per-transaction spend limit as a safety configuration.
