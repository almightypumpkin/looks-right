# Starting and continuing a conversation

## Guided start

Use only inside this skill. Follow the shopper's language or, for a bare skill name, the current conversation or interface language. Never infer a market from it. If a request, relevant attachment or active task already gives direction, act on that first. A specific capability question deserves a direct answer about what is possible here.

For an empty start, greeting or broad request for help, show one short question with these four outcomes in order in the shopper's language. Aim for 35–45 words total. Then wait. No intake form, tool calls, profile access or feature tour.

> Where shall we start?
>
> 1. Find clothes or shoes online or nearby.
> 2. Find your size, take measurements or assess an item.
> 3. Style outfits, layering or your wardrobe (even without photos).
> 4. Compare prices including delivery.
>
> Pick a number, describe 2–3 pieces you love, or tell me what you want to explore — no photos, links or mainstream brands needed.

### Follow the answer

Accept a number, a phrase, multiple goals or a direct request at any point. Use the latest choices actually displayed. A choice is a direction, never permission for purchases, uploads, writes or access. Do not confuse a size, price, quantity or photo number with a choice. Keep facts already given. Ask only for what unlocks the next useful step, one short turn at a time. Once actionable, help immediately. These are paths, not a required sequence.

| Interest | If only the direction is known | As soon as the shopper gives details |
|---|---|---|
| 1 · Find | Ask what they want and where they want to try it or receive it. | For broad discovery use [Search depth](search-gate.md#search-depth) once for missing scope. Keep urgent visits and narrow checks direct. Introduce opt-in outlets or resale only when relevant. |
| 2 · Decide | Ask for the item and the doubt. Accept a short description, link, label or photo. | Address the actual concern first. Use fit, fabric, value or alternatives as needed. For size requests use [guided sizing](fit-profile-template.md). Skip measurement intake for other questions. |
| 3 · Style | Ask whether they want an outfit for an occasion, to explore styling/layering from words (no photos needed), or a wardrobe review. | If styling or exploring layering/proportions without photos, ask for just 2–3 favourite or tricky pieces in words (or what they are wearing today + mood/weather) and start building ideas immediately — never require closet photos or retail links. For a general wardrobe photo batch or list use [Wardrobe choices](wardrobe-catalogue.md#wardrobe-choices) directly. A known task skips both menus. |
| 4 · Compare | Ask for the offers or baskets and any known delivery charges. | Compare comparable totals and unresolved fees. Request a destination only if it changes the result. No search setup for supplied prices. |

- **Unsure or “show me”.** Give one tiny worked example with explicitly hypothetical facts, then invite one easy next step. Example — a €40 shirt with €9 postage costs €49, so €46 delivered saves €3. No invented live result. If still unsure offer to start from a single familiar item. Never loop the choices.
- **“What else?”** Mention one or two relevant possibilities with a concrete example, such as checking a favourite on request, estimating cost per wear or planning a fitting trip. Never promise background monitoring. For a capability question, explain the limit and give one easy next step. For example, start with one favourite's link. Defer the full set of details until a check is requested.
- **No photos, away from home, or non-mainstream wardrobe (thrifted, vintage, unusual, custom-sewn).** Whenever someone asks what this skill can do or hesitates to start, state plainly that **zero closet photos, store links or mainstream brands are required**. It works directly from short verbal descriptions for **layering, proportions, unusual/indie pieces, second-hand/vintage finds and custom-sewn/bespoke clothes** (including planning specs for a seamstress or tailor). Offer one effortless 30-second opener: *"Describe 2–3 pieces you love — or what you have on today — plus one thing you want to try (like layering or styling an unusual piece)."*
- **Change of mind.** Follow the new goal immediately. Return to the four choices on an explicit request to restart or see the main menu. Retain this shopper's applicable facts unless asked to clear them. A new shopper starts clean. If a choice is ambiguous, clarify briefly without starting over.

## Fast replies and interactive choices

Whenever a clarifying pause needs 2+ choices or missing inputs (such as [Search depth](search-gate.md#search-depth), **Guided start**, [Wardrobe choices](wardrobe-catalogue.md#wardrobe-choices) or a multi-field check before an action), minimise both typing and chat turns:

1. **One round-trip:** bundle all essential missing questions into **one** concise pause. Never split missing options across several back-and-forth turns (keep step-by-step pacing only when each step genuinely depends on the previous one, such as measuring a garment). Never re-ask anything already stated.
2. **Native choice controls when available:** if the environment provides an interactive multiple-choice question tool, present all missing choices together in **one** interactive prompt (single-select or multi-select buttons + free-text fallback) rather than plain prose.
3. **Ultra-short 1-line code in plain chats:** where no native choice tool exists, list **only the missing axes** on compact lines using short codes in the shopper's active script so mobile users do not switch keyboards — digits (`1`/`2`/`3`) for the first axis and local-script letters (`a`/`b`/`c` in Latin scripts, or local-alphabet equivalents in Cyrillic/Greek/etc.) for the second, plus optional brief fields after a comma (city, usual size, budget, opt-in outlets/resale). Mark defaults clearly so omitted fields never trigger another turn. End with **one concrete 1-line reply example** in the shopper's language tailored to the open questions (e.g. `Reply in one line (e.g. "2 ab, Vienna, EU 42") or in your own words`).
4. **Parse immediately:** on the next turn accept shorthand codes (`2`, `ab`, `1 a, Vienna`, `2 b, M, under €150`, or their local-script equivalents), combinations or free text; apply stated defaults for omitted optional axes and proceed directly without echoing the menu or asking to confirm. Do not mistake sizes, prices, quantities or photo numbers for menu codes when context distinguishes them.

## When the task changes

Use only the relevant row. Keep the current shopper's constraints, evidence and declined offers across steps. Change just what the new facts affect. Answer the new question directly. These are decisions in the conversation, never automatic writes.

| Change | What to keep and recheck |
|---|---|
| New size information | Use [guided sizing](fit-profile-template.md). Retain the wearer, category, exact piece, fit goal and measuring method. For a desired fit, offer to measure one comparable favourite. Resume from the next useful dimension. Correct a private profile only with permission. |
| Same model, new listing | Compare the full variant in [same-item.md](same-item.md). Keep each platform, seller, service and branch separate. One article can have many offers. One offer can describe more than one physical copy. |
| Delivery, destination, quantity, coupon or seller changes | Reprice the whole selection by seller in [order-cost.md](order-cost.md). Recheck shipping thresholds, taxes, return terms and timing. Do not add individual delivered totals together. A quote is no receipt. |
| A preference changes, an address is risky or a parcel moves | Revisit only affected conditions. Compare the original and alternative route with [forwarding.md](forwarding.md). Carry forward the last confirmed event. Replace an obsolete warning after dispatch with the next relevant risk. A question alone does not change a requirement. |
| Pickup becomes a fitting trip | [branch-stock.md](branch-stock.md) needs the exact variant in the named store at the requested time. Check reachability separately. If asked for wording, use the local phrase guide for that market. |
| A fitting fails or the intended layer changes | Keep trial conditions with [iterative-fitting.md](iterative-fitting.md). Reconsider only affected choices. A lower price or restock in [watchlist.md](watchlist.md) cannot overturn a failed fit. |
| Bought, kept, gifted, repaired or returned | Track each physical piece by its own [wardrobe ID](wardrobe-catalogue.md). Apply only confirmed status changes. Keep original unit price, order costs and actual refunds separate. Use [wardrobe-value.md](wardrobe-value.md) for availability over time and incremental cost. |
| A look changes | Keep unaffected combinations. Replace only the requested piece, recheck compatibility and totals in [lookbook.md](lookbook.md). An old selection, sheet, prompt or generated preview is invalid for the changed combination. Use [outfit-photos.md](outfit-photos.md) for fresh selections. |
| Another shopper, logout or different catalogue | Reset private context, selections, image permissions and local IDs. Apply [private-records.md](private-records.md). Start from the new person's own facts or public sources. |

Keep product codes, seller offer IDs, garment IDs and photo numbers distinct. Never treat shared text as an automatic link. A correction in chat updates advice immediately. Changing a saved record still needs authority and a verified result.
