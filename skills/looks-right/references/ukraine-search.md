# Ukraine · local retail, search terms and cross-border imports

Use only when the shopper is buying in or importing into Ukraine (`UA`, currency `UAH`, metric, `Europe/Kyiv`). First apply [geographic limits](europe.md#geographic-limits) to origin and destination. Always confirm live postcode/branch service and current carrier terms before relying on a quote.

## Domestic online retail (`europe-online.csv`, market `UA`)

Check verified local storefronts first before recommending cross-border shipping, especially for sneakers, everyday basics and mid-tier brands:

- **Mainstream footwear & apparel:** `INTERTOP` (UA domestic only; free delivery from 4,000 UAH; store pickup 49 UAH), `MD Fashion` (official brand group; free Nova Poshta >3,500 UAH; check whether an item is own stock vs `Товар маркетплейс`), `Answear`, `MODIVO`, `MEGASPORT.ua`, `Sport City`, `Kasta` (marketplace — check whether seller is Kasta or a third-party partner; free one-time Nova Poshta e-TTN return when paid online by card).
- **Department store, heritage, outdoor & streetwear:** `TSUM Kyiv` (30-day return; free Kyiv Click & Collect; free delivery from 6,500 UAH), `Ostriv` (Kyiv/Lviv heritage, outdoor and sneaker multibrand — Barbour, Filson, Red Wing, Paraboot, New Balance, HOKA, Salomon, Norse Projects, etc.), `SHIFT` (Kyiv Saksahanskoho 18 streetwear/sneakers — Carhartt WIP, Gramicci, Snow Peak, New Balance, Nike, HOKA, Saucony), `T.Luxy`, `Streetwear`.
- **Counterfeit / imposter `.ua` sneaker-site warning:** Ukrainian search results frequently surface clone `.ua` shops advertising hype or Made-in-USA/UK sneakers well below retail with cash-on-delivery only and no legal entity details. Prefer established retailers above or verified international stores + forwarders; flag any unverified `.ua` storefront as an unconfirmed lead rather than an authorized stockist.

## Local consumer returns & COD watch-outs

- Standard Ukrainian statutory return window for unworn goods with tags is **14 calendar days** (excluding receipt day); some stores extend this (e.g., `TSUM Kyiv` 30 days). Underwear, hosiery/socks and certain personal items are legally non-returnable unless defective — flag this before buying multipacks.
- Return shipping on change-of-mind returns is usually paid by the buyer via Nova Poshta (exceptions exist, such as `Kasta` card-paid one-time e-TTN return or `MD Fashion` Kyiv branch 660 recipient-paid rules — verify the active policy in `europe-sources.csv`).
- Cash on delivery (`післяплата` / COD) via Nova Poshta typically adds carrier transfer fees (commonly `2% + 20 UAH` or `1% + 10 UAH` via NovaPay) on top of shipping.

## Ukrainian catalog search keywords

Use Ukrainian terms first on `.ua` storefronts (many catalogs also index transliterated Latin brand/model codes):

- **Footwear:** `кросівки` (sneakers), `черевики` (boots), `лофери` (loafers), `дербі` (derbies), `кеди` (canvas sneakers), `устілка` (insole), `розмірна сітка` (size chart).
- **Outerwear & layers:** `куртка` (jacket), `пальто` (coat), `пуховик` (down jacket), `плащ` / `тренч` (trench), `жилет` (vest), `піджак` (blazer), `светр` (sweater), `кардиган` (cardigan), `худі` (hoodie), `світшот` (sweatshirt).
- **Tops & bottoms:** `сорочка` (shirt), `футболка` (T-shirt), `поло` (polo), `джинси` (jeans), `штани` (trousers), `чіноси` (chinos), `шорти` (shorts), `спідниця` (skirt), `сукня` (dress).
- **Filters & buying terms:** `чоловічі` (men's), `жіночі` (women's), `розпродаж` / `знижки` (sale), `наявність` (in stock), `самовивіз` (store pickup), `післяплата` (COD), `повернення` (returns), `склад` (fabric composition).

## Cross-border imports (`> 150 EUR`) & forwarding (`forwarding-ua.md`)

- **Customs threshold & formula:** personal parcels entering Ukraine above **150 EUR** (converted at the National Bank of Ukraine rate on clearance day) incur **10% customs duty on the amount exceeding 150 EUR**, plus **20% VAT on `(excess + duty)`** — an effective **32% on the excess** — plus any carrier/forwarder brokerage fee (for example, `NP Shopping` charges `3%` on the excess when declaring on the buyer's behalf). Customs can aggregate multiple parcels from different sellers arriving for the same recipient on the same day.
- **Forwarding hubs:** check **all** confirmed hubs in [forwarding-ua.md](forwarding-ua.md) — **US** (both New Jersey and sales-tax-free **Delaware** hubs on `NP Shopping`, `Meest Shopping`, `Ukraine Express`, plus `EasyXpress` and `Dnipro LLC`), **UK** (`NP Shopping`, `Meest Shopping`, `Ukraine Express`), and **EU** (`PL`, `DE`, `ES`, `IT`, `FR`, etc. on `NP Shopping`, `Meest Shopping`, `Ukraine Express`, `EasyXpress`, `ColisExpat`, `ShipGerman`, `Mailboxde.com`).
- **Key forwarder watch-outs to surface beside totals:**
  - `NP Shopping`: mandatory **1% cargo guarantee fee** on declared value (no promos), `$1` fee for unregistered tracking + `$3` manual-declaration fee on GB/PL after 24h, warehouse address forbidden as billing address, strict origin-matching (non-EU orders returned from EU hubs), Polish transit export PoA (`Upoważnienie`) required for EU orders `> 1,000 EUR`, billed by actual weight with seller packaging (no default shoe-box removal).
  - `Meest Shopping`: sales-tax-free Delaware hub costs `$1`/tracking transfer to NJ; pre-register tracking before arrival to keep Standard rates; Air vs Sea trade-off (`6-9` business days vs `4-6` weeks); consolidation/splitting requires Full Service.
  - `Ukraine Express`: sales-tax-free Delaware hub, `30` days free storage, **free parcel splitting** when an order exceeds the customs threshold; extra commission on watches/eyewear/jewelry/cosmetics/sporting goods.
  - `EasyXpress` & `Dnipro LLC`: competitive US Air/Economy/Sea rates (`Dnipro LLC` Air `$7.30/kg`, Sea `$3.72/kg` Kyiv/Lviv; `EasyXpress` PL road `$4.25/kg`, US volumetric formula triggers at `>=1.3x` actual weight).
