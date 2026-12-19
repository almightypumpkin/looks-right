# What’s new in Looks Right

[Overview](README.md) · [Installation](INSTALL.md) · [Data Refresh Log](DATA_LOG.md) · [Suggest a correction](SUPPORT.md)

## 1.0.1 · 20 December 2026

[Stable release 1.0.1](https://github.com/almightypumpkin/looks-right/releases/tag/v1.0.1) promotes `1.0.1-beta.1` after live Gemini field checks (data snapshot remains `2026-12-19`).

- **Plain shopper language & zero raw internal tags (`SKILL.md`, `search-gate.md`, `order-cost.md`):** translates every status, table label, warning and coverage line into everyday wording in the shopper’s language (no raw `partial (depth)`, `verify first`, `opt-in`, `snippet screening`, `size listed`, `highly likely` or `boomerang` tags outside internal ledgers/JSON). Explains `DDP`/`DAP` in plain words on first use and avoids duplicating the coverage note at both top and bottom.
- **Strict search-depth pause (`SKILL.md`, `search-gate.md`):** when asking the one-time **Search depth & markets** question, stops and waits before running web searches, candidate tables or link-check blocks; removes paused or holiday-closed forwarders from the channel example.
- **Forwarder return reality & no premature DDP (`forwarding.md`, `order-cost.md`):** never ranks one forwarded store ahead of another on domestic “free return” inside the warehouse country (treats forwarded orders as high-return-friction unless cross-border returns are confirmed, prioritising verified garment measurements before paying); never labels a cross-border route `DDP` before checking the destination country.
- **Honest local brand-sizing checks (`fitting-protocol.md`):** states upfront when an exact model is not found locally and warns that other models in the same brand/fit can still vary by 2–4 cm.

## 1.0.0 · 19 December 2026

[Initial public release](https://github.com/almightypumpkin/looks-right/releases/tag/v1.0.0) of **Looks Right** under **Apache-2.0**, built for agentic coding/workspace tools (`npx skills add`, Claude Code, Codex, Antigravity, Gemini CLI, Hermes, ChatGPT Skills) as well as regular web/mobile chat apps (Gemini Apps, Gems, Custom GPTs, Claude/ChatGPT Projects).

- **Fast, token-efficient core:** compact `SKILL.md` (< 8 KB) with lazy per-turn reference loading, English-first internal guides with automatic replies in the shopper’s language and script, and 1-turn interactive / shorthand clarifying choices.
- **Fit, fabric, construction & styling:** garment and body measurement comparisons, step-by-step favourite-garment measuring, proportion and colour-optics principles, tailoring alteration limits, 18 material categories (outerwear, leather, knitwear, suiting, activewear, footwear construction and care, handbags and kids technical gear) and shopper-led aesthetics.
- **Wardrobe & try-on:** uncaptioned wardrobe photo cataloguing, audits, outfit combinations, wear-cost value estimates, direct virtual try-on from store screenshots and consistent multi-look comparison boards.
- **Multi-market retail, delivery & forwarding (data snapshot `2026-12-19`):** European physical retail chains (48 markets) and online storefronts (49 markets, 281 sellers, 4,228 routes), deep regional guides for Ukraine (`UA`), Serbia and the Adriatic (`RS`, `BA`, `HR`, `ME`), 25 destination forwarding guides, and audience-tagged global leads (`US`, `JP`, `CA`, `CN`).
- **Gemini & regular-chat edition:** 10 flat pure-Markdown files (`SKILL.md` + `01`–`09`, `SKILL.md` body under 8,000 characters), two-step “boomerang” card verification for search-only chats, and permanent rolling download links (`looks-right.zip` and `looks-right-gemini.zip`) updated cleanly on data refreshes without breaking versioned `v1.0.0` archives.
- **Built-in safety & data-freshness guardrails:** automated monthly freshness & URL drift auditing (`data-freshness.yml`), deterministic prompt-injection and invisible-Unicode lint/CI gates, and strict no-checkout / no-private-data-bundled rules.

[Suggest a correction](SUPPORT.md)
