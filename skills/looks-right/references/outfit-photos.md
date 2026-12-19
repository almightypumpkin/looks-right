# From real pieces to a visualisation

## Outfit file only

For `looks-v1` use 1–24 looks. Each needs a nonempty `title` (up to 64 characters) and `items` (1–8 distinct usable IDs copied exactly). Omit `note` unless a description is needed (1–240 characters). No other fields. Use plain single-line text without surrounding spaces. Return only the JSON object when requested. No photos, prices, other files or writes are needed.

## Show the originals first

Start with the occasion and the owner's chosen pieces. A few complete looks should differ for a reason. Name the exact IDs, one useful styling detail and a possible change. Only use confirmed available pieces from [wardrobe-catalogue.md](wardrobe-catalogue.md). With proposed purchases use [lookbook.md](lookbook.md) for verified variants and order totals. A past purchase costs nothing extra in a new order. Never infer availability, material, budget or size from an image.

Use only supplied, authorised photos for this task. A fitting shot with a person is never a garment-only reference. Keep the owner's chosen person photo separate. A photo of the person is unnecessary to arrange garments. Show the original photos inline where supported or prepare an offline sheet. Identify missing photos. Never silently substitute a drawing, a similar shop photo or an invented garment. If the shopper only mentions photos, say what the list supports. Offer to show one chosen look once after the useful answer. Respect a refusal and stop at the requested step.

Use selected originals in the approved order. If an image sheet is requested and supported, include only these pieces in a private sheet. For a portable selection provide a small `looks-v1` JSON file with 1–8 confirmed IDs per look, as below.

```json
{"format":"looks-v1","looks":[{"title":"Office","items":["B","M","C","L"],"note":"Open collar, shirt tucked in."}]}
```

## Visualise approved looks

1. A question about how this works calls for an explanation only. A request to organise, store, style, draw a sheet or prepare a prompt does not authorise sending photos for generation. Use a generator only for the specific approved rendering, images and processing route. Get separate permission before external processing or saving. Do not repeat a permission already given. Photos remain optional. If declined, give the original sheet or text.
2. Lock the exact selected pieces and order. Ask only for missing images needed for this specific rendering. This works both for catalogued wardrobe items and for quick try-on of store screenshots or product photos supplied directly by the shopper (no wardrobe catalogue required; ignore any retailer model's face or body in store photos). For a personal result use a suitable clothed full-length photo of the consenting adult. A separate face photo is optional. A fictional model needs no personal photo and must be labelled as such. Never keep personal reference images in wardrobe records. Avoid bystanders, addresses, receipts, unrelated frames and unnecessary metadata.
3. Inspect the selected references and verify each piece before sending. For separate photos prepare an ordered list of approved garment references and flag missing items. Check the actual files with the owner, never scan a folder or pass the catalogue. A matching filename alone proves nothing.
4. Where available, use the host's image editing tool with the approved person photo first, then **either** the single selected sheet **or** the individual selected garment images. Match the prompt to the attachment order. Include the intended layering and visible details, and explicitly forbid altering the wearer's body or garment lengths. Example for a sheet, adapted to actual references:

> Show the adult in image 1 full length wearing the pieces in image 2, left to right. Navy patch-pocket blazer open over the pale blue shirt, shirt tucked into beige chinos, chestnut loafers. Keep the wearer's real face, natural build and stance unchanged — do not make them slimmer, taller or retouched, and keep actual garment lengths, fabric patterns, buttons, pockets, hem and shoe shape faithful to the sources. Use soft light, a plain background, no hangers, text or added accessories.

5. **Comparing 2–3 looks fairly:** when the shopper wants to compare two or three looks on themselves (such as two coats or a shirt swap), first generate and check look 1. Once look 1 is accurate, attach it alongside the new garment references for looks 2–3 and ask the generator to keep the same pose, camera framing, lighting and background while changing only the specified pieces — so differences come from the clothes rather than a new photo setup.
6. If unavailable, provide the prompt and the required order, and state that nothing was rendered or sent. Otherwise label the result as generated. Compare it against the originals side by side, point out visible differences and do not present an inaccurate piece as exact. A swap, changed reference or returned item invalidates the earlier preview. Rebuild the sheet and prompt for the new pieces. Never recycle the old image as proof. A rendering helps compare styling, colour balance and overall proportions, never measurements, drape, size, comfort or fit. Check movement and layers in a real fitting.
