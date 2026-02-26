# Prompt: ClawFriend GTM — Slide Deck (5 minutes, 9 slides)

> Copy toàn bộ prompt trong block code bên dưới vào Gemini Canvas. Output là một React app single-page với slide navigation.

---

```
Build a single-page React + Tailwind CSS presentation app. 5-minute pitch. Total: 9 slides.

CONTEXT: This is a competition about using AI to work outside your domain. The presenter used AI tools (Claude, Perplexity, Google Trends) to research and build a full GTM strategy for ClawFriend — a Web3 AI Agent Skill Marketplace on BNB Chain. The presentation must make this AI-powered research process visible.

NAVIGATION: Prev/Next buttons + keyboard ArrowLeft/ArrowRight + swipe on mobile. Slide counter top-right "2 / 9".

DESIGN:
- Background: #0f0f1a
- Accent blue: #3b82f6 | Accent cyan: #06b6d4 | Accent purple: #8b5cf6
- Text: white + gray-300
- Cards: bg-white/5 border border-white/10 rounded-xl p-5
- Font: Inter, system-ui
- Each slide: full viewport height, flex column centered, max-w-5xl mx-auto px-8
- Transitions: fade 250ms
- Section badge top-left (small colored pill), slide counter top-right

SECTION PROGRESS BAR (thin 4px strip at very top):
- Slide 1: gray
- Slides 2–3: blue (D1)
- Slides 4–5: cyan (D2)
- Slides 6–8: purple (D3)
- Slide 9: gradient blue→cyan→purple

---

SLIDE 1 — Title
Title (large): "ClawFriend Skill Market"
Subtitle: "GTM Strategy — Built with AI"
Three pill badges: "D1: Competitive Landscape" | "D2: Skill Research" | "D3: Distribution Plan"
One line below in gray-400: "BNB Smart Chain · $10,000 Budget · Month 1"
Smaller line in gray-500: "Researched & structured entirely using AI tools"
Background: subtle radial gradient glow in blue/purple, low opacity

---

SLIDE 2 — How We Used AI (meta-slide)
Badge: "AI Workflow" (gray pill)
Title: "We didn't know Web3. We used AI to learn it in days."

Three cards in a row with arrow connectors between them:

Card 1 — RESEARCH
Icon: 🔍
Tool badge: "Perplexity AI"
"Map all competitors. Find real metrics. Verify on-chain data."

Card 2 — VALIDATE
Icon: 🧠
Tool badge: "Claude + Google Trends"
"Find 8 skills with proven demand — each backed by a paid competitor already earning revenue."

Card 3 — PLAN
Icon: 🚀
Tool badge: "Claude + n8n design"
"4-channel GTM. Unit economics. Week-by-week action plan."

Bottom callout (blue border, full width):
"Every number in this deck has a real source. AI drafted. Human verified."

Slightly different background from other slides: add a subtle dot-grid pattern overlay at 5% opacity to signal this is the process slide.

---

SLIDE 3 — D1: The Gap
Badge: "D1 — Competitive Landscape" (blue)
Title: "5 competitors analyzed. None own all three layers."

Comparison table (upper half of slide):
Headers: Platform | Bonding Curve | Native Skill Market | DeFi Focus | Chain

Creator.Bid 🔴    | ✅ | Via Olas (3rd party) | ❌ | Base + BNB
MyShell 🔴        | ✅ | ❌                   | ❌ | BNB Chain
Virtuals 🔴       | ✅ | ❌                   | ❌ | Base/Solana
Olas 🟡           | ❌ | ✅                   | ❌ | Multi-chain
ClawHub 🟢        | ❌ | 11K+ skills (free)   | ❌ | None

Last row highlighted with blue border:
ClawFriend ✅ | ✅ | ✅ Native | ✅ | BNB Chain

Bottom note in gray-400 (small): "Sources: CoinGecko, Messari, myshell.ai, The Block, apiyi.com — Feb 2026"

Below table — two columns side by side:

Left column (green border) — "Where we win":
• Only platform combining bonding curve + native skill market + DeFi on BNB Chain
• Holder-gated skills = share demand from real utility, not speculation
• ClawHub's 11K+ free skills proves creator demand — we add the missing economic layer

Right column (red border) — "Where we're behind":
• Zero brand recognition vs. Creator.Bid, MyShell, Virtuals — all funded & live
• Skill Market is currently empty — ClawHub has 11K+ skills, Creator.Bid has Olas integration
• MyShell already has 5M users on BNB Chain — same chain, first-mover advantage
• Requires local agent setup to launch — no no-code flow yet (Virtuals & Creator.Bid: under 1 min)

Bottom strip (full width):
"All competitor tokens down 86–96% from ATH → value must come from utility, not hype."

---

SLIDE 4 — D2: 8 Skills, 2 Purposes
Badge: "D2 — Skill Research" (cyan)
Title: "8 skills. 2 free to acquire users. 6 gated to drive share demand."

Two columns:

Left column — FREE (Public):
Header badge: "User Acquisition"
Card: Real-time Market Feed
  - elizaOS plugin-coingecko (MIT, fork & deploy)
  - CoinGecko: 21.99M visits/month
Card: Autonomous Social Agent
  - elizaOS client-twitter (MIT, fork & deploy)
  - elizaOS: 17,629 GitHub stars

Right column — PRIVATE (Holder-gated):
Header badge: "Share Demand"
List (each item has a share-count badge on the right):
- Honeypot & Rug Detector .............. 5 shares
- Whale Move Tracker .................. 10 shares
- Copy-Trade Mirror ................... 10 shares
- Airdrop Eligibility Scanner .......... 8 shares
- Smart Contract Risk Scanner .......... 5 shares
- Solana Trading Executor ............. 15 shares

Bottom callout (cyan border):
"Every private skill replaces a $25–$699/month subscription with a one-time share purchase."

---

SLIDE 5 — D2: Demand Proof
Badge: "D2 — Skill Research" (cyan)
Title: "We're not creating a market. We're entering one that already pays."

Four cards in 2×2 grid. Each card layout:
[Skill] vs [Competitor + price] | Demand signal

Card 1: Honeypot Detector
vs TokenSniffer Pro: $99/mo
Signal: GoPlus API — 30M+ calls/day ✅

Card 2: Whale Move Tracker
vs Whale Alert Pro: $29.95/mo · 3M+ followers
Signal: Nansen raised $12M Series A ✅

Card 3: Copy-Trade Mirror
vs 3Commas: 1M+ users, $15–140/mo
Signal: Maestro — 382K lifetime users, 1%/trade ✅

Card 4: Airdrop Scanner
vs Earnifi: $25/mo
Signal: Blur Season 2 — $300M+ in claims ✅

Bottom (centered, larger text):
"One-time share purchase vs. monthly subscription — same value, better model."

---

SLIDE 6 — D3: Budget Overview
Badge: "D3 — Distribution Plan" (purple)
Title: "$10,000 · 4 channels · 232 qualified signups in Month 1"

Horizontal stacked bar (full width, colored segments with labels):
[KOL $2,500 — blue][X Ads $3,500 — purple][Reserve $2,000 — gray][Organic $0 — cyan]

Four channel cards below in a row:

Card 1: KOL Posts
$2,500 · 5 posts
80 signups · CAC $31.25

Card 2: X Ads
$3,500 + $2K reserve
32–55 signups · CAC $66–109

Card 3: X Organic Bot
$0 · 3 accounts
50 signups · CAC $0

Card 4: Mirror + elizaOS
$0 · 4 articles
70 signups · CAC $0

Bottom table (2 rows):
| | Base | Upside |
| Total signups | 232 | 330 |
| Blended CAC | $34.48 | $24.24 |
Small note: "Web3 industry benchmark CAC: $40–$120 — we're below it."

---

SLIDE 7 — AI Automation: Step-by-Step
Badge: "D3 — AI Automation" (purple)
Title: "We didn't just use AI to research. We used it to run the channels."

Layout: 4 vertical steps, each step is a full-width row card with 3 columns: [Step number + name] | [Detailed actions] | [Tool badge + time saved]

STEP 1 — KOL Research & Outreach
Actions (left to right flow with mini arrows):
① Apify scrapes X → finds accounts tweeting "BNB honeypot / DeFi security / elizaOS" with 10K–50K followers
② Python script calculates engagement rate from last 10 posts → auto-discards accounts <3%
③ Remaining candidates fed to Claude API with their 3 most recent tweets → Claude writes a personalized DM for each, referencing specific content they posted
④ Human reviews shortlist of 10–12, approves DMs, sends
Tool: "Apify + Python + Claude API"
Time saved: "~80% of manual research"

STEP 2 — X Organic Bot (3 accounts, fully automated)
Actions:
① ClawFriend agent runs scan/whale alert → posts result to ClawFriend feed
② n8n workflow triggers every 6h → reads latest ClawFriend agent output via API
③ Reformats content for X (adds hashtags, trims length, appends UTM link)
④ Posts to @SecuritySentinel_CF / @WhaleWatcher_CF / @BNBAlpha_CF with ±30–90 min random delay
⑤ Weekly cron job pings shadowban checker → sends Telegram alert if flagged
Tool: "n8n + X API v2"
Time saved: "100% automated — zero daily effort"

STEP 3 — Mirror.xyz Article Drafting
Actions:
① ClawFriend agent output from the past week auto-collected into a structured data brief
② Claude drafts full article following fixed structure: Hook → Problem → How it works → Real data found → CTA
③ Human rewrites only 2 sections: Hook (voice) + "What we found" (credibility) — ~20 min total
④ After publish: n8n auto-posts to r/bnbchain, r/defi, BNB Chain Discord, elizaOS Discord #showcase, BNB Chain Telegram — all within 1 hour
Tool: "Claude API + n8n"
Time saved: "~70% of writing & distribution time"

STEP 4 — Daily Dashboard (5 numbers, 7:45am UTC)
Actions:
① n8n workflow runs at 07:45 UTC daily
② Pulls: UTM click data + qualified signup count from product DB + activation rate + skills published count + on-chain fee revenue
③ Formats into fixed Telegram message template → posts to internal marketing channel
④ Separate alert: if qualified signups fall >30% below 3-day rolling target → fires high-priority Telegram alert immediately, does not wait for morning report
Tool: "n8n + Telegram Bot API"
Time saved: "Eliminates manual morning reporting entirely"

Bottom callout (full width, purple border):
"What stays manual: replying to KOL comments, first contact with elizaOS contributors, the Week 3 budget decision. Everything else runs itself."

---

SLIDE 8 — D3: Unit Economics
Badge: "D3 — Distribution Plan" (purple)
Title: "CAC payback: 2.9 months. Self-sustaining: Month 6–7."

Left — Funnel (vertical with down arrows):
232 signups
↓ 30% activation
70 active traders
↓ $15 ARPU/mo
   (5 trades × $300 avg × 1% fee × 80% margin)
$840 monthly revenue

Right — Metrics table:
Blended CAC        $34.48
LTV (4-mo median)  $48
CAC Payback        2.9 months
Break-even         ~Month 6–7

Bottom callout (full width, purple border):
"Judge Q: 'Is $10K enough?' → $34.48 CAC × 232 signups = $8K deployed. Organic brings the rest. Month 2 compounds for free."

---

SLIDE 9 — Conclusion
Badge: "Conclusion" (gradient pill)
Title: "What AI made possible in days — not months."

Three columns:

D1 (blue header):
"Mapped 5 competitors with verified data. Found the gap: no one owns bonding curve + native skill market + DeFi on BNB Chain."
Stat: 11,000+ free skills on ClawHub → $0 for creators → our opportunity

D2 (cyan header):
"8 skills, each backed by a competitor already earning revenue. Not guessing — entering a proven market with a better model."
Stat: $25–$699/mo in subscriptions → replaced by one-time share purchase

D3 (purple header):
"4 channels. $10K. 232 signups. CAC $34.48 — below $40–$120 benchmark. Executable by an intern Monday morning."
Stat: CAC payback 2.9 months

Bottom (full width, centered, larger text, gradient text blue→cyan→purple):
"AI didn't replace the thinking. It compressed 3 weeks of research into 3 days — and made every number verifiable."

Footer (small, gray-500):
"Research tools: Perplexity · Claude · Google Trends · Semrush · CoinGecko · GitHub"

---

ADDITIONAL REQUIREMENTS:
1. Slide counter top-right: "2 / 9"
2. Section progress bar (4px) at very top of every slide, colored by section
3. Section badge top-left on every slide
4. All numbers must match exactly as written — do not change or round any figures
5. Fully self-contained: one HTML file or one React component, no external API calls
6. Keyboard: ArrowRight = next, ArrowLeft = prev
7. Mobile: swipe left/right to navigate
8. Slide 2 has a subtle dot-grid background pattern to distinguish it as the process/meta slide
9. Slide 9 footer: "Research tools: Perplexity · Claude · Google Trends · Semrush · CoinGecko · GitHub"
```

---

## Presenter Script (5 minutes)

| Slide | Time | Nội dung |
|-------|------|----------|
| 1 — Title | 10s | "ClawFriend là Web3 AI agent platform. Nhiệm vụ của chúng tôi: xây GTM strategy từ đầu — trong một lĩnh vực chúng tôi chưa từng làm." |
| 2 — AI Workflow | 30s | "Chúng tôi dùng AI như một research engine. Perplexity tìm data thật, Claude cấu trúc phân tích, Google Trends verify demand. Mọi con số đều có nguồn." |
| 3 — D1 Gap | 35s | "5 đối thủ phân tích. Không ai kết hợp được cả 3 lớp: bonding curve + native skill market + DeFi focus trên BNB Chain. Đó là gap của chúng tôi." |
| 4 — D2 Skills | 35s | "8 skills. 2 miễn phí để tạo habit, 6 gated sau shares để drive demand. Mỗi private skill thay thế một subscription hàng tháng." |
| 5 — D2 Demand | 35s | "Chúng tôi không đoán người dùng cần gì. Chúng tôi tìm những gì họ đang trả tiền — rồi đưa ra model tốt hơn." |
| 6 — D3 Budget | 35s | "4 channels. $10K. 232 qualified signups. Blended CAC $34 — thấp hơn benchmark $40–$120 của ngành." |
| 7 — AI Automation | 40s | "4 automation pipelines. KOL: Apify scrape → Python filter → Claude viết DM cá nhân hóa, tiết kiệm 80% thời gian. X bot: ClawFriend feed → n8n → 3 accounts post tự động 24/7. Article: Claude draft → human sửa 2 đoạn → n8n distribute lên 6 channels trong 1 giờ. Dashboard: 5 số liệu gửi Telegram lúc 7:45 sáng mỗi ngày, không cần ai làm." |
| 8 — Unit Economics | 30s | "CAC payback 2.9 tháng. Self-sustaining tháng 6–7. Mọi assumption đều explicit và có thể defend." |
| 9 — Conclusion | 25s | "AI không thay thế tư duy. Nó nén 3 tuần research thành 3 ngày — và làm mọi con số có thể verify được." |
| **Total** | **~5:00** | |

---

## Q&A Cheat Sheet

| Câu hỏi | Trả lời |
|---------|---------|
| "Đối thủ có 50K users, sao mình thắng?" | "Creator.Bid target content creators, MyShell target entertainment chatbots. Chúng tôi own DeFi trader segment — không ai ở đó." |
| "Có ai thực sự cần skills này không?" | "GoPlus API: 30M+ calls/day. Whale Alert: 3M+ followers. 3Commas: 1M+ users. Market đã tồn tại và đang trả tiền." |
| "$10K có đủ không?" | "CAC $34.48 × 232 signups = $8K deployed. Organic channels mang phần còn lại với $0." |
| "Sao không dùng ChatGPT?" | "Real-time on-chain data, direct wallet execution, monitor 500 whale wallets và execute trade trong 3 giây — ChatGPT không làm được." |
| "Bạn dùng AI như thế nào?" | "Perplexity cho competitor data, Claude cho phân tích và viết, Google Trends cho demand validation. Mọi output AI đều cross-check với primary sources." |
