---
title: "CNVS & Max Blade — Deep Intelligence Report"
aliases: [CNVS deep report, Max Blade dossier]
tags: [research, competitive-intel, cnvs, max-blade, ai-agents, vibe-coding, macos, indie-hacker]
created: 2026-06-25
status: complete
confidence: mixed (see per-claim tags)
sources_primary: [cnvs.dev, "x.com/_MaxBlade", "youtube.com/@MaxBladeTv", getdeskhub.com, quickclaw.app, huntcaster.com]
related: ["[[jarvis-desktop-orchestrator]]", "[[ai-coding-agents-landscape]]"]
artifacts:
  - "[[maxblade_videos.txt]]"
  - "[[maxblade_x_archive]]"
  - "[[maxblade_dossier_notes]]"
  - "[[cnvs_site_analysis]]"
  - "[[ecosystem_listings]]"
---

# CNVS & Max Blade — Deep Intelligence Report

> [!abstract] What this is
> A maximum-effort intelligence sweep on **[[CNVS]]** (cnvs.dev), the indie macOS multi-agent
> coding tool, and its maker **[[Max Blade]]** (@_MaxBlade). Compiled 2026-06-25 from live web
> sources via WebSearch + parallel research subagents. Every load-bearing claim carries a
> confidence tag and a source. **Read the [Access Gaps](#10-source-list--access-gaps) section
> before trusting any single number** — the two highest-value retrieval paths (full YouTube
> transcripts and full X post text) were both blocked by this environment's egress policy, so
> coverage is real but incomplete and honestly bounded.

---

## 1. Executive Summary

**CNVS** ("Canvas") is a **native macOS (Swift) app that runs Claude Code, Cursor, and Codex in
parallel on one infinite canvas, controlled by voice** — tagline **"Command an army of agents
with your voice."** Each agent appears as a named persona in a live terminal card: **Marshall =
Claude Code, Chase = Cursor, Ada = Codex.** It is **BYO-subscription** ("works with your existing
AI subscriptions, no monthly subscription") and sells for a **one-time $99 / $129 / $169** depending
on how early you buy. It launched in 2026 and is, by the only verifiable revenue signal (TrustMRR),
**still extremely early / near pre-revenue at index time** — though a separate, unverifiable
search-synthesis figure cites $16,609 MRR. (confidence: High on shape/pricing; Low on traction.)

**Max Blade** is a build-in-public indie maker — a **self-described "30-year-old dad bootstrapping…
in my basement after my kids go to bed."** Likely real name **Max Hansen** (cross-platform
inference, not self-confirmed). His arc: **DeskHub** (LED-matrix GitHub-graph desk device, his ~$10k
breakout) → **HuntCaster** (Product Hunt launch overlay) → **Talk Macros** (a voice **food-logging**
iOS app — *not* a dev tool) → **QuickClaw** (one-tap mobile OpenClaw agent, with voice mode) → **CNVS**.
He runs a near-daily YouTube series, **"Vibe coding until I buy my family a house,"** whose video
titles broadcast a running revenue figure.

> [!warning] The single biggest correction to the starting brief
> Two priors did **not** survive verification and should be downgraded:
> 1. **"Talk Macros" is not a developer macro tool** — it is a **calorie/protein food-logging app**
>    (voice + text). The name is misleading.
> 2. **"Voice = GPT Realtime 2"** and the **"remote canvas on a VPS"** feature are **unconfirmed for
>    CNVS.** Voice control definitely exists; the specific engine and the VPS feature could not be
>    sourced to cnvs.dev. (His *other* app, QuickClaw, is where voice is firmly confirmed.)

---

## 2. CNVS — Full Product Breakdown

> [!note]- Method & reliability (click to expand)
> `cnvs.dev` returns **HTTP 403** to automated fetch (bot protection / egress policy), as do x.com,
> Product Hunt, TrustMRR, and the App Store. Everything below is reconstructed from **Google-indexed
> search snippets that quote the live pages**, cross-checked across multiple queries. "VERIFIED"
> means a snippet directly quoted the source; it is not a substitute for reading the page.

### Tagline & thesis
- **Tagline (VERIFIED, High):** *"Command an army of agents with your voice."* — homepage title, cnvs.dev.
- **One-liner (VERIFIED, High):** *"Runs Claude, Cursor, and Codex in parallel on one canvas: you
  direct, they build, you ship"* — with a *"no bottlenecks"* framing.
- **"Context window is the bottleneck" thesis (REPORTED, Medium):** The *"no bottlenecks"* positioning
  is on the page; the exact "your/human context window is the bottleneck" sentence could **not** be
  pulled verbatim. The idea is consistent with 2026 discourse but treat the precise wording as unconfirmed.

### Feature inventory

| Feature | Status | Conf. | Note |
|---|---|---|---|
| Multiple agents in **parallel on one canvas** | VERIFIED | High | "Claude, Cursor, and Codex in parallel on one canvas" |
| **Agentic voice control** | VERIFIED | High | The core tagline / wedge |
| **Named personas** in live terminal cards | VERIFIED | High | Rendered as terminal-like cards with live status |
| Persona **Marshall → Claude Code** | VERIFIED | Med-High | |
| Persona **Chase → Cursor** | VERIFIED | Med-High | |
| Persona **Ada → Codex** | VERIFIED | Med-High | |
| Personas shown doing live work (read code, edit files, run tests, exec commands) | VERIFIED | Medium | |
| **Localhost / preview pane** (e.g. localhost:3000) | VERIFIED | Medium | |
| **Themes** (multiple) | VERIFIED | High | "all themes" in pricing copy |
| Voice engine = **GPT Realtime 2** | UNVERIFIED | Low | Not in any CNVS snippet; plausible from QuickClaw lineage |
| **Remote canvas on a VPS** → ship to prod | UNVERIFIED | Low | "you ship" is in copy; no VPS/remote wording found |
| **Gemini** persona/CLI support | UNVERIFIED | Low | No 4th persona surfaced; competitors confirm Gemini, CNVS does not |
| **"Works with existing subscriptions"** (BYO CLIs) | VERIFIED | Med-High | "no monthly subscription" |

### Demo walkthrough (reconstructed, Medium)
The homepage presents the three personas as **live terminal cards on a canvas**, each visibly working
a task with status (reading code, updating files, running tests, executing commands), alongside a
**local preview** (localhost) — i.e. you speak/direct, the named agents execute in parallel, and you
watch and ship. A dedicated CNVS demo/launch **video** is referenced in the ecosystem but **was not
locatable on YouTube via search** (see [§6](#6-youtube--per-video-summaries--themes)).

### Personas
> [!quote] The cast
> **Marshall** = Claude Code · **Chase** = Cursor · **Ada** = Codex
> Branding real CLI agents as named "characters" in live terminal cards is CNVS's signature UX move —
> a differentiator vs the generic "agent tiles" of competitors. No Gemini/4th persona was confirmed.

---

## 3. CNVS — Complete Tech Stack (per-item confidence)

| Stack claim | Confidence | Source basis |
|---|---|---|
| Native **macOS** app | VERIFIED — High | cnvs.dev snippets ("native macOS") |
| Built in **Swift** | VERIFIED — High | cnvs.dev snippets ("built in Swift") |
| Wraps **Claude Code** CLI (Marshall) | VERIFIED — High | persona mapping |
| Wraps **Cursor** CLI (Chase) | VERIFIED — High | persona mapping |
| Wraps **Codex** CLI (Ada) | VERIFIED — High | persona mapping |
| **BYO-subscription** model (drives your own CLI logins) | VERIFIED — Med-High | "works with your existing AI subscriptions" |
| **PTY-wrapped** agent CLIs | REPORTED — Medium | Architecturally implied; nearest competitor (Nyx) states "live PTY/TUI tiles" explicitly |
| **Low memory / "insanely performant"** | UNVERIFIED — Low | Native-Swift positioning is consistent, but exact wording not sourced |
| Voice = **GPT Realtime 2** | UNVERIFIED — Low | Not stated for CNVS; GPT-Realtime-2 is a real OpenAI model |
| **Gemini** CLI support | UNVERIFIED — Low | Not surfaced for CNVS |
| **VPS / remote canvas** | UNVERIFIED — Low | Not surfaced for CNVS |

**Net:** The *shape* is solid and verified — **a native Swift macOS shell that orchestrates the real
Claude Code / Cursor / Codex CLIs under your own subscriptions, with a voice layer and a canvas UI.**
The *specifics* of the voice engine, memory claims, Gemini support, and remote/VPS deployment are
**unconfirmed** and should not be repeated as fact.

---

## 4. CNVS — Pricing, Positioning, Thesis, Traction

### Pricing (VERIFIED — Med-High; one-time, no subscription)

| Tier | One-time price | License band |
|---|---|---|
| Founder / earliest | **$99** | first licenses |
| Mid | **$129** | ~#6–50 |
| Later | **$169** | ~#51–150 |

Included (all tiers, High): *"every agent, voice, all themes, all 1.x updates forever"* and *"works
with your existing AI subscriptions, no monthly subscription."* The **$99** tier + inclusions are
high-confidence; the **$129/$169 band boundaries rest on a single strong snippet** (Medium).

### Positioning
- **Voice-first** is the wedge — almost every competitor is pointer/keyboard/kanban-driven.
- **Anti-subscription / one-time** pricing, consistent with Max Blade's stated values.
- **Design-forward / personas** as a brand moat over commodity "agent orchestrators."

### Traction (low confidence — conflicting signals)
- **TrustMRR (VERIFIED-ish, Medium):** ~**$5 total / $2 MRR** (Stripe-verified) at index time → essentially **pre-revenue / brand-new**.
- **$16,609 MRR (UNVERIFIED, Low):** a search-synthesis figure attributed to TrustMRR; the page itself 403'd and this **contradicts** the $5/$2 reading. **Do not cite as fact.**
- **Product Hunt:** **no confirmed CNVS launch by Max Blade** ("CNVS" PH hits were unrelated — a lean-canvas tool and the Cineverse stock ticker).
- **Beta** links posted on X (e.g. status/2042668898915356806).

> [!caution] Reconcile before quoting
> The two traction numbers ($5/$2 vs $16,609 MRR) cannot both be right. The most likely reading: CNVS
> is **very new**, the low number is the real Stripe-verified figure, and the high number is a
> mis-synthesis (possibly conflating CNVS with QuickClaw or with his aggregate ARR ticker). Verify
> directly on cnvs.dev / TrustMRR before using any figure.

---

## 5. Max Blade — Creator Dossier

### Identity & bio
- **Handle:** [@_MaxBlade](https://x.com/_MaxBlade). **Public name:** "Max Blade."
- **Likely real name:** **Max Hansen / Maximilian B. Hansen** (TikTok @maximilianbhansen; App Store dev "Max Hansen") — *Medium confidence, cross-platform correlation, not self-confirmed.*
- **Self-description (High, his words):** *"I'm literally a 30yr old dad bootstrapping a…"*; builds *"in my basement after my kids go to bed"*; has a **two-year-old** who "loves to watch me build."
- **Origin (High):** Went from *"zero experience coding in c++"* to shipping DeskHub firmware — self-taught, learn-by-shipping.
- **Presence:** X · YouTube [@MaxBladeTv](https://www.youtube.com/@MaxBladeTv) (`UChcJv_JCjQHXcgjlHpxDIcA`) · TikTok @maximilianbhansen · Instagram reels · newsletter *"The Build Log"* (maxblade.beehiiv.com).

### Project portfolio

| Product | What it actually is | Launch | Key numbers (sourced) | Conf. |
|---|---|---|---|---|
| **[[DeskHub]]** | LED-matrix desk device showing your GitHub contribution graph; OTA firmware; "habit teacher for devs" | PH ~Aug 18 2024 | *"10k+ rev & 4k+ Followers"* (his tweet, ~Oct 2024); "first drop sold out in 22 min / 3,300 followers" | High exist / Med numbers |
| **[[HuntCaster]]** | Customizable OBS live-stream overlay for Product Hunt launches; live stats every min | PH ~Sep 1 2024 | beta at 50% off | High exist |
| **[[Talk Macros]]** | **Food/calorie/protein logging** iOS/Mac/visionOS app (voice or text); barcode, recipes | 2025 | Pro Weekly $9.99 / Pro Annual $29.99; "passed $1k in month one" | High exist / Med $1k |
| **[[QuickClaw]]** | One-tap mobile **OpenClaw** agent ("deploy in <30s, no setup/telegram/API keys"); installable skills; **voice mode** | ~Feb 2026 | **>1,400 downloads** day-one; TrustMRR ~**$952/30d**; "~$7K MRR" (3rd-party, Low) | High exist / Low rev |
| **[[CNVS]]** | Native macOS multi-agent voice orchestrator (see §2–4) | 2026 | $99–169 one-time; traction unclear (§4) | High exist / Low rev |

> [!info] Portfolio narrative
> **Hardware hit → launch tooling → consumer AI apps → developer AI tooling.** The through-line into
> CNVS is **QuickClaw's voice mode** — *"speaking to your agent makes things 100x less annoying than
> typing commands"* — which is the direct lineage for CNVS's "command with your voice" thesis.

### Philosophy
Bootstrapped / no-VC; **build-in-public**; **family as the "why"** (literally "buy my family a house");
**emotionally candid** (*"Ps I'm starting to lose hope"* in the DeskHub launch plea); **AI/voice-maximalist**
("vibe coding," OpenClaw, Hermes agent); **ship-fast, iterate publicly**; **anti-subscription** pricing.

### Posting style
High cadence (near-daily YouTube + frequent X). Casual, emoji-forward (✨❤️👀🔥), lowercase, self-deprecating
("Did I cook?", "lol"), mixing launches with parenting and pop-culture asides. Formats: launch announcements
with media, milestone/retro threads, community patch notes ("DeskHub Homies…"), beta invites. Embedded in the
indie-hacker / Product Hunt / TrustMRR / "OpenClaw wrapper" scene.

---

## 6. YouTube — Per-Video Summaries & Themes

> [!failure] Transcripts could not be retrieved
> **`www.youtube.com` is hard-blocked by this environment's egress policy** (the gateway returns 403
> to `CONNECT www.youtube.com:443`). `yt-dlp` installed fine (v2026.06.09) but **every** channel/caption
> request failed at the proxy, and a third-party transcript service also 403'd. Per the proxy's own
> README ("do not route around a policy-blocked host"), I did **not** attempt to tunnel around it.
> **Result: zero transcripts.** The catalog below was reconstructed from **search-index titles only**.
> Full artifact: [[maxblade_videos.txt]].

### Channel
**Max Blade — [@MaxBladeTv](https://www.youtube.com/@MaxBladeTv)** (`UChcJv_JCjQHXcgjlHpxDIcA`). The
second handle in the brief (**@Maxx-Blade**) did **not** resolve to a distinct channel — all results map
to @MaxBladeTv.

### The flagship series — *"Vibe coding until I buy my family a house"*
A near-daily build-log vlog (~April–June 2026). Each **title embeds a running money figure** — and the
**metric label changes partway through**, which matters:

| Day | Video ID | Title metric |
|---|---|---|
| 9 | oWlz7hXSvRE | $30,024 ARR |
| 10 | uWcnJ39FNrI | $30,444 ARR |
| 12 | kV5eXIXhMHQ | $30,276 ARR |
| 13 | gL0dzeF4xZY | $30,276 ARR |
| 14 | keo0g_AIe3I | $29,712 ARR |
| 15 | UvXbQw365r0 | $29,811 ARR |
| 16 | sqHei0bl1Ng | $28,800 ARR |
| 17 | BSe-OvDjr3g | $28,896 ARR |
| 18 | 4tXlEqQbEZo | $28,668 ARR (+ GIVEAWAY) |
| 22 | KWTUMLvj3ts | $27,576 ARR |
| 24 | tFh5BuwN2ok | $24,048 ARR |
| 34 | Vgm0YCo1rd8 | $21,672 ARR |
| 35 | bKVWcS8RsCU | $21,672 ARR |
| 39 | Ea-CQ1PWxA8 | $21,636 ARR |
| 41 | igKjMaUHaUU | $20,154 ARR |
| 42 | e-uQEe_HRWo | $20,154 ARR |
| 45 | MzNA0EMUva0 | **Earned** $9,319 |
| 46 | iSy9MB15csw | **Earned** $9,826 |
| 47 | XmvJUs-FdK0 | **Earned** $13,075 |
| 48 | HSJuooZ_z5g | **Earned** $19,348 |
| 49 | O57Y3lg0rCc | **Earned** $20,686 |

Standalone: **LOh1amUeNbM** — *"DeskHub Unboxing and Review"* (2024-07-24).

### Themes analysis (from titles + corroborating posts; transcripts unavailable)
1. **A public revenue counter as the hook.** The series gamifies his ARR/earnings in every title.
2. **A telling metric switch.** Early episodes show **ARR ~$30k trending *down* to ~$20k** (Day 9→42);
   then ~Day 45 the label flips to **cumulative "Earned"** starting near $9k and climbing. These are
   **different metrics** — the early decline likely reflects real ARR churn/volatility; the later
   "Earned" is a fresh cumulative challenge counter. **Do not aggregate or trend-line across the
   switch** — it would be misleading.
3. **Family-as-mission framing** ("buy my family a house," kids watching him build).
4. **Hardware→AI pivot** visible across the catalog (DeskHub unboxing → vibe-coding AI tools).

> [!bug] Catalog gaps
> Days **1–8, 11, 19–21, 23, 25–33, 36–38, 40, 43–44, and 50+** weren't indexed/surfaced. No CNVS-specific
> launch/demo video was locatable. **View counts, durations, exact dates, and all transcripts are missing.**

---

## 7. X — Post Archive & Themes

> [!failure] X is fully walled
> WebFetch returned **403 on every host** (x.com, nitter.net, et al.). **No tweet was retrieved as full
> source text** — the archive is **search-snippet only**, often truncated mid-sentence. Full artifact with
> all 18 entries + per-item tags: [[maxblade_x_archive]].

**Captured:** ~18 distinct @_MaxBlade tweet IDs (16 with snippet text, 2 caption-less, 1 paraphrase-only),
spanning ~mid-2024 → ~June 2026. Highlights (all *snippet-only*):

- **DeskHub PH launch plea (~Aug 2024):** *"I am launching DeskHub on Product Hunt this Sunday… built in
  my basement after my kids go to bed… Ps I'm starting to lose hope ❤️"* — status/1824643158535254069.
- **DeskHub retro (~Oct 2024):** *"It gave me 10k+ rev & 4k+ Followers… Previously I had no zero
  experience coding in c+++"* — status/1849457005859152239.
- **QuickClaw launch (~Feb 2026):** *"The worlds first iOS app to deploy full open claw in under 30
  seconds… Over 1400 people have downloaded"* — status/2021175727375147201.
- **QuickClaw voice mode (~Feb/Mar 2026):** *"speaking to your agent makes things 100x less annoying than
  typing commands… faster… easier to give a detailed prompt"* — status/2025962977736736897.
- **Hermes agent (~Jun 2026):** *"what took me DAYS years ago is now just one discord message… hermes
  literally purchases a domain, handles ssl, and dns with a cloudflare token"* — status/2061971686711296510.
- **Strategy shift (2026):** *"In 2025 I built apps and hoped they went viral. In 2026 when I see something
  viral I will build apps around it."*

### Recurring X themes
Dad/bootstrapper identity · build-in-public vulnerability · hardware→AI pivot · OpenClaw / agent wrappers ·
**voice-controlled agents** · revenue/follower milestone flexing · the "house for my family" north star ·
model takes (e.g. GLM 5.2 vs Opus 4.8 — *paraphrase only, do not quote*).

> [!bug] X coverage gaps
> No full tweet text anywhere; truncated tails on the most valuable posts; **no timeline completeness**
> (only indexed/high-engagement posts surfaced — daily volume is unarchived); no engagement metrics;
> dates inferred from tweet-ID order; current follower count unreadable (profile 403'd).

---

## 8. Competitive Landscape

CNVS sits in the crowded 2026 **"multi-agent coding orchestrator"** category.

| Product | Shape | Pricing | vs CNVS |
|---|---|---|---|
| **Nyx** (getnyx.dev) | **Nearest twin.** Infinite-canvas macOS IDE; agents as **live PTY/TUI tiles**; Claude/Codex/Gemini/any CLI | **$29 one-time** | Cheaper, keyboard-driven, no voice/personas |
| **The Cog** (thecog.dev) | Agent teams as floating terminals; **31 MCP tools** for agent↔agent; 200+ models; scheduled prompts; **remote phone monitoring** (Cloudflare tunnel); open source | Free/OSS | Broader/cheaper; CNVS wins on voice + polish |
| **Cline Kanban** | CLI-agnostic; agents each in their own **git worktree**; kanban | OSS (Cline) | Isolation/kanban focus; no voice |
| **Maestro** (runmaestro.ai) | Fleet orchestrator; **Group Chat** (moderator routes to agents); mobile control via QR+tunnel; **Playbooks**/overnight runs | Desktop app | Breadth/automation; no voice-first |
| **Conductor** | Mac kanban dashboard of agent sessions; 7+ WYSIWYG editors | Mac app | Dashboard, not voice canvas |
| Claude Code / Codex app / Cursor | The **primitives CNVS wraps** (Marshall/Ada/Chase) | varies | Not head-to-head; CNVS is the meta-layer |

**CNVS's defensible wedge = voice-first control + named personas + native-Swift polish.** Infinite canvas
(shared with Nyx/Cog) and BYO-subscription (shared with most) are table stakes. It is **priced at the high
end** of indie one-time tools ($99–169 vs Nyx's $29), so it must win on the voice/personas/UX story, not price.

---

## 9. Implications for [[Jarvis]] (Desktop AI Orchestrator)

> [!tip] Read-through for your own build
> 1. **Voice is the only real moat in this category right now.** Five credible competitors already do
>    canvas + parallel agents + BYO-subscription. CNVS's *one* differentiator is voice, and even that is
>    thinly built (likely inherited from QuickClaw). If Jarvis is "a desktop AI orchestrator," a
>    **genuinely good voice loop** (low-latency, interruptible, context-aware) is the highest-leverage bet —
>    but only if it's better than a bolt-on. A mediocre voice layer buys nothing.
> 2. **Personas are cheap, effective branding.** Naming agents (Marshall/Chase/Ada) made CNVS instantly
>    memorable and demo-able. Low engineering cost, high marketing return. Worth copying the *idea*, not the names.
> 3. **BYO-subscription + one-time pricing is now the indie default.** "No monthly subscription, works with
>    your existing CLIs" is table stakes and a trust-builder vs token-reselling. Plan for it; don't try to
>    meter inference.
> 4. **Native vs Electron is a real positioning axis.** CNVS/Nyx lean on "native macOS/Swift = fast/low-memory."
>    If Jarvis is cross-platform/Electron, you concede that talking point — decide deliberately.
> 5. **The wrapper layer is commoditizing fast.** Wrapping Claude Code/Cursor/Codex CLIs is now a weekend's
>    work (Nyx, Cog, Cline, Maestro, CNVS all do it). Durable value is in **orchestration intelligence**
>    (routing, agent↔agent messaging à la The Cog's 31 MCP tools, scheduling/overnight runs à la Maestro,
>    git-worktree isolation à la Cline), **remote/mobile control**, and **voice** — not the terminal cards.
> 6. **Distribution > product, in this scene.** Max Blade's edge isn't CNVS's tech — it's a **daily
>    build-in-public engine** (YouTube revenue-counter series + emoji-forward X + newsletter + TrustMRR
>    social proof). If Jarvis is a solo/indie play, budget as much for the public build-log as for the code.
> 7. **Caution flag:** CNVS's verifiable traction is **near zero** despite strong marketing. Loud ≠ selling.
>    Don't over-index on his launch energy as proof the category converts.

---

## 10. Source List & Access Gaps

### Primary sources (live web, via WebSearch snippets unless noted)
- **CNVS:** https://cnvs.dev/ *(403 to direct fetch; via search snippets)*
- **X:** https://x.com/_MaxBlade *(profile + ~18 status URLs, all snippet-only; see [[maxblade_x_archive]])*
- **YouTube:** https://www.youtube.com/@MaxBladeTv *(channel `UChcJv_JCjQHXcgjlHpxDIcA`; titles only)*
- **DeskHub:** https://getdeskhub.com/ · https://www.producthunt.com/products/deskhub
- **Talk Macros:** https://apps.apple.com/us/app/talk-macros/id6749465739
- **QuickClaw:** https://quickclaw.app/ · App Store id6758868107 · https://trustmrr.com/startup/quick-claw
- **HuntCaster:** https://huntcaster.com/ · https://www.producthunt.com/posts/huntcaster
- **Listings:** https://indiemakerlist.com/p/max-blade/ · https://indiegoals.com/makers
- **Competitors:** getnyx.dev · thecog.dev · cline.bot/cli · runmaestro.ai
- **Newsletter:** https://maxblade.beehiiv.com/ *(403)*

### Raw artifacts saved to disk (in `research/cnvs-maxblade/`)
- [[maxblade_videos.txt]] — reconstructed YouTube catalog (22 videos w/ IDs)
- [[maxblade_x_archive]] — dated, tagged X snippet archive (18 posts) + gaps
- [[maxblade_dossier_notes]] — structured creator dossier notes
- [[cnvs_site_analysis]] — exhaustive CNVS breakdown w/ per-claim confidence
- [[ecosystem_listings]] — DeskHub/Talk Macros/QuickClaw/HuntCaster + competitor matrix
- `raw/ytdlp_*.log` — proof of the YouTube egress block

### What could NOT be retrieved, and why (be honest)
> [!danger] Access gaps
> 1. **All YouTube transcripts (0 retrieved).** `www.youtube.com` is **blocked by this environment's
>    egress policy** (gateway 403 on CONNECT). yt-dlp installed but every request failed at the proxy;
>    a third-party transcript site also 403'd. I did **not** route around the policy (per the proxy README).
>    → *Workstream A's transcription goal is unmet by hard infrastructure block, not lack of effort.*
> 2. **All full X post text.** Every X/Nitter host 403'd → archive is **snippet-only**, frequently truncated.
> 3. **The cnvs.dev page itself.** 403 to direct fetch → all CNVS detail is via search snippets, not page reads.
> 4. **Product Hunt / TrustMRR / App Store pages.** All 403 → traction & revenue numbers are unverified
>    and in places **self-contradictory** (CNVS $5/$2 vs $16,609 MRR; QuickClaw "$300k→$500k" sale price).
> 5. **The Wayback Machine** was unreachable from this environment (no archived-snapshot fallback worked).
> 6. **Real name, current follower counts, engagement metrics, exact dates** — all unconfirmed / inferred.
> 7. **Second YouTube handle @Maxx-Blade** — no distinct channel found; possibly defunct or never existed.
>
> **To close these gaps:** run the original yt-dlp/snscrape plan from an **unrestricted network** (the
> commands are ready in the brief and will work where YouTube/X egress is allowed), or fetch cnvs.dev,
> TrustMRR, and the X profile from a normal browser.

---

> [!note]- Provenance
> Compiled 2026-06-25 by a multi-agent research run: one agent for the X archive + creator dossier, one for
> the CNVS product + ecosystem + competitors, and the main thread for YouTube enumeration and synthesis.
> Confidence tags are deliberately conservative; where sources conflict, both readings are shown rather than
> resolved silently. Nothing here is fabricated — unverified items are labeled as such.
