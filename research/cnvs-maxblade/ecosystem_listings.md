# Max Blade Ecosystem + Competitive Landscape

Maker: **Max Blade** (@_MaxBlade on X, ~4k+ followers; real name appears to be **Max Hansen** — Medium confidence). Indie hardware-then-software maker. Profile aggregator: https://indiemakerlist.com/p/max-blade/ (403 to WebFetch).

> All third-party pages (getdeskhub.com, producthunt.com, trustmrr.com, x.com, apps.apple.com) returned HTTP 403 to automated fetch; details below come from Google search-result snippets that quote those pages.

---

## A. Max Blade Products

### 1. DeskHub — https://getdeskhub.com
- **What it is (VERIFIED — High):** A physical **LED matrix desk device that displays your GitHub contribution graph** in the real world. Billed as "the first device that brings your GitHub contribution graph to the real world" and "the original habit tracker for developers using GitHub." Handmade in the USA.
- **Features (VERIFIED — Medium):** WiFi-connected, fetches GitHub info; over-the-air updates via an "update" button; roadmap includes displaying follower count, MRR, and manual habit tracking.
- **Status/Traction (VERIFIED — Medium):** His breakout product. First drop **sold out in 22 minutes**; **3,300+ followers** of the build journey; per his own X post it generated **"10k+ rev & 4k+ followers."** Multiple "drops" (drop #3 referenced). Sold via getdeskhub.com (per-unit product page exists: /product/deskhub-1).
- **Product Hunt:** Listed — "DeskHub: The Habit Teacher for Devs using GitHub" (https://www.producthunt.com/products/deskhub).
- **Sources:** https://x.com/_MaxBlade/status/1849457005859152239 ; https://getdeskhub.com/ ; https://www.producthunt.com/products/deskhub ; https://x.com/_MaxBlade/status/1833870996773757294

### 2. Talk Macros — iOS app (App Store id6749465739)
- **What it is (VERIFIED — High):** **NOT a dev-macros tool.** It is a **voice/text food-logging (calorie + protein tracking) app.** "Log meals in seconds with voice or text, see how many calories and how much protein you've got left, stay motivated with friends and streaks." Hands-free Siri logging; "quick AI" vs "precise database" mode; recipes, barcode scanning, calendar.
- **Pricing (VERIFIED — Medium):** Free w/ in-app purchases: **Pro Weekly $9.99**, **Pro Annual $29.99**. Requires iOS 18.5+ (also Mac M1+/macOS 15.5+, visionOS 2.5+).
- **Status/Traction (VERIFIED — Medium):** "Passed $1,000 in revenues in its first month."
- **Developer name:** listed as "Max Hansen" (basis for the real-name inference).
- **Sources:** https://apps.apple.com/us/app/talk-macros/id6749465739

### 3. QuickClaw — iOS app (App Store id6758868107) + https://quickclaw.app
- **What it is (VERIFIED — High):** "The world's first iOS app to deploy full **OpenClaw** (open-source AI agent framework, Claude-powered) in under 30 seconds." No setup, no Telegram, no API keys — "one app, one click." Each user gets an isolated private workspace; the agent can write docs/code, browse/research, set reminders, manage schedule/email, organize files, run multi-step tasks autonomously.
- **Voice mode (VERIFIED — High):** Has a **voice mode** ("speaking to your agent makes things 100x less annoying than typing commands"). This is the clearest confirmed use of voice in the Max Blade ecosystem and the likely predecessor tech to CNVS's voice control.
- **Monetization (VERIFIED — Medium):** **Credit-based** — free starter credits, buy more in-app; complex/longer tasks burn more credits.
- **Status/Traction (VERIFIED — Medium):** **1,400+ downloads** within ~a day of launch per maker. **TrustMRR: ~$952 in last 30 days** (Stripe-verified).
- **Sources:** https://x.com/_MaxBlade/status/2021175727375147201 ; https://x.com/_MaxBlade/status/2025962977736736897 ; https://quickclaw.app/ ; https://trustmrr.com/startup/quick-claw

### 4. HuntCaster — https://huntcaster.com
- **What it is (VERIFIED — High):** A **customizable live-stream overlay page for Product Hunt launches.** Enter your PH post URL + dev API key → get a stream URL to load into OBS; live stats updated every minute. Confetti every 25 votes, fire emoji when upvote rate spikes, fading recent comments. Customizable background gradient + logo.
- **Status/Pricing (VERIFIED — Medium):** Launched/featured ~Sept 1, 2024; sold in **beta at 50% off**, no refunds.
- **Sources:** https://www.producthunt.com/posts/huntcaster ; https://huntcaster.com/

### Ecosystem narrative
Trajectory: hardware hit (**DeskHub**, ~$10k+) → maker-tools (**HuntCaster**) → consumer AI apps (**Talk Macros** food logging, **QuickClaw** mobile agent w/ voice) → **CNVS** (his most ambitious: native-macOS multi-agent orchestrator w/ voice). QuickClaw's voice mode is the direct lineage for CNVS's "command with your voice" thesis.

---

## B. Competitive Landscape

CNVS sits in the crowded 2026 "multi-agent coding orchestrator" space. Its differentiators: **native macOS/Swift** (not Electron), **voice-first control**, **infinite canvas with named personas**, and **one-time pricing**.

### Direct / indie competitors

| Product | What it is | Pricing | Source |
|---|---|---|---|
| **Nyx** (getnyx.dev) | "Mission control for AI coding agents." Infinite-canvas macOS IDE; spawn/manage multiple agents (Claude Code, Codex, Gemini CLI, any CLI) as **live PTY/TUI tiles** on a zoomable workspace; live status. The closest analog to CNVS. | **$29 one-time**, 14-day trial, 3 devices, all future updates | https://getnyx.dev/ ; https://www.everydev.ai/tools/nyx |
| **The Cog** (thecog.dev) | "AI-native agent orchestration IDE." Spawn teams of agents across many models/providers as floating terminal windows; **31 MCP tools** for agent-to-agent messaging/task assignment/scheduling; Claude/Codex/Kimi/Gemini/Copilot/Grok/OpenClaude (200+ models); scheduled recurring prompts; **remote phone monitoring via Cloudflare tunnel** (Workshop mode, spatial canvas); Monaco editor + git panel. Open-source (github.com/the-cog-dev/cog). | (open source) | https://www.thecog.dev/ ; https://github.com/the-cog-dev/cog |
| **Cline Kanban** | "CLI-agnostic app for multi-agent orchestration." Run many agents in parallel, **each isolated in its own git worktree**; speaks Claude Code + Codex; mixed fleet on a kanban board. From the Cline team. | (part of Cline, open source) | https://cline.bot/cli ; https://cline.ghost.io/announcing-kanban/ |
| **Maestro** (runmaestro.ai / maestro.is) | Cross-platform desktop orchestrator for an agent fleet. Unlimited parallel Claude Code/Codex/Copilot/OpenCode; analytics/heatmaps; **Group Chat** (moderator AI routes to agents); mobile control via QR + Cloudflare tunnel; **Auto Run/Playbooks** (markdown checklist, overnight runs). Keyboard-power-user focused. | (desktop app) | https://runmaestro.ai/ ; https://www.maestro.is/ |

### Mainstream competitors

| Product | What it is | Source |
|---|---|---|
| **Conductor** | Mac dashboard: kanban board of agent sessions w/ 7+ WYSIWYG editors (markdown, code, mockups, Excalidraw, Prisma, CSV). "If you're on Mac and want a dashboard next to your editor." | nimbalyst.com / augmentcode.com tool roundups |
| **Claude Code** | Anthropic's terminal coding agent — the underlying CLI CNVS wraps (as persona "Marshall"). A primitive, not a head-to-head orchestrator. | anthropic / general |
| **OpenAI Codex app** | OpenAI's multi-agent coding app; the Codex CLI is wrapped by CNVS (persona "Ada"). | https://openai.com/index/introducing-the-codex-app/ |
| **Cursor** | AI code editor; its CLI is wrapped by CNVS (persona "Chase"). | cursor.com / general |

### How CNVS differentiates
- **Native macOS + Swift** → positions on performance/low-memory vs Electron-based rivals (claim asserted, not independently verified).
- **Voice-first** → "command an army of agents with your voice." Most competitors (Nyx, The Cog, Cline Kanban, Maestro, Conductor) are pointer/keyboard/kanban driven; voice is CNVS's distinct wedge.
- **Named personas in live terminal cards** (Marshall/Chase/Ada) → a UX/branding differentiator vs generic "agent tiles."
- **Infinite canvas** → shared with Nyx and The Cog (not unique).
- **One-time pricing** ($99–$169) → similar model to Nyx ($29 one-time); cheaper rivals exist, so CNVS competes on voice + polish, not price.
- **"Works with your existing subscriptions"** (BYO Claude/Cursor/Codex CLIs) → shared with Nyx/Cline/Maestro; table stakes, not unique.

**Net:** CNVS is a higher-priced, voice-first, design-forward entrant in a category where Nyx is the nearest twin (canvas + PTY tiles, but cheaper and keyboard-driven) and The Cog/Maestro/Cline Kanban compete on breadth (more models, MCP tooling, scheduling, remote control).

---

## Source list
- https://cnvs.dev/ (403 to fetch; via search snippets)
- https://getdeskhub.com/ ; https://www.producthunt.com/products/deskhub
- https://x.com/_MaxBlade (several status URLs cited inline)
- https://apps.apple.com/us/app/talk-macros/id6749465739
- https://quickclaw.app/ ; https://apps.apple.com/us/app/quickclaw/id6758868107 ; https://trustmrr.com/startup/quick-claw
- https://huntcaster.com/ ; https://www.producthunt.com/posts/huntcaster
- https://getnyx.dev/ ; https://www.thecog.dev/ ; https://cline.bot/cli ; https://runmaestro.ai/
- https://indiemakerlist.com/p/max-blade/
