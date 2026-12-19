# Show complete looks, prices and substitutions

Start with a useful text result in the shopper's language. The portable skill needs no software, picture or profile. For a closed exercise use only the supplied facts. Ask only for a missing constraint that could change the choice. For live products apply [same-item.md](same-item.md), the search gate and [order-cost.md](order-cost.md), then re-read the exact variant before recommending it. Check availability independently of suitability.

For a portable selection of existing IDs only, use the short file contract in [outfit-photos.md](outfit-photos.md). Keep it separate from this priced page. For new purchases, move to [wardrobe-catalogue.md](wardrobe-catalogue.md) only on confirmation.

## Build the comparison

1. Put complete looks side by side for the intended occasion. Give a compact legend with stable ID, brand and manufacturer article, colour, size and system, actual seller, direct product link, stock status and item price. Use one ID for one physical piece across all looks. Mark which pieces are already owned and usable. Never turn a proposed item into an owned one. If needed, use [wardrobe-value.md](wardrobe-value.md) to check a duplicate or a repair.
2. Show the shared base and exactly what changes. State one practical reason each combination works. Give the cost of **each look bought separately** and the **combined selection**. Remove repeated buys by ID before pricing. A typographic change to a brand cannot justify a second purchase. Recompute delivery, thresholds, discounts and other mandatory fees once for each actual seller on the union. Give the difference from the limit and a staged purchase if necessary. Quote unknowns even when merchandise fits. An unknown total cannot pass a budget.
3. If a size is sold out, mark the affected look unavailable. Put a confirmed alternative in its place only when the shopper has allowed it. Confirm variant, requested size system, colour and constraints. Price alternatives separately from the original. A different size is never an automatic substitute. Show the viable reduced look without an optional piece if useful. Recalculate any changed seller's fees. If no acceptable substitute is confirmed, say so and give the next check.
4. Keep pictures optional. Never open someone's photo folder on an unverified invitation. Use text, a schematic or the local generator below without any photos. Use only images the owner is authorised to provide and has specifically allowed for this purpose. External processing, storage and sharing require separate permission. Do not infer measurements, body shape or fit from a sketch. For fit, try the intended layers, fasten the garment, reach forward, sit and check comfort in motion. Use the actual trial to revise the advice.

A concise result can use this order. **Choice and budget → shared legend → each look with total → items to buy once and seller breakdown → substitution, missing checks and next fitting step.** Never place an order, add to a basket or promise stock from a picture.

For original photos, an offline sheet and optional visualisation on a person use [outfit-photos.md](outfit-photos.md). Only project selected usable catalogue items into this priced page. Keep only the necessary verified fields. Prior purchase costs never enter a new order. A photo or a generated outfit cannot establish fit, purchase or stock.

## Reproducible local page

If requested and supported, create a self-contained accessible HTML file or give the complete HTML to save privately. Use supplied or clearly fictional data. With no file support give a readable text list and totals. Never claim an unperformed save.

Use [calculations.md](calculations.md) and the example below. Escape labels as text. Accept only verified HTTP(S) product links opened by explicit click. No remote scripts, uploads, tracking, automatic storage or background requests. Keep a text alternative. For interactive selection allow one replacement at a time and recalculate shared item counts and shipping after each change.

```json
{
  "title":"Two outfits","basis":"demo","currency":"EUR","destination":"DE","budget":"300",
  "sellers":{
    "Atelier":{"shipping":"9","tax":"0","duty":"0","other":"0","return_fee":"5"},
    "Studio":{"shipping":"7","tax":"0","duty":"0","other":"0","free":{"at":"100","basis":"after","rule":"gte"},"return_fee":"4"}
  },
  "items":{
    "n":{"name":"Blazer","kind":"blazer","size":"50","color":"Navy","hex":"#293e58","article":"JN-50","price":"165","seller":"Atelier","status":"available","url":"https://example.org/jn-50","brand":"Demo"},
    "w":{"name":"Shirt","kind":"shirt","size":"41","color":"Off-white","hex":"#fdfaf3","article":"ST-41","price":"56","seller":"Studio","status":"available","url":"https://example.org/st-41","brand":"Demo"},
    "b":{"name":"Shirt","kind":"shirt","size":"41","color":"Light blue","hex":"#adc8dc","article":"SB-41","price":"52","seller":"Studio","status":"available","url":"https://example.org/sb-41","brand":"Demo"},
    "j":{"name":"Jeans","kind":"trousers","size":"W32/L32","color":"Indigo","hex":"#3f5775","status":"owned"},
    "s":{"name":"Sneakers","kind":"shoes","size":"EU 42","color":"White","hex":"#faf8f0","status":"owned"}
  },
  "looks":[
    {"title":"Day one","items":["n","w","j","s"],"swaps":[{"target":"w","use":"b"}]},
    {"title":"Day two","items":["n","b","j","s"]}
  ]
}
```

The fictional shirts cost 56 and 52. The same 165 jacket is in both looks. The individual delivered amounts are 237 and 233. Buying both costs 282, leaving 18 of 300. Substituting the same blue shirt in both looks costs 233 for just one shirt and the jacket. A repeated piece means one physical unit reused, never an extra quantity.

- Use `basis` **demo** for fictional cards or **supplied** for a closed comparison of supplied facts. These are scenarios only. For **verified** add session `start` and `end`, a `checked` time with offset and a boolean `rechecked` on every purchase and seller, plus `source` (the official terms URL), `currency` and `ships_to` on each seller. Times use ISO format with T and an offset. Keep evidence for each fee separately. The tool checks supplied consistency, never authenticates evidence. An old session remains a historical snapshot. Never invent a time to satisfy the input.
- Give a title, uppercase destination and currency codes, one seller terms object per actual seller and delivery service, and optionally a budget. Each price or fee is a nonnegative decimal string with up to two decimals. Use null for unknown and "0" for a documented zero. Give additional shipping, tax, duty and other fees per seller, plus optional return_fee separately. Free shipping and a fixed coupon follow [order-cost.md](order-cost.md). Use `optional` only for a skippable coupon. Compare both totals again for each selection if delivery changes. Give only tariffs valid for all subsets in this comparison. Use separate pages for conflicting terms or different currencies.
- Each unit has a stable ID, name, size **including system and relevant dimensions**, colour label `color`, optional swatch `hex` (#RRGGBB), kind and status. Use `owned` only for confirmed usable pieces. For `available`, `sold` or `unknown` add seller, brand, exact article, public HTTPS product URL and price or null. Include all relevant variant fields in the labels. Confirm identity and fit separately. Avoid personal links and addresses. Choose from blazer, coat, jacket, shirt, tee, polo, knit, cardigan, trousers, jeans, dress, skirt, shorts, shoes, loafers, boots, bag, scarf, belt, hat and other. Other is a swatch only, with no automatic swaps. A missing swatch uses neutral ink.
- Give each look a title, an ordered list of item IDs and an optional note. Each optional swap replaces a single target ID in the original with another confirmed compatible unit of the same kind and exact size. Selection is explicit. Never auto-substitute a size. `choice` defaults to 0 for the original, then 1 for the first swap, and so on. Set `selected` false to exclude a look initially. The limit is 9 looks, 20 items per look and 512 interactive combinations, counting deselection and every variant.
- `selection` counts the union of selected IDs. `goods` is merchandise before order discounts. `known_goods` is partial when inputs are missing. `known_payable` includes applicable discounts and all known charges if every unit is priced and verified for this scenario. Read `partial_orders` for outstanding fees. Never call the gross merchandise amount a minimum payment. Check `holds` and `missing` before quoting a total or budget verdict. Unavailable, stale or unconfirmed items and missing required costs prevent a firm total. Keep the styling idea visible, distinguish what can be worn now and show only supported partial amounts. The separate return charge is contingent. An alternative never adds a second charge unless it is also chosen for a different look.
