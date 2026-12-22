# Should this piece join the wardrobe?

Use only authorised facts. For a short verdict give the decision first, a combination with the shopper's own pieces and the decisive reason. Stop there when this solves the problem. Do not start an intake form or a search for an obvious duplicate. If a fact really changes the decision, ask only for that fact. Respect the requested length.

For a few outfits from supplied pieces, keep item identity straight internally. Use everyday names in the reply unless the shopper uses IDs or similar pieces could be confused. Give each outfit one short line explaining what changes in colour, layer or formality. Use only available items. Match the shoes to the activity, change a visible layer or proportion and give one practical wearing detail per look. Keep any requested common base. For a richer colour or texture brief see [Quick inspection](stylist-methods.md#quick-inspection). Count new purchases once. Stop at this section for a simple request. For photo boards and try-on see [outfit-photos.md](outfit-photos.md). For priced combinations, product links, substitutions and a schematic page see [lookbook.md](lookbook.md).

**Before adding anything**, remove the untried piece. Can the shopper still get dressed for the actual day, including shoes and weather? If yes, try that look in motion. For a visual doubt change one existing layer or length before buying. If the day falls apart, test the piece everything else depends on before paying for the rest. Keep a real spare need distinct from a styling accent. Show wear cost only on request or if plausible use could change the decision.

## Added outfits

For a wardrobe shopping plan or a comparison of potential purchases, measure what changes. Keep the same occasions, required layers, period, constraints and outfit pool for all alternatives.

1. Identify complete, suitable combinations already possible with the usable wardrobe, including valid substitutions. For each alternative separately add only that candidate. Exclude failed constraints, unavailable pieces and outfits requiring any other unapproved purchase. Hold unverified fit or availability apart as conditional. Do not count missing information as zero benefit.
2. Count distinct newly achievable combinations. Compare the set with the candidate against the starting set. Key each look by the materially different use or conditions and the roles filled, independent of item order. Collapse repeated views, equivalent pieces, renamed occasions and cosmetic permutations. Use the shopper's actual interchangeability constraints. A useful spare can improve rotation without adding a look. Never add independent gains together for a bundle. Recompute jointly or from the last accepted baseline.
3. Show what each purchase unlocks with example IDs, any existing substitute, total delivered cost when known and the reason for priority. Respect budget, everyday needs and fit over raw counts. State the checked scope. Give exact totals only for a bounded, fully checked set. For a sample show only evidenced examples or a conditional range with assumptions. An incomplete wardrobe cannot establish a global gain. Keep hypothetical styles separate from verified gains. Do not treat outfit counts as wears or savings.

Control. A shopper already has a walking jacket. A tested replacement also supports cycling with two distinct tops and the same trousers and shoes. If both tops work for both uses and there is no other cycling jacket, two walking looks remain covered and two cycling looks are added. Reordering the items adds nothing. An interchangeable walking-only replacement adds zero.

## For a consequential choice

1. Define purpose, season, realistic frequency, intended layer and the hard constraints. Keep **existing now**, **later after repair or a fit check**, **ordered but untried**, **proposed** and **retired** distinct. A note, a saved link and an image prove no ownership. No implicit edits or inferred measurements. Use [wardrobe-catalogue.md](wardrobe-catalogue.md) for purchase records and [private-records.md](private-records.md) for any save.
2. Build two or three complete, distinct combinations from confirmed pieces plus the one proposed change if the brief allows. Give actual IDs, occasion and one reason each works. Explain missing parts if the inventory is insufficient. Name one no-purchase or repair option first where useful. A shade variation alone may serve the same function. Match each role to a truly usable substitute in that period, considering fit, condition, dress code, weather, laundry rotation and timing. Do not count permutations or an extra example of an identical role as a new use. A garment on repair can create a temporary gap. Show both periods and the alternative of waiting. Keep extra future purchases separate.
3. State what changes after fitting. Keep exact article, size, layer, movement and result together. Prioritise shoulder placement, comfort and fastening over easy-looking length fixes. Try with the intended winter knit if relevant, button up, sit, reach forward and lift both arms. Check pulling, back tension, collar, sleeve clearance and movement again. A failure applies to that trial. A pass with a different layer is only provisional. Use [garment-measurements.md](garment-measurements.md) and [iterative-fitting.md](iterative-fitting.md) for measured limits and changing evidence.
4. Before paying for non-returnable work, ask the tailor to pin the requested length and confirm feasibility, appearance, price and timing. With functioning cuff buttons, ask about the remaining distance to the last buttonhole, vent, lining, sleeve balance, and whether work at the shoulder is viable if the cuff cannot move. Never promise an alteration. Check returns before altering anything. Conclude with buy candidate, fit or verify first, wait, repair or skip. Give one next check.

## Cost per wear without false precision

Use the same currency, purpose and horizon. For a new piece count acquisition, mandatory charges, necessary alterations, expected repairs and care over the whole life considered. Count a shared purchase or shared fee once. Recalculate the actual delivered order with [order-cost.md](order-cost.md). Keep returns separate. Compare future incremental repair and care on an owned item with **additional** wears after repair. Its original cost was already paid. A shorter remaining life may require another purchase before the same horizon ends.

- Use the shopper's estimates or transparent scenarios and document assumptions. If estimates are annual, multiply recurring costs and wears by the same number of years. Separate recurring expenses from one-off costs. Never multiply a lifetime estimate again. Divide future costs by high then low positive **total** wears. Round at the end and name both bounds. Count actual use occasions, not the number of possible combinations.
- Report the known subtotal and a partial range if care, alteration, shipping or other fees are unknown. Name every omission. No complete cost, definitive savings or guarantee of durability. If a wear count could be zero, explain the risk of disuse rather than dividing by zero. Do not let an attractive ratio override hard fit or budget constraints. Keep an initial cash ceiling separate from lifetime expenditure. Leave the choice visible if cost per wear cannot be computed. Explain the use case that would justify the purchase and what existing piece could serve instead.

## Reproducible exercise

When using catalogue data, project only the chosen pieces into this calculation. Map usable `owned` to confirmed periods. For `repair` use no current period and only a confirmed later period, otherwise hold. Pending orders stay `ordered` with no periods. Exclude `gift`, `returned`, `cancelled`, `retired` and `unknown`. In a calculation that must show them on hold use `retired` for permanent exits and `unknown` for unresolved availability with empty `ready`. Only proposals use `buy`. Never write these calculation labels back to the catalogue.

Use [calculations.md](calculations.md) with supplied facts only. Here K is away for repair, R would fill its exact role. This is a fictional exercise with an explicitly confirmed fit.

```json
{
  "currency":"EUR","periods":["away","back"],
  "pieces":{
    "T":{"status":"owned","role":"white tee","ready":["away","back"]},
    "P":{"status":"owned","role":"trousers","ready":["away","back"]},
    "D":{"status":"owned","role":"dark jeans","ready":["away","back"]},
    "S":{"status":"owned","role":"trainers","ready":["away","back"]},
    "K":{"status":"owned","role":"raincoat","ready":["back"]},
    "R":{"status":"buy","role":"raincoat","ready":["away","back"],"fit":"pass","cost":"120"}
  },
  "outfits":{"work":["R","T","P","S"],"weekend":["R","T","D","S"],"old":["K","T","P","S"]},
  "choose":{"away":["work","weekend"]},
  "options":{
    "buy":{"base":"120","alterations":"8","repairs":"0","care":"12","other":"0","wears":[20,40]},
    "repair":{"base":"30","alterations":"0","repairs":"0","care":null,"other":"0","wears":[10,20]}
  }
}
```

Both work and weekend are new possibilities while K is away. Old is on hold. When K is back it can substitute for R in either combination, so both proposed looks duplicate usable functions, and old is available. R costs 120 once across the two chosen looks. The future cost scenario for buying is 140 or 3.50–7.00 per wear. The repair scenario gives only 1.50–3.00 per wear before unknown care.

- Use one purpose and currency per file. IDs and roles are exact strings. A role includes the layer and **shopper-approved interchangeability in these combinations**. Use different roles where colour, occasion, weather, fit or function changes acceptability. Split into separate batches for incompatible assumptions. Define each physical item once. Enter only combinations considered suitable together. No automatic compatibility, styling or lifespan prediction.
- Give `periods`, `pieces` and `outfits` together. For `owned`, list under `ready` only periods with confirmed availability and usability. Leave time in repair out. Use `ordered`, `unknown` or `retired` with an empty array for excluded pieces. A proposed `buy` needs a verified `fit` of pass to count. Fail, unknown or omission puts it on hold. Give its applicable periods and unit `cost` as a decimal string or null. Use a separate role for each layer.
- Read `existing`, `duplicate` (owned substitutes for every buy), `new` (first qualifying role combination), `repeat` (same new functions already proposed), and `hold` with reasons per period. New means potential if bought, never confirmed ownership. A single missing role can make an outfit new even when other purchases are replaceable. Show those substitutes.
- Optional `choose` lists the exact outfits to price by period. Its union counts each selected buy ID once, even across periods. Do not select mutually exclusive alternatives together. Duplicates remain chargeable if explicitly selected. Unselected options never add to the price. Inspect `selection.holds` and `unknown` before `goods_total`. Any blocked outfit or missing unit cost leaves it null. `known_goods` excludes held looks and unknown prices. Shipping and fees are outside this merchandise subtotal.
- Optional `options` also works by itself with `currency`. Give total future amounts for the whole period under base, alterations, repairs, care and other. Use nonnegative decimal strings with at most two decimal places. Include a documented zero where appropriate. Missing or null costs prevent a complete result. `wears` is [minimum, maximum] positive whole counts over that same period. Omit when unknown. `known` and `per_wear_known` cover only known amounts. `total` and `per_wear` are complete scenarios only. The tool never adds scenarios to each other or to the selection.
