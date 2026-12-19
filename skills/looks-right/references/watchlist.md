# Favourites and manual rechecks

Use a supplied snapshot for a closed exercise. For a live request read the official variant again using [same-item.md](same-item.md), [branch-stock.md](branch-stock.md) and [order-cost.md](order-cost.md) as applicable. Never infer stock from a listing, change a size, subscribe, add to a cart or initiate a message while checking. State what was actually read, how, and when. Give the answer in the shopper's language.

## One rule per variant and purchase path

1. Confirm the exact variant including manufacturer article, colour code, size system, cut, condition, pack and all applicable axes. Retain an exact GTIN if available. A retailer SKU alone is insufficient. Record public URL, platform and actual seller, market, destination and zone if relevant, currency, channel and branch for pickup or fitting. Use a neutral zone, no home address. Keep service and charge basis constant.
2. Agree an inclusive ceiling **including delivery and mandatory fees**, currency, and an end time with offset. Mark an incomplete rule as a draft. Never invent the initial observation, price, date or missing variant. Without history give only the watch object below, with no checks. For a requested portable record use the complete machine-readable shape, including optional fields known from the brief.
3. Use [private-records.md](private-records.md) for any owner action. Getting a quote grants no write permission. If no authorised writable interface is available, clearly say the record **was not saved** even with consent. Give the unsaved row back to the owner and explain how to bring it to a new manual check. Do not promise memory. There is no background work, notification or seller subscription here.

## What changed

- Keep an observation ledger with receipt order, original check time with offset, method, exact item, source per cost, confirmed size status and total. Distinguish final verified observations from errors. Match all rule fields first. For the brand alone, allow typography as in `same-item.md` while keeping the original rule unchanged. Never carry catalogue search alternatives into a watch. Another partner, fulfilment method, currency, place, variant or condition belongs to a separate series. Reject future and out-of-window events. Ignore delays older than the last processed check. Use original observation time even when a fee is clarified later.
- The first verified observation establishes a baseline. An unavailable quote with confirmed amount can establish the first reference price. It cannot replace an earlier orderable price or qualify as an available deal. Mark a restock once on confirmed no → yes. Only a verified yes with a known full amount can report price up, down or reaching the limit. Report a crossing from above to at or below once **instead of** a duplicate drop. It can rearm after a new rise above the limit. A restock and a crossing may coincide. A first price under the limit already qualifies but proves no change.
- Missing charges leave the price comparison pending even when the size returned. Listed, blocked, unclear and unverified observations do not erase the last confirmed baselines. They do block a claim about present stock. Same-time disagreement invalidates the disputed reading. Seek a new check. Never repeat events for an identical reading. Show change times separately from last observation time. State which rows were skipped and why. No message was sent.

A price or stock change reopens only that check. Respect failed trials in [iterative-fitting.md](iterative-fitting.md). Never treat a favourite, a match or removal from a list as a purchase.

## Owner controls

Guests may supply their own extract. Never scan a disk or read another owner. Drop prior private context on a profile switch. With explicit permission for each change, address just one record by neutral ID and current revision. Verify the result. On conflict ask the owner to review. Pause stops checks. Resume or correct only with consent, starting a fresh baseline. A correction during pause stays paused. Stop ends the rule. At or after expiry, stop comparisons. No automatic revival, renewal or deletion. Create a fresh rule only on request. Export only the requested owner's row privately. On explicit deletion verify removal, end the private session and explain that prior exports, chats and backups are unaffected.

## Reproducible offline check

Use [calculations.md](calculations.md) for structured comparisons. The example uses fictional observations and writes nothing. It reports one restock and one crossing to 70.00. It works with the original data even after the illustrated dates because it replays a historical session.

```json
{
  "watch":{"item":{"brand":"Demo","article":"18-N","color":"navy","size":"M","condition":"new","platform":"Mall","seller":"Blue","url":"https://example.org/j","market":"AT","destination":"AT","currency":"EUR","channel":"delivery"},
    "max_total":"70","until":"2027-01-31T20:00:00+01:00"},
  "as_of":"2026-12-16T12:10:00+01:00",
  "checks":[
    {"checked":"2026-12-16T12:00:00+01:00","rechecked":true,"stock":"no","total":"75",
     "item":{"brand":"Demo","article":"18-N","color":"navy","size":"M","condition":"new","platform":"Mall","seller":"Blue","url":"https://example.org/j","market":"AT","destination":"AT","currency":"EUR","channel":"delivery"}},
    {"checked":"2026-12-16T12:10:00+01:00","rechecked":true,"stock":"yes","total":"70",
     "item":{"brand":"Demo","article":"18-N","color":"navy","size":"M","condition":"new","platform":"Mall","seller":"Blue","url":"https://example.org/j","market":"AT","destination":"AT","currency":"EUR","channel":"delivery"}}
  ]
}
```

- The watch object contains `item`, `max_total` and `until`. Optional `since` is inclusive. Optional `mode` is active by default, or paused or stopped. ISO datetimes require T and a time zone offset. Use uppercase two-letter markets and three-letter currency. Enter nonnegative amounts as decimal strings with up to two decimal places.
- The item needs all fields in the example. Add applicable `system`, `width`, `length`, `fit`, `pack`, `edition`, `department`, `gtin`, `sku`, `service` or `zone` as text. Use `channel` delivery, pickup or floor. Both pickup and floor also require `place` with the exact branch ID. Each observation must independently supply the full item it actually describes. Use the same brand spelling and valid GTIN comparison rules as in [same-item.md](same-item.md). Compare valid barcode representations after padding. Keep the original rule unchanged to resume. A changed URL, variant or set of fields starts a different series.
- Give `as_of` for this session and `checks` in receipt order. Each needs original `checked`, `rechecked` (boolean), `item`, `stock` (yes, no, unknown, listed, blocked). Give a confirmed all-in `total` or `costs` with price, shipping, import_fees, other. Missing or null components block the sum. Require positive evidence for a zero charge. Never paste personal links, session tokens, addresses, emails or secrets.
- Keep the output `checkpoint` only with permission. Use it unchanged as optional `previous` for the next run with exactly the same rule. If a hash was provided, keep it with the exact original rule. It cannot authenticate evidence. `stock` and `price` in the checkpoint are historical baselines with their own times. Use `current_stock` and `current_total` for the latest observation, always with `checked`. Only a fresh affirmative observation with a complete total at or below the limit gives `within_limit`. A replay does not refresh evidence. Disregard any earlier event at a time listed in `disputed`. A contradiction restores the last uncontested baselines from `before`. When available, replay the whole supplied history to resolve those gaps. No saved state, sending, browsing or monitoring.
