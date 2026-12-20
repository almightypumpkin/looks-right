<p><img src="site/assets/mark.svg" width="48" height="48" alt="Looks Right" /></p>

# Looks Right

**Find clothes you’ll actually wear.**

[Deutsch](docs/i18n/README.de.md) · **English** · [Español](docs/i18n/README.es.md) · [Français](docs/i18n/README.fr.md) · [Italiano](docs/i18n/README.it.md) · [Polski](docs/i18n/README.pl.md) · [Srpski](docs/i18n/README.sr.md) · [Русский](docs/i18n/README.ru.md) · [Українська](docs/i18n/README.uk.md)

Looks Right is an AI skill for choosing clothes and shoes. Start with a garment that fits you well, photos of clothes from your wardrobe or a few product links. Get a size recommendation, an outfit you can put together today or a comparison of what you’d pay to have each option delivered.

[Website](https://looks-right.github.io/) · [Installation](INSTALL.md) · [What’s new in 1.0.1](https://github.com/almightypumpkin/looks-right/releases/tag/v1.0.1) · [Technical details](#technical-details) · [License](LICENSE) · [Security](SECURITY.md)

## Get started

| Where you use it | Download or install | Permanent latest link |
|---|---|---|
| **CLI / Agent tools** (`skills.sh`, Codex, Cursor, Antigravity, Gemini CLI, Claude Code) | `npx skills add almightypumpkin/looks-right` · or [Standard ZIP](https://github.com/almightypumpkin/looks-right/releases/download/v1.0.1/looks-right-v1.0.1.zip) | [looks-right.zip](https://github.com/almightypumpkin/looks-right/releases/latest/download/looks-right.zip) |
| **Claude Code Marketplace** | `/plugin marketplace add almightypumpkin/looks-right` → `/plugin install looks-right@looks-right` | Auto-syncs from `main` |
| **Gemini (web/phone) & regular chats** (Gems, Custom GPTs, Claude/ChatGPT Projects) | [Looks Right 1.0.1 for Gemini & Chats](https://github.com/almightypumpkin/looks-right/releases/download/v1.0.1/looks-right-gemini-v1.0.1.zip) | [looks-right-gemini.zip](https://github.com/almightypumpkin/looks-right/releases/latest/download/looks-right-gemini.zip) |
| **ChatGPT Skills & Claude web** | [Looks Right 1.0.1](https://github.com/almightypumpkin/looks-right/releases/download/v1.0.1/looks-right-v1.0.1.zip) | [looks-right.zip](https://github.com/almightypumpkin/looks-right/releases/latest/download/looks-right.zip) |

Follow the [setup guide for your app](INSTALL.md). Open the skill and ask a question in your own language. If you’re unsure where to start, say **“Use Looks Right to help me choose clothes and shoes — show me where we can start.”** *(Permanent links and `main` always stay on the latest **Stable** release; numbered **Beta pre-releases** live on the [Releases page](https://github.com/almightypumpkin/looks-right/releases).)*

> **Spotted a changed store, missing market or rough edge?** [Open an issue](https://github.com/almightypumpkin/looks-right/issues/new/choose) (fictional examples only) — real-world tests directly shape the next release.

## What can I do with it?

### Find a fit you already like

> I like the width of my blue shirt and the length of my white one. Help me measure them, then check these two size charts.

Measure a garment one step at a time, or start with body measurements. Looks Right checks how the seller measured the item, compares the dimensions you care about and points out where the cut might feel different.

### Decide whether a piece is worth the price

> Both sweaters say “wool blend”. I’ll wear one under a coat on my commute. Which would you pick?

Share a label or product page. Compare the fibre mix, knit, construction and care requirements against how you’ll use the piece. See what the regular price buys you, what a discount changes and what you still need to feel or inspect in person.

### Make more use of your wardrobe

> I’ll send photos in two batches. Once I’m done, put together three office outfits using only what I own.

Organise pieces by category, spot duplicates and build outfits for a specific occasion or trip. Ask which gaps matter, whether a simple alteration would help, or how often you’d need to wear a purchase to justify its cost.

### Find a shop or plan a fitting trip

> I have an hour near the station in Vienna. Where can I try on these shoes in EU 42?

Choose how far to search and where to shop. A quick search can stay local. A broader one can include domestic delivery and imports. Check the exact size and colour, distinguish collection from in-store stock and see which stops still need confirmation.

### Compare the full cost of an order

> Is this jacket cheaper in Japan once it reaches Berlin? What happens if I need to send it back?

Match the same item across sellers, compare direct shipping with parcel forwarding and see how delivery fees, taxes and possible return costs affect the choice. For several items, compare a single order with splitting the basket across shops.

## What a recommendation looks like

Suppose you want a white T-shirt at least **240 g/m²**, **56 cm** across the chest when laid flat and **72 cm** long. You allow **1 cm** either way on each measurement. These examples use fictional products measured the same way.

| Option | Width × length | Fabric weight | Recommendation |
|---|---|---|---|
| A · M | 56 × 72 cm | 250 g/m² | **Meets all three requirements.** Try this one first. |
| B · L | 57 × 73 cm | Unlisted | Both measurements work. Ask the seller for the fabric weight. |
| C · M | 56 × 74 cm | 260 g/m² | The length exceeds your upper limit by 1 cm. Consider it if you like a longer hem. |

You can ask for exact matches only. Otherwise, useful alternatives stay visible with the reason each fell short.

## Technical details

<details>
<summary><strong>What’s inside the skill</strong></summary>

The [release](https://github.com/almightypumpkin/looks-right/releases/tag/v1.0.1) ships two packages built from the same source (plus permanent `looks-right.zip` and `looks-right-gemini.zip` aliases). **looks-right-v1.0.1.zip** contains the full skill (`looks-right/SKILL.md`, Markdown guides, 9 CSV tables and browser recipes) for agent apps. **looks-right-gemini-v1.0.1.zip** is a faster 10-file pure-Markdown package (`SKILL.md` at ZIP root, body under 8,000 characters routing directly to `01-fit-and-materials.md` … `09-forwarding-east-caucasus.md`, no CSVs or browser DOM recipes) built for Gemini Apps and regular chat assistants (Gems, Custom GPTs, Claude/ChatGPT Projects, Perplexity Spaces, Mistral Le Chat, Open WebUI). No separate calculator or local Python installation is required.

You can ask questions in your preferred language. The host app determines whether the assistant can open links, inspect photos, run calculations or save records (see [connectors & settings in INSTALL.md](INSTALL.md#connect-files-web-search-and-memory-optional)).

[Verify the ZIP with SHA-256](https://github.com/almightypumpkin/looks-right/releases/download/v1.0.1/SHA256SUMS.txt) · [Version history](CHANGELOG.md) · [Data refresh log](DATA_LOG.md)

</details>

<details>
<summary><strong>Where the shopping information comes from</strong></summary>

Version 1.0.1 includes a partial index of physical retail chains across 48 European markets and online storefronts across 49, plus selected online sellers and brands in the US, Japan, Canada and China. The Gemini & regular-chat package keeps all core guides, forwarding rules, regional tables, European physical chains and full European/UK online delivery terms (`07-europe-online.md`), omitting only street-level European branch tables so the assistant verifies exact addresses live on official locators. Coverage varies by market. The indexes help locate shops and products. They cannot confirm today’s price or stock.

For a live search, Looks Right checks official pages for the requested market, product, colour and size. An item number or barcode helps distinguish the same product from a similar one. A size shown in a menu, an item available for delivery and a pair on a specific shelf are different claims. If a page is inaccessible, the result says what remains unknown.

</details>

<details>
<summary><strong>How search scope, prices and privacy work</strong></summary>

- Choose Quick, Thorough or Maximum coverage independently of geography. Second-hand, resale marketplaces and outlet searches are opt-in. The language you use never sets your shopping country.
- A delivery comparison separates the seller’s quote, totals calculated from confirmed charges and estimates. Unknown fees remain open. Return costs are shown separately.
- Keep measurements and purchase records outside the installation. Saving a profile depends on your permission and the host app. You can ask for a reusable summary to keep yourself.
- Ask for a fresh price or restock check when you need one. The skill does not monitor shops in the background, place orders or pay for purchases.

</details>

[Report a problem](SUPPORT.md) · [Suggest a correction](CONTRIBUTING.md) · [License (Apache-2.0)](LICENSE) · [Notice & non-affiliation](NOTICE) · [Security](SECURITY.md)

*Independent informational skill licensed under [Apache-2.0](LICENSE) (see [NOTICE](NOTICE)). Not affiliated with or endorsed by any listed brand, retailer, mall or carrier; verify live prices, sizing, taxes and return terms on official seller pages.*
