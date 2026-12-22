# Which market and place apply?

No country is preselected. Match the current brief before reading a row. Keep local files closed for other destinations unless the shopper explicitly needs that origin or visit. A seller, forwarder name, time stamp, language or example never selects a destination. When a destination changes, recompute availability, costs and returns. Keep other countries out of the answer unless needed for the requested comparison. Site language is a search aid. Confirm currency without opening checkout, shipping region, actual dispatch and return address independently. Keep original units and measurement points. Convert inches at 2.54 cm per inch without gaining precision. Apply event dates, holidays and deadlines to the published time zone on the actual date.

| Market | Storefront | City or scope | Next section |
|---|---|---|---|
| DE | Germany / Deutschland, EUR, metric, Europe/Berlin | Online or an explicit visit in Germany | Use [europe.md](europe.md). For online filter `europe-online.csv` by market DE and requested seller or brand. Check `europe-sources.csv` by exact source key. For visits filter `europe-cities.csv` by DE and exact town, then verify the named branch. Check actual dispatch separately. |
| RS | Serbia, usually Serbian, RSD, metric, Europe/Belgrade | Online or any Serbian town | RS catalog below. Confirm currency, dispatch, payment, delivery and returns for the actual seller. |
| RS | RS | Beograd / Београд / Belgrade | Belgrade only below |
| RS | RS | Novi Sad / Нови Сад | RS catalog, then `novi-sad.md` for city stops. Verify the current official listing. |
| BA | Bosna i Hercegovina / BiH, KM (BAM), metric, Europe/Sarajevo | Sarajevo, Banja Luka / Бања Лука, Mostar, Tuzla or any BA destination | Use BA in `adriatic-search.md`. Republika Srpska is within BA. Check the BA storefront and actual branch or delivery area. |
| HR | Hrvatska / Croatia, EUR, metric, Europe/Zagreb | Zagreb, Split, Rijeka, Dubrovnik or any HR destination | Use HR in `adriatic-search.md`. Verify pickup and delivery separately, including islands. |
| ME | Crna Gora / Црна Гора / Montenegro, EUR, metric, Europe/Podgorica | Podgorica / Подгорица, Budva, Bar, Nikšić or any ME destination | Use ME in `adriatic-search.md`. Check the ME site, municipality and shop. |
| UA | Ukraine / Україна, UAH, metric, Europe/Kyiv | Covered areas only, e.g. `Kyiv` / `Київ`, `Lviv` / `Львів`. Apply [geographic limits](europe.md#geographic-limits) before lookup. | Use [ukraine-search.md](ukraine-search.md), `europe-online.csv` (market `UA`) and [forwarding-ua.md](forwarding-ua.md). Confirm current domestic branch service and `> 150 EUR` import charges separately. |
| GB | UK, English, normally GBP, cm or inches, Europe/London | Belfast, Northern Ireland (GB-NIR) | Check NI separately, including postcode scope, local time, cutoff, holidays and collection. Use `belfast.md` for the visit or an NI delivery example. Never assume a mainland promise. |
| US, JP, CA, CN and selected exporters | Online discovery and international purchases | Origin, seller and warehouse separately from destination | See [online-markets.md](online-markets.md). Recheck fulfilment, local and export terms, currency, entity and returns for each channel. |
| Other or missing coverage | Determine sale region from official storefront and stated delivery area | Only the requested place | Find official local seller, chain and mall sources for this brief. Identify currency, units, time zone, local calendar, actual service and gaps. |

For European chain discovery, including markets under Other, see `europe.md`. An entry for a country alone cannot support a visit. Use the city rows above only for local questions.

**Cross-border** follows each seller and leg, including the intermediary. Use the destination for receipt and import checks only. See `purchase-decision.md` for totals and `iterative-fitting.md` for restrictions. Ask for the least detail needed, usually country or region before postcode. A temporary visit leaves home unchanged.

## RS catalog
- Before relying on a CSV value consult `README.md`. Search only relevant rows of `shopping-stores-runtime.csv` (entity, route scope, assortment and reliability), `brand-retailer-map.csv` (channels) and `retail-observations.csv` (dated, scoped evidence). Fold local variants for lookup, e.g. Djak → Đak Sport. Unknown and absent are inconclusive. The last file can mention other cities in counterexamples. Reject them as local evidence.
- Product search uses `store-priorities.md`, `serbian-search.md` for synonyms, applicable `catalog-cookbook.md` entry and canary rules, `catalog-audit.md` for access or widgets, `browser-recipes.md` for passive size state. Only for the documented site and region. Verify Serbian offers in RSD or flag the actual foreign currency and check whether this is import.
- For promotions or returns use `rs-terms.md`. Use `serbian-sale-calendar.md` as dated leads only. For requested designers verify the national channels of `local-designers.md` separately from boutiques.

## Belgrade only
Use `mall-routes.md`, paired locations from the store index, relevant `catalog-audit.md` notes and a current official locator before ruling out a stop. See [category leads](stylist-leads.md) for optional discovery. For requested resale, designer and alteration leads see `second-hand-central.md`, `local-designers.md` or `public-source-leads.md`. An unlisted mall is inconclusive. Fold Ušće/Usce/Ушће and Rajićeva/Rajiceva/Рајићева for search, keeping the exact source name.
