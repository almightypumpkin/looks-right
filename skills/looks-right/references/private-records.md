# Personal records under the shopper's control

Default to a guest session. A public catalog is independent of profiles. Only use this shopper's authorised context. Never look for nearby profile files, enumerate owners, ask for a secret in chat, or treat a name or a prior visitor's session as access. Never send a private record to a merchant, a shared catalog, another shopper or a test.

## Read and write separately

1. Use an explicitly supplied extract or a trusted interface already scoped to the authenticated owner and the present purpose. Retrieve only the relevant search, preference, item or observation, reading the full named or attached personal document rather than relying on a partial memory excerpt so outdated notes are not resurrected. Do not load a profile for a label or an unrelated question. When unavailable, answer from the current brief. If the shopper asks to read or save a cloud/drive file and the host's file connector is disabled or unavailable, state plainly that cloud-file access is off here, suggest either enabling the drive/workspace connector (plus any required activity/history setting) in app settings and referencing the file explicitly or attaching/pasting the file directly in chat (never asking for credentials or scanning), and offer a portable `fit-profile.json` or Markdown block when writing is unavailable. On logout or switching shopper, drop the previous private context and use a clean session. Never reveal earlier details or whether private records exist. Briefly offer a safe starting point using the new shopper's own list or the public directory.
2. A request to read, travel, compare or correct one detail grants no general write permission. Persist only the exact changes the owner has authorised. Check the current record and revision first. Distinct observations coexist. If notes conflict, preserve their dates and conditions, explain what differs and ask only if it affects the decision. Never silently overwrite a newer note. Verify the result before reporting a save.
3. Without a writable interface, or on error, clearly state **not saved** and give a portable row for the owner when a record is wanted. If the shopper says not to save, keep the answer in the current task only. A chat message is not a verified profile update. Do not promise memory in a future chat.

| Scope | What belongs here | What it changes |
|---|---|---|
| favourite in searches | Single owner-approved [watchlist.md](watchlist.md) rule with optional dated checkpoint | Separate permission for any update, correction, pause, resume, stop or removal. Expiry ends checks. Never schedule or notify automatically. |
| searches | One brief and its revisions, offer IDs, evidence, dates, independent reasons and next checks from `iterative-fitting.md` | Recheck the affected decisions. Price, stock and receipt always need current evidence. |
| preferences | Authorised home, preferred area or store, scoped exclusions | A one-off trip overrides visit only. A permanent move requires explicit approval to update home. Apply direct exclusions in their stated scope before ranking. A soft preference reorders eligible options. |
| wardrobe | [Purchase or wardrobe item](wardrobe-catalogue.md), status, authorised measurements and units | For outfits use confirmed available pieces only. No automatic change from a basket, order or recommendation. Keep photos separate. |
| size profile | [Body, garment and label observations](fit-profile-template.md#save-and-reuse) for this wearer only | Access only relevant entries. A measurement shared in chat does not authorise a write. Verify every requested change and avoid embedding personal measurements in merchant queries. |
| fits and notes | One observation per trial, keyed to the exact variant or branch ID | Compare the same layers and movement. A rejected size on one piece never eliminates a whole brand or category. |
| public facts | Independently checked official pages only, with URL, method, applicability and check time | Resolve branch ID against the current public address each time. Skip closed points. Recheck stale, conflicted or missing ones. Never lose the private note during a catalog refresh. |

For an unsaved wardrobe item use the JSON row in [wardrobe-catalogue.md](wardrobe-catalogue.md). A compact fitting handoff uses `date | variant and size | context | layer | movement | result | next check`. Leave missing fields unknown. Record a measurement with its method, never as a general size rule. A private lead may prompt an independent check of public facts, with no journal text or identifiers transferred.

## Owner actions

- **View** only the authorised scope. For a correction locate the exact item and field, compare revisions, apply only the requested change and show the verified result.
- **Export** only that owner's requested records in a portable format such as JSON. Deliver privately to the owner without credentials, other profiles or shared data. If only an extract is available, label it partial.
- **Delete** only on an explicit owner instruction specifying the record or whole profile. Verify it is unavailable, end the private session and continue as guest. Deleting a profile leaves the shared catalog intact. Explain that independent exports, backups and chat history remain outside this operation.
- If asked how, describe the actions without carrying them out. Without an authorised interface give the corrected portable row and explain which storage the owner controls. Never imply sync or ask for a key.
