# Can the shopper try it on?

Use this for a visit, branch availability, pickup, current size checks and seller coverage. Work in the shopper's language. For a short visit question, lead with whether to go. Name the exact match and the earliest confirmed channel. Say what is missing for a fitting today. Compress each excluded offer to its changed field, including any leading zero in a code. End with one concrete next step if needed.

If a guaranteed fitting is requested, recommend travel only after the branch confirms the exact item on the floor for the requested day. Otherwise name the most useful contact and what to verify before leaving. Avoid speculative detours. The shopper can request a hold. Do not reserve on their behalf without permission.

For conflicting page text, prefer the active region, colour, SKU and size state over an undifferentiated hidden template. Describe an unclear link as unresolved. Do not assume the template concerns another variant. “Listed in stock online” alone cannot confirm delivery to an address or a physical shelf.

## From a product to a place

1. Keep the variant, country, town, date and requested channel fixed. Use [same-item.md](same-item.md) to establish the exact model or barcode, colour, size system, length or width and pack. If the brief is incomplete, ask for the missing detail that can change a visit. For a closed set use only its records.
2. For open discovery read [europe.md](europe.md) and search the city file by exact town or alias plus country. Verify the banner and branch against the matching source. Check the local product page and then an official stock page or branch selector that does not reserve anything. A directory, opening hours or a store locator provides a candidate, never a stock check. If a source is blocked, stop there. Do not press size controls that can add to a basket, place holds, message stores or sign in.
3. Record a separate line for each seller, exact variant, channel and location. Keep the direct link or supplied ID, time with offset, source wording, and any collection estimate. Ask whether the item is actually on the shop floor, ready for pickup now, being transferred, available only online or only advertised. A generic size menu, a previous positive reading followed by a failed reload, or two conflicting current readings all leave today's status unresolved. Give neither an assurance nor a negative conclusion in those cases. Keep the possible visit visible. Distinguish a convenient detour from a special trip. Do not insist on a store call when the shopper can readily check in person.
4. Prefer a verified fit opportunity in town. Show transfers and other channels separately with lead times. Put a different size, colour or model under alternatives, with exactly what changes and how to check fit. Expand town, date, outlet or condition only when allowed. If the visit depends on a single uncertain reading, give a local question for the shopper to ask before travelling. Use the shop’s language and include model, colour, size, branch, date and whether pre-order is required.

After a real trial use [iterative-fitting.md](iterative-fitting.md) for the result with the exact layer and movement. Do not infer ownership from a visit.

## Report useful coverage

Count distinct **sellers** online, even when several trade through one platform. Combine repeated links for the same seller and target. For a visit count distinct **seller and branch** pairs with that variant in scope. Keep a pickup-only branch in the denominator when comparing floor checks. An online-only seller adds no physical location. List wrong variants and unverified identities separately. When reporting coverage, give both “current answer (yes or no) / in scope” and “confirmed yes / in scope” for each requested channel. State the denominator. For instance, one verified room, one transfer and one unresolved conflict give 1/3 confirmed for a fitting. Show any unreviewed leads. A sample never measures an entire country's inventory. Re-read before a trip or purchase.

## Catalogue boundaries

Use the exact label column in the local online file for online product ranges. Directories at a company website are weaker. The following national descriptions of private labels refer to the Düsseldorf group. These are **group-level leads only**. They establish neither an order channel nor distribution to a specific city or store.

- [RS · P&C assortment](https://www.peek-cloppenburg.com/sr-rs/asortiman) · 2026-12-15T23:42:18+01:00 · Christian Berg, McNeal, Jake’s, Review.
- [HR · P&C assortment](https://www.peek-cloppenburg.com/hr/asortiman) · 2026-12-15T23:42:23+01:00 · NAUTGÅRD, MYON, Christian Berg, McNeal, Jake*s, Review.

A German BRAX page cannot establish Croatian or Serbian stock. Select a local source with product listings for an online alternative. Keep the Hamburg group and VAN GRAAF separate.

## Offline check of a variant by channel

Apply the grouping checks in [calculations.md](calculations.md) to the observations below or an equivalent table. Replace the fictional entries below with the evidence being compared. For relative times in an offline exercise, label illustrative dates and markets as hypothetical. Never manufacture timestamps for real observations.

```json
{
  "target":{"brand":"Demo","article":"R7","color":"ink","size":"M"},
  "market":"HR","city":"Zagreb",
  "start":"2026-12-15T10:00:00+01:00","end":"2026-12-15T10:30:00+01:00",
  "observations":[
    {"id":"1","variant":{"brand":"Demo","article":"R7","color":"ink","size":"M"},
     "seller":"A","market":"HR","channel":"order","status":"listed",
     "checked":"2026-12-15T10:10:00+01:00","rechecked":true},
    {"id":"2","variant":{"brand":"Demo","article":"R7","color":"ink","size":"M"},
     "seller":"B","market":"HR","channel":"pickup","city":"Zagreb","place":"West",
     "status":"yes","eta":"next day","checked":"2026-12-15T10:12:00+01:00","rechecked":true}
  ]
}
```

One observation per reading. Use a distinct `id` even for duplicate links, a consistent seller key (actual merchant), market code and matching `variant` object. Enter brand, manufacturer's article, color and size, plus all relevant axes (`system`, `length`, `width`, `edition`, `fit`, `pack`) on both sides or a verified size-specific `gtin` string. Missing or different details, including the size system, need review. Keep URLs in the accompanying evidence notes keyed to IDs.

Use `order` with no location for a destination-specific online offer. For `floor` or `pickup`, set the same city as the target and a stable `place` (exact branch name and address). Optional `eta` only for confirmed pickup. Enter `yes`, `no`, `listed`, `blocked` or `unknown`. Set `rechecked` to true only for a fresh check, including a failed attempt. For a block, identify the previously matched variant and seller as the scope of the failed request, never as fresh proof. Use timezone-aware start, end and checked times. Latest observation within the session supersedes older ones. Simultaneous inconsistencies are held. Preserve unresolved disagreements by recording a joint `unknown` at the actual review time.

Each channel returns groups, supporting IDs and counts. Only online candidates enter `order.total`. Both physical channels share a denominator of unique seller and branch pairs for the exact variant, including pickup-only locations. `known` counts current yes or no and `available` counts yes. In this example the online result is zero known out of one. One location offers pickup and zero have a floor answer. Inspect `excluded` separately. An empty denominator means no coverage data.
