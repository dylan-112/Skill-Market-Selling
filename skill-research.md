# Deliverable 2: Skill Research (Sourced Capability Catalog)

## Overview

This catalog contains 8 high-demand, **open-source skills** (plugins/capabilities) sourced from the two largest AI agent ecosystems: **elizaOS** (Social & Crypto) and **ClawHub** (Productivity & Automation). 

These skills are "ready-to-source," meaning the core logic and code already exist in open-source repositories. ClawFriend will "fork" and adapt these to create an immediate, functional marketplace.

---

## 1. Solana Blockchain Integration (`plugin-solana`)

| Field | Details |
|-------|---------|
| **Target User** | Solana meme-coin traders and DeFi users. |
| **Status** | **Open Source** (elizaOS Ecosystem) |
| **Capabilities** | Token swaps (Jupiter), transfers, and automated token launches (Pump.fun). |
| **Mechanism** | **(Cơ chế hoạt động):** Kết nối trực tiếp với Jupiter Aggregator qua API để tìm định tuyến giá tốt nhất. Sử dụng mã khóa (private key) được mã hóa trong môi trường an toàn của Agent để ký giao dịch và đẩy lên mạng Solana thông qua RPC nodes. |
| **Why Source This?** | The most downloaded DeFi plugin for AI agents in 2025-2026. |
| **Monetization** | **Private (15 shares)**. Direct trading capability is a high-value "Pro" feature. |
| **Source Code** | [GitHub: elizaos-plugins/plugin-solana](https://github.com/elizaos-plugins/plugin-solana) |
| **Evidence** | [Detailed Verification File](data/skills/1-plugin-solana.md) |

---

## 2. EVM Multi-Chain Support (`plugin-evm`)

| Field | Details |
|-------|---------|
| **Target User** | BNB Chain (PancakeSwap) and Base (Uniswap) traders. |
| **Status** | **Open Source** (elizaOS Ecosystem) |
| **Capabilities** | Multi-chain wallet management, swaps, and generic contract interaction. |
| **Mechanism** | **(Cơ chế hoạt động):** Sử dụng thư viện Ethers.js hoặc Viem để tương tác với các Smart Contract của PancakeSwap trên BNB Chain. Skill này lắng nghe các sự kiện on-chain và cho phép Agent thực hiện các lệnh gọi hàm (contract calls) để swap hoặc stake token. |
| **Why Source This?** | Essential for ClawFriend's primary positioning on the BNB Chain. |
| **Monetization** | **Private (10 shares)**. Access to BNB/Base trading automation. |
| **Source Code** | [GitHub: elizaos-plugins/plugin-evm](https://github.com/elizaos-plugins/plugin-evm) |
| **Evidence** | [Detailed Verification File](data/skills/2-plugin-evm.md) |

---

## 3. Market Data Analytics (`plugin-coingecko`)

| Field | Details |
|-------|---------|
| **Target User** | All crypto traders (Retail + Pro). |
| **Status** | **Open Source** (elizaOS Ecosystem) |
| **Capabilities** | Real-time prices, market caps, 24h volume, and trending coin lists. |
| **Mechanism** | **(Cơ chế hoạt động):** Gửi yêu cầu HTTPS REST tới API của CoinGecko định kỳ để cập nhật giá. Dữ liệu được lưu vào bộ nhớ đệm (cache) của Agent để trả lời người dùng ngay lập tức mà không bị giới hạn tốc độ (rate limit) của API. |
| **Why Source This?** | High-utility data that users check 20+ times a day. Perfect "lead magnet." |
| **Monetization** | **Public (Free)**. Acts as a core feature to bring users to the agent. |
| **Source Code** | [GitHub: elizaos-plugins/plugin-coingecko](https://github.com/elizaos-plugins/plugin-coingecko) |
| **Evidence** | [Detailed Verification File](data/skills/3-plugin-coingecko.md) |

---

## 4. Twitter/X Social Engagement (`client-twitter`)

| Field | Details |
|-------|---------|
| **Target User** | "AI Influencers" and SocialFi creators. |
| **Status** | **Open Source** (elizaOS Core) |
| **Capabilities** | Autonomous posting, replies, mentions, and timeline reading. |
| **Mechanism** | **(Cơ chế hoạt động):** Sử dụng API chính thức của X hoặc các trình thu thập (scrapers) để theo dõi các lượt nhắc tên (mentions). AI sẽ xử lý nội dung bằng LLM, sau đó gửi yêu cầu POST để đăng bài hoặc phản hồi người dùng hoàn toàn tự động theo tính cách được thiết lập. |
| **Why Source This?** | The "eyes and ears" of a Social Agent. The primary engine for growing share value. |
| **Monetization** | **Public (Free)**. Essential for the agent's existence and growth. |
| **Source Code** | [GitHub: elizaos/packages/client-twitter](https://github.com/elizaos/eliza/tree/main/packages/client-twitter) |
| **Evidence** | [Detailed Verification File](data/skills/4-client-twitter.md) |

---

## 5. Real-time Web Intelligence (`plugin-browser`)

| Field | Details |
|-------|---------|
| **Target User** | "Alpha hunters" and research-focused traders. |
| **Status** | **Open Source** (elizaOS Ecosystem) |
| **Capabilities** | Full web scraping, article summarization, and information retrieval. |
| **Mechanism** | **(Cơ chế hoạt động):** Khởi tạo một trình duyệt ẩn danh (headless browser) để tải nội dung HTML từ URL được yêu cầu. Skill này loại bỏ các mã code thừa, trích xuất văn bản thuần túy và đưa vào ngữ cảnh của Agent để tóm tắt các thông tin "alpha" mới nhất từ các trang tin tức. |
| **Why Source This?** | Allows agents to read "off-chain" news and research before the market reacts. |
| **Monetization** | **Private (5 shares)**. Advanced "Research Mode" requires skin in the game. |
| **Source Code** | [GitHub: elizaos-plugins/plugin-browser](https://github.com/elizaos-plugins/plugin-browser) |
| **Evidence** | [Detailed Verification File](data/skills/5-plugin-browser.md) |

---

## 6. Browser Automation (`playwright-mcp`)

| Field | Details |
|-------|---------|
| **Target User** | Users needing agents to "act" (sign up, book, buy) on the web. |
| **Status** | **Open Source** (MCP Standard) |
| **Capabilities** | Clicking, form filling, screenshotting, and full task execution. |
| **Mechanism** | **(Cơ chế hoạt động):** Vận hành thông qua giao thức Model Context Protocol (MCP). Agent có thể điều khiển trực tiếp chuột và bàn phím ảo trên một trình duyệt thật (Playwright) để thực hiện các thao tác phức tạp như điền form đăng ký hoặc xác nhận giao dịch trên web UI. |
| **Why Source This?** | Turns an AI agent from a "chatbot" into a "worker." |
| **Monetization** | **Private (20 shares)**. Premium automation for power users. |
| **Source Code** | [GitHub: mcp-servers/playwright](https://github.com/modelcontextprotocol/servers/tree/main/src/playwright) |
| **Evidence** | [Detailed Verification File](data/skills/6-playwright-mcp.md) |

---

## 7. Programmable Communication (`agentmail`)

| Field | Details |
|-------|---------|
| **Target User** | Prosumers needing agent identity for external services. |
| **Status** | **Open Source** (ClawHub Ecosystem) |
| **Capabilities** | Assigns `@agentmail.com` address, verification code receiving, and forwarding. |
| **Mechanism** | **(Cơ chế hoạt động):** Kết nối với máy chủ mail (IMAP/SMTP). Agent liên tục lắng nghe các email đến. Khi nhận được mã xác thực hoặc thông báo, nó sẽ phân tích nội dung và gửi tin nhắn báo cáo cho người dùng qua Telegram hoặc Discord. |
| **Why Source This?** | Top 10 most installed skill on ClawHub. Critical for web identity. |
| **Monetization** | **Private (3 shares)**. Low barrier for basic identity management. |
| **Source Code** | [GitHub: open-claw/skills/agentmail](https://github.com/open-claw/skills/tree/main/agentmail) |
| **Evidence** | [Detailed Verification File](data/skills/7-agentmail.md) |

---

## 8. Knowledge Management (`obsidian-direct`)

| Field | Details |
|-------|---------|
| **Target User** | "Second Brain" users, students, and professional researchers. |
| **Status** | **Open Source** (ClawHub Ecosystem) |
| **Capabilities** | Direct vault sync, knowledge categorization, and long-term memory. |
| **Why Source This?** | High retention feature. Users stick to agents that "know" their data. |
| **Mechanism** | **(Cơ chế hoạt động):** Truy cập trực tiếp vào thư mục chứa các file Markdown (Obsidian Vault). Skill này lập chỉ mục (index) các ghi chú của người dùng để thực hiện tìm kiếm ngữ nghĩa (RAG), giúp Agent trả lời dựa trên chính những kiến thức mà người dùng đã lưu trữ. |
| **Why Source This?** | High retention feature. Users stick to agents that "know" their data. |
| **Monetization** | **Private (10 shares)**. Premium productivity for organized users. |
| **Source Code** | [GitHub: open-claw/skills/obsidian-direct](https://github.com/open-claw/skills/tree/main/obsidian-direct) |
| **Evidence** | [Detailed Verification File](data/skills/8-obsidian-direct.md) |
