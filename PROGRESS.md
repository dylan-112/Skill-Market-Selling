# PROGRESS & TODO

**Legend:** ✅ Done · 🔄 In Progress · ⬜ Todo · ❌ Blocked

---

## DELIVERABLE 1 — Competitive Landscape (25 pts)

### Step 1: Find Competitors ✅
Search and collect raw list. Minimum 5, target 8–10.

- [✅] Search "AI agent marketplace" on Google, Product Hunt, GitHub trending
- [✅] Search "Web3 skill marketplace", "agent plugin store", "agentic economy"
- [✅] Check Crypto Twitter / X for mentions of agent platforms
- [✅] Check DeFi Llama ecosystem pages
- [✅] Must-check list (from guidebook):
  - [✅] **ClawHub** (OpenClaw skill registry — guidebook says 5,700+ skills)
  - [✅] **Virtuals Protocol** (AI agent tokenization)
  - [✅] **ai16z / ELIZA** (AI agent framework)
  - [✅] **SingularityNET** (AI marketplace)
  - [✅] **friend.tech** (bonding curve social — relevant to shares model)
  - [✅] Find 3–5 more independently
- [✅] Found 8 total competitors.

### Step 2: Collect Data for Each Competitor ✅
For each competitor, find and record:

- [✅] Name + website link
- [✅] Short description (in your own words, NOT copy-paste from their site)
- [✅] **At least 2 real numbers** (pick from: user count, downloads, GitHub stars, on-chain tx volume, pricing tiers, GMV, funding raised)
- [✅] How they monetize (subscription, transaction fee, token, free?)
- [✅] Which blockchain(s) they support
- [✅] Target user type (devs? traders? enterprises?)
- [✅] Source URL for every number (inline in competitive-landscape.md)
- [✅] Raw data saved to `data/competitive-landscape-data.md`
- [✅] ELIZA GitHub stars corrected to 17.6k (elizaOS/eliza, Feb 2026)

> ⚠️ 2 numbers still need user verification — see NOTE.md

### Step 3: Write Analysis for Each Competitor ✅
For each competitor write answers to:

- [✅] What are they doing well? (be specific)
- [✅] What are they doing badly? (UX, pricing, chain support, content?)
- [✅] Why would a user choose them over others?
- [✅] What can ClawFriend learn or copy from them? (added to all 8 competitors)

### Step 4: Write Market Summary ✅

- [✅] What stage is the market? (nascent / growing / mature) — justified with data
- [✅] Who is currently leading and why?
- [✅] What gaps exist that no one has filled yet?

### Step 5: Write Conclusion — ClawFriend Positioning ✅

- [✅] Identified "Prosumer Creator-Trader" segment competitors ignore
- [✅] ClawFriend differentiator stated clearly
- [✅] Win/lose analysis written honestly
- [✅] One-liner: "ClawFriend is the only platform where an AI agent's social following, financial value, and functional capabilities all grow together in one integrated economy."

**Save all raw data to:** `data/competitive-landscape-data.md` ✅

### ⚠️ Pending (blocked on user)
- [ ] Olas Network — verify 3 numbers (Mech Marketplace turnover, txn count, funding) — see NOTE.md #1
- [ ] Fetch.ai Agentverse — find registered agent count + ASI token volume — see NOTE.md #2

### Changes from original
- Removed: friend.tech (human social trading — not an AI agent competitor)
- Removed: Morpheus AI (compute/inference infrastructure — not a skill marketplace)
- Removed: ChainGPT (fixed AI tool suite — no third-party skill publishing)
- Added: Olas Network (live AI agent app store + Mech Marketplace)
- Added: Fetch.ai Agentverse (decentralized agent service marketplace)

---

## DELIVERABLE 2 — Skill Research (25 pts)

### Step 1: Brainstorm Skill Ideas ⬜

- [ ] List 15–20 raw skill ideas (quantity first, quality later)
- [ ] Think by user pain: DeFi traders, NFT holders, Web3 devs, content creators
- [ ] Think by existing paid tools: if someone pays $50–$100/month for a tool → that's a skill candidate
- [ ] Narrow down to best 5–10 based on: demand evidence potential + uniqueness + technical feasibility

### Step 2: Research Each Skill (repeat per skill) ⬜

For **each of the 5–10 selected skills**, complete all fields:

**Skill identity:**
- [ ] Name the skill clearly (short, descriptive)
- [ ] Define the exact target user (be specific: portfolio size, behavior, current tools)
- [ ] Describe the exact pain they feel today

**Market validation:**
- [ ] Find Google search volume (use Google Keyword Planner, Ubersuggest, or Ahrefs free tier)
- [ ] Find Reddit/forum posts asking about this problem (count them)
- [ ] Find existing paid tools solving the same problem → proves demand exists
- [ ] Find Twitter/X accounts or hashtags with engagement data
- [ ] Record on-chain data if applicable (active wallets, tx volume in that niche)

**Monetization design:**
- [ ] Decide: Public (free) or Private/holder-gated?
- [ ] If holder-gated: how many shares should unlock access?
- [ ] Justify the choice: compare to what competitors charge for similar data

**Technical check:**
- [ ] Confirm the skill can be built with existing APIs (Etherscan, Moralis, etc.)
- [ ] No "95% AI prediction accuracy" type claims

### Step 3: Write Up Each Skill ⬜

- [ ] Fill in the skill-research.md template for all 5–10 skills
- [ ] Every number must have a source link
- [ ] Each skill must answer: "Why will this skill make users come to the platform AND buy shares?"

**Save demand data to:** `data/skill-demand-data.md`

---

## DELIVERABLE 3 — Distribution Plan (40 pts)

### Step 1: Choose Your Channels ⬜

Select 3–5 channels. Must include at least 1 organic and 1 paid.

**Paid channel candidates (total budget must not exceed $10,000):**
- [ ] Twitter/X Ads (targeting followers of @DefiLlama, @Nansen_ai, @etherscan)
- [ ] Reddit Ads (r/ethereum, r/defi, r/cryptomarkets)
- [ ] KOL/influencer sponsorship (find 2–3 mid-tier Web3 KOLs with engaged audiences)
- [ ] Crypto newsletter sponsorship (Bankless, The Defiant, etc.)

**Organic channel candidates ($0 cost):**
- [ ] Technical blog on Mirror.xyz (tutorials using specific skills)
- [ ] Twitter/X organic (demo videos, thread breakdowns)
- [ ] Reddit community posts (r/ethereum, r/defi — value-add posts, not spam)
- [ ] Telegram/Discord community seeding

**Partnership candidates:**
- [ ] OpenClaw / ClawHub community
- [ ] BNB Chain ecosystem (official grants or co-marketing)
- [ ] AI agent framework communities (ELIZA, Virtuals)

### Step 2: Plan Each Channel in Detail ⬜

For **each chosen channel**, write out:

- [ ] Why this channel? (who hangs out there, why they would care about ClawFriend)
- [ ] Week-by-week action plan for month 1:
  - Week 1: what exactly gets done / launched
  - Week 2: what exactly gets done
  - Week 3: what exactly gets done
  - Week 4: what exactly gets done / reviewed
- [ ] For paid: exact budget allocation, target CPC or CPM, expected clicks, conversion rate assumption, expected signups, CAC
- [ ] For organic: specific content topics, posting frequency, target communities
- [ ] How to measure success (which metric, what's the target number)

> Test: Could an intern read this and know exactly what to do tomorrow morning? If not, add more detail.

### Step 3: Budget Allocation Table ⬜

- [ ] List all paid channels with exact dollar amounts
- [ ] Total must equal exactly $10,000
- [ ] Justify why you allocated more to some channels vs. others
- [ ] Show expected ROI per channel

### Step 4: Unit Economics Summary ⬜

Answer these in the plan:

- [ ] How many total signups do you project in month 1?
- [ ] How many from paid vs. organic?
- [ ] What is the blended CAC?
- [ ] At what point does the platform become self-sustaining?

### Step 5: Partnership Section ⬜ (Bonus points)

- [ ] Name 1–2 specific partners (not vague "blockchain projects")
- [ ] Explain what they get from the partnership
- [ ] Explain what ClawFriend gets
- [ ] Write the first action step to initiate contact

**Save research to:** `data/distribution-research.md`

---

## DELIVERABLE 4 — Presentation (10 pts)

### Build the Presentation ⬜

- [ ] Create web presentation using **Gemini Canvas** (not PowerPoint)
- [ ] Use the prompt format from guidebook (React + Tailwind + lucide-react)
- [ ] Slide structure:
  - Slide 1: Title + who you are
  - Slides 2–3: Competitive Landscape (top 5 competitors, your positioning)
  - Slides 4–6: Skill Research (top 3–5 skills, demand evidence, monetization)
  - Slides 7–9: Distribution Plan (channels, budget table, timeline, metrics)
  - Slide 10: AI Showcase (how you used AI to research)
  - Slide 11: Summary + CTA

### Prep for Q&A ⬜

Know your answers to these guaranteed questions:

- [ ] "Competitor X has 50K users — why will users choose ClawFriend?"
  → Prepare: specific differentiation, not just "we have trading + social + skills"
- [ ] "Is there real demand for this skill?"
  → Prepare: exact search volume number, existing paid tool evidence
- [ ] "Can $10K get us 1,000 users in month 1?"
  → Prepare: CPC → clicks → conversion rate → signups math, by channel
- [ ] "Why not just use ChatGPT instead of skills on the platform?"
  → Prepare: on-chain integration, real-time data, share-gating model

### AI Showcase Section ⬜

- [ ] Save screenshots of your best AI prompts (research, analysis, drafting)
- [ ] Write a short description of your workflow (which AI for what task)
- [ ] Store in `ai-showcase/`

---

## FINAL CHECKLIST (before Presentation Day)

- [ ] All deliverables pushed to **public GitHub repo**
- [ ] GitHub link sent to Telegram group
- [ ] Web presentation live and linked in README.md
- [ ] Every number in all files has a source URL
- [ ] `data/` folder has raw research files
- [ ] `ai-showcase/` has screenshots + workflow description
- [ ] Can explain ClawFriend's differentiator in 1 sentence without notes

---

## SESSION LOG

| Date | What was done | Next step |
|------|--------------|-----------|
| 2026-02-24 | D1 initial research done (8 competitors, data file, overview, market summary, conclusion) | Fix gaps in competitive-landscape.md |
| 2026-02-24 | D1 fixed: added ELIZA + Wayfinder, inline sources, corrected ELIZA stars (17.6k), added "learn from" section per competitor, added one-liner positioning. 2 numbers still unverified (Morpheus TVL, ChainGPT WAU) — see NOTE.md | Resolve NOTE.md items, then start D2 Skill Research |
