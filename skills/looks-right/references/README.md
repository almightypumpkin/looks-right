# Looks Right (version 1.0.2-beta.3)
Start at `SKILL.md`. Load only the references needed for the current request. The core guides are [capsule.md](capsule.md), [colour.md](colour.md) and [buy-or-return.md](buy-or-return.md). Everything about shops, sizes, prices and delivery starts at [shopping-rules.md](shopping-rules.md). See `CHANGELOG.md` for changes. Public Stable releases use `major.minor.patch` (starting with `1.0.0`); Beta pre-releases use `major.minor.patch-beta.N`.
- Choose the market in [markets.md](markets.md) before using local data. Use [materials.md](materials.md) and [fabric guide](fabric-rules.md) for 18 categories, [brand candidates](brand-anchors.md) for discovery and [benchmarks](trusted-sources-memory.md) for dated UK/EU budgets and quality checks. Use resale only by request.
- Start with `markets.md` for shopping geography and `rs-terms.md` for Serbian discounts and returns. See `novi-sad.md` for a visit to Novi Sad and `belfast.md` for Belfast and NI delivery. The three legacy CSV schemas below describe the Serbian snapshot and Belgrade area only. A foreign site named there retains its original scope.
- For local searches and shop messages use `adriatic-search.md` for Bosnia and Herzegovina, Croatia and Montenegro, `serbian-search.md` for Serbia, and [ukraine-search.md](ukraine-search.md) for Ukraine (domestic retail, Ukrainian search keywords, 14-day returns and `> 150 EUR` import math).
- For European chains, domestic shipping, taxes and duties, use `europe.md`. Search `europe-chains.csv` for markets, `europe-cities.csv` for a named locality or `europe-online.csv` for brand shops, seller terms, destinations and selected labels in multi-brand catalogues. Match the exact keys to `europe-sources.csv`. All four files are at the kit root. For an unfamiliar seller spelling look up just the relevant line in [seller-names.md](seller-names.md).
- For US, JP, CA, CN and selected export markets use [online-markets.md](online-markets.md). Search `online-leads.csv` (shopping leads, including US chain order) and `online-evidence.csv` (dated pages and their limits) at the kit root. These indexes are for online discovery only.
- Owner access, personal records, corrections, export, deletion and guest use are covered in `private-records.md`. No profile data or storage service is bundled. Portable memory and opt-in reuse require the owner’s chosen file or a compatible personal project.
- For delivery, returns and mixed orders see [order-cost.md](order-cost.md) and [order-evidence.md](order-evidence.md).
- For a specific branch, pickup or size coverage see [branch-stock.md](branch-stock.md).
- For a second address, a risky delivery method or a parcel beyond the EU, use [forwarding.md](forwarding.md), check the exact [storefront conditions](forwarding-sellers.md) and open only the country needed. A merchant warning leaves the option visible for an informed choice.
  - For Armenia check [pickup and eligibility](forwarding-am.md) and [personal imports, clearance and other services](forwarding-am-import.md).
  - For Amanati, Boxette, Linex and Starling, see [additional routes from Greece to Georgia](forwarding-ge-gr.md).
  - Destination files by two-letter code
    - [AD](forwarding-ad.md) · [AL](forwarding-al.md) · [AM](forwarding-am.md) · [AZ](forwarding-az.md) · [BA](forwarding-ba.md) · [BY](forwarding-by.md) · [CH](forwarding-ch.md)
    - [GB](forwarding-gb.md) · [GE](forwarding-ge.md) · [IS](forwarding-is.md) · [LI](forwarding-li.md) · [MC](forwarding-mc.md) · [MD](forwarding-md.md) · [ME](forwarding-me.md)
    - [MK](forwarding-mk.md) · [NO](forwarding-no.md) · [RS](forwarding-rs.md) · [SM](forwarding-sm.md) · [TR](forwarding-tr.md) · [UA](forwarding-ua.md) · [VA](forwarding-va.md)
- For favourites, restocks and manual price checks see [watchlist.md](watchlist.md).
- For a bare invocation use [Guided start](continuity.md#guided-start). When the task changes see just the relevant [continuity rule](continuity.md#when-the-task-changes). For an owned outfit file in `looks-v1` format go straight to [outfit-photos.md](outfit-photos.md).
- For wardrobe choices, batches of photos, a full review or a purchase record read [wardrobe-catalogue.md](wardrobe-catalogue.md). For selected original images, a private sheet or optional virtual try-on read [outfit-photos.md](outfit-photos.md).
- For added outfits, wardrobe overlap, alterations and cost per wear see [wardrobe-value.md](wardrobe-value.md).
- For outfits, replacement items and combined prices see [lookbook.md](lookbook.md).
- For a fixed item at multiple sellers, use [same-item.md](same-item.md) to check manufacturer codes, variant barcodes, size availability and delivered totals separately.
- Decisions: `purchase-decision.md`, `materials.md` (composition, trade-offs, regular-price value and wear notes) with 18 rows in `materials-durable.md`, `materials-tops.md`, `materials-winter.md` and `materials-active.md`, `serbian-sale-calendar.md` (RS only), `iterative-fitting.md` (private decision history, changed briefs, photo and measurement checks), `fitting-protocol.md`, `garment-measurements.md` (online dimensions, collar sizing, petite/curvy proportions); [Sizing](fit-profile-template.md) covers missing sizes, choosing and measuring a well-fitting garment, guided body measurements, consent and portable private profiles.
- Use [search-gate.md](search-gate.md) globally. Use `store-priorities.md` and `catalog-audit.md` for RS only. Apply `catalog-cookbook.md` and `browser-recipes.md` only to a matched seller, market and control.
- Belgrade only — `mall-routes.md`, `stylist-leads.md` by category, opt-in `second-hand-central.md` and `local-designers.md`.
- [European fit guide](europe-fit.md) maps women’s jeans and trouser fit problems to specific European brand cuts, checks and limits.
- Women’s jeans and trousers in [Germany](bottoms-de.md), [the UK](bottoms-gb.md) and [Serbia](bottoms-rs.md). Consult a matching dated guide only for a missing cut or a listed model. Verify the exact variant locally.
- [US women’s jeans](us-jeans.md) and [US women’s pants](us-pants.md) give dated product-level garment measurements and sourcing leads. Reopen each relevant page for current offers.
- [Fit signals](fit-signals.md) links everyday fit complaints to a targeted try-on check, a choice of cut and the original technical guide.
- [Wardrobe and fit checks](stylist-methods.md) work across markets. Confirm store and product facts independently.
- For Belgrade repairs see [local services](public-source-leads.md).
- [Portable calculations](calculations.md) use the available arithmetic or code environment. No second download or local folder is required. For a portable wardrobe use [wardrobe-catalogue.md](wardrobe-catalogue.md).
- `shopping-stores-runtime.csv`: merged routing index, with host, district, evidence, and opt-in scope where known. The store index gives stable catalog or locator entry points. Starter taxonomy (`men`, `women`, `both`, `unknown`; `men/unisex` for a label with men's and unisex pieces; `kids` added, separated by `;`, where a children's department was observed — `both` alone says nothing about children), candidate sites or locators. `post_count` is an empty legacy field. Never use mention counts as a score. A catalog status is an observation from the guide or locator, not a real-time check. `evidence_available` lists observed kinds of data when documented (e.g. `garment_measurements`), not a guarantee for every SKU; blank means not assessed, not unavailable. `last_checked` is the observation date, with method/scope in `source_basis`, not a branch stock timestamp. `unknown` is not an exclusion; `import_only`, `designer` and `second_hand` are opt-in lanes. In `malls_or_districts`, sourced locations and `location_sources` are paired in order, separated by `; `. `none in Belgrade` (optionally `(online only)` or `(multibrand only)`) means an official locator or store page confirmed no own physical shop in Belgrade on `last_checked`. This is a partial list, not an exhaustive mall filter or stock evidence. A blank location is unverified. A country selector, delivery page or company contact address alone cannot establish physical-store presence or absence. An unsourced legacy geography entry is a lead only. Confirm the stop through the current tenant directory or retailer locator. For Boggi Milano and Garinello see the [Galerija guide](https://www.galerijabelgrade.com/sr/editorial/summer-shopping-guide-at-galerija). Codes are explained in [Codes in the bundled CSVs](#codes-in-the-bundled-csvs).
- `brand-retailer-map.csv`: one dated lead per brand/channel pair. Join `store_key` to `shopping-stores-runtime.csv` → `store` only for `channel_type=retail`; for example N Sport joins N Sport / N Fashion. `branch`, `distributor` and `lead` are separate channels and do not join. A verified branch locator proves a location, not inventory; a lead with no source URL needs independent verification. `relationship` codes are ranked in [Codes in the bundled CSVs](#codes-in-the-bundled-csvs).

`women` means a working women-focused label; do not infer global exclusivity. `both` is an assortment label, not confirmation of stock in Belgrade. This distinction is especially important for COS, Uniqlo and foreign links. Bundled CSVs are UTF-8 (read with `utf-8-sig` to handle files with or without BOM cleanly). No personal measurements or full source transcripts are in the portable kit.

## Dated store observations
The optional `retail-observations.csv` in the kit root joins via `store_key` → `shopping-stores-runtime.csv` → `store`. Narrow dated observations only: merchant return policy by channel/method (Zara, Reserved, H&M, PS Fashion, Pull&Bear and others), category-size labels (Roberto Baressi and Tudors), size charts (garment collar or body neck per size), store-widget behaviour, promotion mechanics, assortment scope and access behaviour. `checked_at` is UTC retrieval time, not date of publication, offer start or stock. Read `scope`, `source_url` and `method`; confirm current retailer terms and applicable law separately. Category labels do not establish collar measurements, online orderability, stock, or store-wide range. If a record is absent, evidence is unknown, not negative. No links between scope and store identity based only on a similar size or product description.

## Codes in the bundled CSVs
All codes are dated working labels from the last observation, never live stock or an exclusion.

**`shopping-stores-runtime.csv`**
- `entity_type`: `chain` (international chain with its own stores), `retailer` (multibrand seller), `brand` (monobrand store or brand site), `boutique` (independent shop or designer studio), `vintage` (second-hand or vintage shop), `unknown`.
- `route_scope`: `regular` (default lane); `import_only`, `designer`, `second_hand` (opt-in lanes); `unknown`.
- `web_catalog_reliability`, how the online catalog behaved:
  - `direct_rs_catalog`: Serbian catalog with RSD prices that can be browsed directly.
  - `try_current_env`: access differed between environments; try the official RS entry in the current one before calling it blocked.
  - `browser_render_needed`: content appears only after ordinary browser rendering.
  - `locator_only`: store finder, tenant page or address only; no browsable catalog seen.
  - `shared_catalog`: one online catalog for several shops; not branch stock.
  - `showcase_only`: selected items with prices, no full catalog.
  - `social_only`: Instagram or other social pages only.
  - `foreign_only`: only a foreign storefront; import lane.
  - `unverified`: not checked in this kit.
- `evidence_available`, kinds of data seen on the site (blank means not assessed):
  - Price and material: `rsd_price`, `composition`.
  - Garment sizes and charts: `garment_measurements` (per-size garment table or dimensions), `one_size_garment_measurement` (a dimension for one named size only), `body_neck_chart` (body chart with a neck value per letter size; level 2 in `garment-measurements.md`), `numeric_shirt_sizes` (collar-numbered shirt sizes), `letter_sizes_no_chart`.
  - Footwear sizing: `insole_length_cm`, `half_sizes_and_width_labels`.
  - Stock and branches: `store_widget` (branch availability per size), `outlet_branches_in_widget`, `store_finder`, `variation_stock` (stock per size in page data), `online_variant_status` (sizes or variants offered in the online product form; not stock).
  - Filters and promotions: `colour_facets`, `basket_discount` (discount applied only in the basket), `multi_buy_basket_discount` (discount depends on how many items are in the basket).

**`brand-retailer-map.csv`**
- `relationship`, strongest first:
  - `verified_exact_product`: an exact product of the brand on the seller's Serbian site on `evidence_date`.
  - `verified_brand_category`: a brand facet or category on the seller's site.
  - `verified_branch_locator`: a brand branch on an official locator; proves location, not stock.
  - `branch_listed_in_retailer_widget`: the branch is named in a seller's store widget.
  - `reported_catalog`: brand presence reported with the seller's home page as the source; confirm with a facet or product.
  - Leads only: `distributor_listing` (the distributor lists the brand), `distributor_lead`, `aggregator_lead` (third-party listing).
- `channel_type`: `retail` (joins `store_key`), `branch`, `distributor`, `lead`.

**`retail-observations.csv`** `kind`: `returns`, `return_restriction`, `size_labels`, `size_chart`, `stock_widget`, `promo_mechanics`, `assortment_scope`, `currency`, `access`.
