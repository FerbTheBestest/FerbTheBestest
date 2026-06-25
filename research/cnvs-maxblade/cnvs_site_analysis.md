# CNVS — Exhaustive Product Breakdown

**Product:** CNVS (pronounced "Canvas")
**Website:** https://cnvs.dev (direct WebFetch returns HTTP 403 bot protection; everything below reconstructed from Google-indexed search snippets of the live site + third-party sources)
**Maker:** "Max Blade" (@_MaxBlade on X). Real name appears to be **Max Hansen** (listed as developer of his "Talk Macros" App Store app — Medium confidence on the name link).
**Category:** Native macOS app for orchestrating multiple AI coding agents in parallel, controlled by voice.

> NOTE ON METHOD: cnvs.dev, getdeskhub.com, producthunt.com, trustmrr.com, and x.com all returned HTTP 403 to WebFetch. All "VERIFIED" claims below come from Google search result snippets that quote the live cnvs.dev page text or third-party pages. Confidence reflects how directly the snippet quoted the source.

---

## 1. Tagline & Thesis

- **Tagline (VERIFIED — High):** "Command an army of agents with your voice."
  - Source: search title/snippet of https://cnvs.dev/ ("CNVS — Command an army of agents with your voice").
- **Core one-liner (VERIFIED — High):** "CNVS runs Claude, Cursor, and Codex in parallel on one canvas: you direct, they build, you ship." (paraphrased consistently across multiple snippets of the homepage). Variant seen: "...on one canvas where you direct, they build, you ship, with no bottlenecks."
  - Source: https://cnvs.dev/ (search snippets).
- **Thesis — human attention / context window is the bottleneck (REPORTED-BUT-PARTIALLY-VERIFIED — Medium):** The "no bottlenecks" framing appears in the homepage copy, and the surrounding 2026 discourse (OpenAI: "human attention is the bottleneck") matches the prior. I could NOT pull a verbatim sentence from cnvs.dev stating "your context window is the bottleneck." Treat the exact thesis wording as REPORTED-BUT-UNVERIFIED; the "no bottlenecks" positioning is VERIFIED.
  - Sources: https://cnvs.dev/ ; corroborating theme: https://the-decoder.com/openai-says-human-attention-is-the-bottleneck-so-it-built-a-system-to-let-agents-manage-themselves/

---

## 2. Features

| Feature | Status | Confidence | Source |
|---|---|---|---|
| Run **multiple agents in parallel** on one canvas | VERIFIED | High | cnvs.dev snippets ("runs Claude, Cursor, and Codex in parallel on one canvas") |
| **Agentic voice control** ("command an army of agents with your voice") | VERIFIED | High | cnvs.dev tagline |
| Voice powered by **GPT Realtime / GPT Realtime 2** | REPORTED-BUT-UNVERIFIED | Low | Not confirmed in any cnvs.dev snippet. Only confirmed that the broader product family (QuickClaw) uses voice mode w/ realtime APIs. See note below. |
| **Named agent personas** displayed in live terminal cards | VERIFIED | High | cnvs.dev snippet describing personas in terminal-like interface |
| Persona **Marshall = Claude Code** | VERIFIED | Medium-High | cnvs.dev snippet ("Marshall (Claude Code)") |
| Persona **Chase = Cursor** | VERIFIED | Medium-High | cnvs.dev snippet ("Chase (Cursor)") |
| Persona **Ada = Codex** | VERIFIED | Medium-High | cnvs.dev snippet ("Ada (Codex)") |
| Personas shown doing live work (reading code, updating files, running tests, executing commands) | VERIFIED | Medium | cnvs.dev snippet |
| **Localhost / preview pane** (e.g. localhost:3000) | VERIFIED | Medium | cnvs.dev snippet references "localhost:3000" / local dev preview |
| **Themes** (multiple) | VERIFIED | High | cnvs.dev pricing snippet: "every agent, voice, all themes" |
| **Remote canvases on a VPS** to ship to production | REPORTED-BUT-UNVERIFIED | Low | Could not confirm a "remote canvas/VPS" feature in any cnvs.dev snippet. "you ship" is in the copy but no VPS/remote wording surfaced. |
| **"Works with your existing subscriptions"** (PTY-wrapped agent CLIs) | VERIFIED | Medium-High | cnvs.dev snippet: "works with your existing AI subscriptions, no monthly subscription." PTY-wrapping is implied (it drives the real Claude Code / Cursor / Codex CLIs) but not stated verbatim. |

### Persona details (VERIFIED — Medium)
The homepage shows three named personas, each mapped to a real CLI agent, rendered as live terminal cards:
- **Marshall → Claude Code**
- **Chase → Cursor**
- **Ada → Codex**
Snippets describe them performing tasks (reading code, updating files, running tests, executing commands) with live status. Note: a 4th agent (Gemini) was in my priors but did NOT surface in any persona snippet — treat Gemini support as UNVERIFIED for CNVS.

Source: https://cnvs.dev/ (search snippets).

---

## 3. Tech Stack (each item tagged)

| Claim | Confidence | Source |
|---|---|---|
| **Native macOS app** | VERIFIED — High | Multiple cnvs.dev snippets: "native macOS, built in Swift" |
| **Built in Swift** | VERIFIED — High | cnvs.dev snippets ("built in Swift") |
| **Low memory / "insanely performant"** | REPORTED-BUT-UNVERIFIED — Low | Performance claim is in my priors; no cnvs.dev snippet surfaced the exact "insanely performant"/low-memory wording. Native-Swift positioning is consistent with it. |
| **Wraps Claude Code CLI** (persona Marshall) | VERIFIED — High | cnvs.dev |
| **Wraps Cursor CLI** (persona Chase) | VERIFIED — High | cnvs.dev |
| **Wraps Codex CLI** (persona Ada) | VERIFIED — High | cnvs.dev |
| **Wraps Gemini CLI** | UNVERIFIED — Low | Not seen in any CNVS snippet (competitor Nyx/Cog support Gemini; CNVS unconfirmed) |
| **PTY-wrapped agent CLIs** | REPORTED — Medium | Architecturally implied (drives real CLIs, "works with existing subscriptions"); not stated verbatim. Direct competitors (Nyx) explicitly describe "live PTY/TUI tiles." |
| **Voice = GPT Realtime 2** | REPORTED-BUT-UNVERIFIED — Low | Plausible given the maker uses OpenAI realtime voice in QuickClaw, but NOT confirmed for CNVS in any source. GPT-Realtime-2 is a real OpenAI model (developers.openai.com/api/docs/models/gpt-realtime-2). |

**Bottom line on stack:** VERIFIED = native macOS + Swift + wraps Claude Code/Cursor/Codex + works with existing subscriptions + themes + voice control exists. UNVERIFIED = the specific voice model (GPT Realtime 2), Gemini support, low-memory claim, and the VPS/remote-canvas feature.

---

## 4. Pricing (VERIFIED — Medium-High)

One-time payment, no subscription. Tiered by license number (early-buyer pricing that steps up as licenses sell):

| Tier | Price (one-time) | License numbers |
|---|---|---|
| Founder / earliest | **$99** | first batch (license #1–5) |
| Mid | **$129** | licenses #6–50 |
| Later | **$169** | licenses #51–150 |

**What's included (all tiers, VERIFIED — High):** "every agent, voice, all themes, all 1.x updates forever," and it "works with your existing AI subscriptions, no monthly subscription."

- Sources: https://cnvs.dev/ (pricing snippets); price tiers surfaced via search snippet quoting the pricing page ("$99 for the first founder license, $129 for licenses #6–50, $169 for licenses #51–150").
- Confidence note: the $99 tier and inclusions are High confidence (quoted repeatedly). The exact $129/$169 band boundaries are Medium (single strong snippet).

---

## 5. Launch Timeline & Traction

- **Status:** Very early / recently launched as of mid-2026. Beta links posted on X (e.g. "If you would like to try the beta it is here").
  - Source: https://x.com/_MaxBlade/status/2042668898915356806
- **TrustMRR listing (VERIFIED — Medium):** CNVS appears on TrustMRR (Stripe-verified) at roughly **$5 total revenue / $2 MRR** — i.e. brand-new, essentially pre-traction at time of indexing.
  - Source: TrustMRR (via search snippet; trustmrr.com itself 403'd to WebFetch).
- **Product Hunt:** No confirmed CNVS Product Hunt launch found (search hits for "CNVS" on PH were unrelated products — a lean-canvas tool "CNVS 2.0" and Cineverse stock ticker CNVS). Treat a CNVS-by-Max-Blade PH launch as UNVERIFIED.
- **X / marketing:** Max Blade actively markets on X (@_MaxBlade, ~4k+ followers built originally via DeskHub). General positioning in his 2026 posts: "In 2025 I built apps and hoped they went viral. In 2026 when I see something viral I will build apps around it."
  - Source: https://x.com/_MaxBlade/status/2006062075106185397

---

## 6. Exact marketing wording captured (quote bank)

- "Command an army of agents with your voice." — homepage title.
- "Runs Claude, Cursor, and Codex in parallel on one canvas: you direct, they build, you ship." — homepage.
- "...with no bottlenecks." — homepage variant.
- "Every agent, voice, all themes, all 1.x updates forever." — pricing.
- "Works with your existing AI subscriptions, no monthly subscription." — pricing.
- Personas: "Marshall (Claude Code)", "Chase (Cursor)", "Ada (Codex)."

All from https://cnvs.dev/ search-index snippets (page itself returns 403 to automated fetch).

---

## Confidence summary
- **High confidence / VERIFIED:** tagline; parallel Claude+Cursor+Codex on one canvas; voice control; named personas Marshall/Chase/Ada and their CLI mappings; native macOS + Swift; themes; "works with existing subscriptions, no monthly sub"; one-time $99 founder price + inclusions.
- **Medium:** $129/$169 tier boundaries; localhost preview pane; PTY-wrapping; TrustMRR ~$5/$2.
- **Low / UNVERIFIED:** GPT Realtime 2 as the voice engine; Gemini CLI support; VPS/remote-canvas feature; "insanely performant"/low-memory claim; any Product Hunt launch; exact context-window thesis wording.
