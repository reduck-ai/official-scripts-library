# Get HobbyDrone.cz product

Automatically get HobbyDrone.cz product on hobbydrone.cz. Read one product page of HobbyDrone.cz, a Czech FPV, drone and RC shop that ships to all EU countries, from its link (a url of hobbydrone.cz/search-products, in any language of the shop: /de/ for German). Returns name, sku (the shop's article number, whose end tells the stick mode and the radio version, for example "-M2" or "-LBT"), brand, price, price_without_vat, list_price and discount when the product is reduced, availability as the shop writes it ("Auf Lager (>5 St)", "Ausverkauft", "Derzeit nicht verfügbar", "Produktion abgeschlossen") with the line the page adds for a sold-out item, condition ("Geöffnete Box" for an open-box item, "Vorführgerät" for a demo unit), badges, rating, review_count, rating_breakdown, the reviews the page shows, breadcrumb, all pictures, description and the parameters table. price is the price the buyer pays: VAT included, as the page shows it. The prices of the shop's pages include the Czech VAT rate (21 percent) and do not change with the delivery country: the pages have no country choice, and the shop's terms say its prices include VAT, with no rate per country. The price without VAT ("ohne MwSt.") is in price_without_vat only: only a business with a valid EU VAT number outside the Czech Republic pays it, after the shop checks the number. Some comparators show that lower price as if it were the shop price: do not compare it with the prices of other shops. The product page shows no shipping cost and no delivery date, so shipping_price and delivery are null: the shop gives its shipping costs only in its checkout, after the buyer selects the country (its page "Versand und Zahlungen" says from 2.90 EUR to a parcel point and from 5.90 EUR to the home in the EU, 2 working days to Germany). The shop sells each stick mode, radio version and colour as a product of its own, with its own link and article number, so options is empty: search for the other versions with search-products. A link that is not a product page of the shop is refused.

- Site: hobbydrone.cz
- Address: `reduck/hobbydrone.cz/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/hobbydrone.cz/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/hobbydrone.cz/get-product
```

## Input

- `url` (string, required): The link of the product page, as hobbydrone.cz/search-products returns it, for example https://www.hobbydrone.cz/de/pocket-elrs-charcoal/.
- `currency` (string, optional): The currency the shop shows its prices in. The shop offers EUR, CZK and PLN.

## Output

- `sku` (string | null, required): The shop's article number ("Code"). Its end tells the stick mode ("M2") and the radio version ("LBT" for the EU version).
- `url` (string, required): The page the browser ended on.
- `name` (string, required)
- `brand` (string | null, required)
- `price` (number, required): The price the buyer pays, VAT included, as the page shows it.
- `badges` (array, required): The badges beside the title, for example "Sale", "EndOfLife", "Geöffnete Box", "Neu".
- `images` (array, required): Every picture of the gallery at its largest size, main picture first.
- `rating` (number | null, required): The average rating out of 5, as the page shows it. Null when nobody rated the product ("Nicht bewertet").
- `options` (array, required): Always empty: the shop has no variant picker, and sells each stick mode, radio version and colour as a product of its own.
- `reviews` (array, required): The reviews the page shows, in its order. A rating with no text does not show here, so the list can be shorter than review_count. Empty when there is none.
- `currency` (string, required): ISO 4217 code of every price.
- `delivery` (null, required): Always null: the product page shows no delivery line.
- `discount` (string | null, required): The discount as the page writes it, for example "–2 %". Null when none.
- `condition` (string | null, required): The badge that tells the item is not a new boxed item: "Geöffnete Box" (open box) or "Vorführgerät" (demo unit). Null for a new item.
- `breadcrumb` (array, required): The category path, the product name last.
- `list_price` (number | null, required): The struck-through price before the discount, VAT included. Null when the page shows none.
- `parameters` (object, required): The parameters table of the page ("Zusätzliche Parameter"), label to value, for example {"Protokoll": "ExpressLRS", "Garantie": "2 Jahre"}.
- `price_text` (string, required): The price as the page writes it, for example "86 €".
- `description` (string | null, required): The text of the description tab, without its heading.
- `availability` (string | null, required): The stock line of the page, in the words of the shop, with the quantity when it shows one: "Auf Lager (>5 St)", "Ausverkauft", "Derzeit nicht verfügbar", "Produktion abgeschlossen".
- `review_count` (integer | null, required): The number of ratings beside the stars ("10 Bewertungen" is 10). Null when nobody rated the product.
- `requested_url` (string, required): The url the caller gave.
- `shipping_price` (null, required): Always null: the product page shows no shipping cost. The shop gives it only in its checkout, after the buyer selects the country.
- `rating_breakdown` (object | null, required): The number of ratings per star, for example {"5_star": 10, "4_star": 0}. Null when nobody rated the product.
- `availability_note` (string | null, required): The line the page adds under the stock line, for example "Dieser Artikel ist leider ausverkauft…". Null when none.
- `price_without_vat` (number | null, required): The price without VAT that the page shows under the price. Only a VAT-registered EU business outside the Czech Republic pays it. Never the price of a private buyer.
- `price_without_vat_text` (string | null, required): As the page writes it, for example "71,10 € ohne MwSt.".

## FAQ

### What does "Get HobbyDrone.cz product" do?

Read one product page of HobbyDrone.cz, a Czech FPV, drone and RC shop that ships to all EU countries, from its link (a url of hobbydrone.cz/search-products, in any language of the shop: /de/ for German). Returns name, sku (the shop's article number, whose end tells the stick mode and the radio version, for example "-M2" or "-LBT"), brand, price, price_without_vat, list_price and discount when the product is reduced, availability as the shop writes it ("Auf Lager (>5 St)", "Ausverkauft", "Derzeit nicht verfügbar", "Produktion abgeschlossen") with the line the page adds for a sold-out item, condition ("Geöffnete Box" for an open-box item, "Vorführgerät" for a demo unit), badges, rating, review_count, rating_breakdown, the reviews the page shows, breadcrumb, all pictures, description and the parameters table. price is the price the buyer pays: VAT included, as the page shows it. The prices of the shop's pages include the Czech VAT rate (21 percent) and do not change with the delivery country: the pages have no country choice, and the shop's terms say its prices include VAT, with no rate per country. The price without VAT ("ohne MwSt.") is in price_without_vat only: only a business with a valid EU VAT number outside the Czech Republic pays it, after the shop checks the number. Some comparators show that lower price as if it were the shop price: do not compare it with the prices of other shops. The product page shows no shipping cost and no delivery date, so shipping_price and delivery are null: the shop gives its shipping costs only in its checkout, after the buyer selects the country (its page "Versand und Zahlungen" says from 2.90 EUR to a parcel point and from 5.90 EUR to the home in the EU, 2 working days to Germany). The shop sells each stick mode, radio version and colour as a product of its own, with its own link and article number, so options is empty: search for the other versions with search-products. A link that is not a product page of the shop is refused.

### How do I automatically get HobbyDrone.cz product on hobbydrone.cz?

Ask an AI agent connected to Reduck to run reduck/hobbydrone.cz/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hobbydrone.cz/get-product

### Is there a hobbydrone.cz API to get HobbyDrone.cz product?

You do not need one. "Get HobbyDrone.cz product" drives the real hobbydrone.cz pages in a browser, so it works whether or not hobbydrone.cz offers an API for this.

### What information do I need to provide?

Required: url. Optional: currency.

### What does it return?

It returns sku, url, name, brand, price, badges, images, rating, options, reviews, currency, delivery, discount, condition, breadcrumb, list_price, parameters, price_text, description, availability, review_count, requested_url, shipping_price, rating_breakdown, availability_note, price_without_vat, price_without_vat_text.

### Do I need to be logged in to hobbydrone.cz?

No. It only uses pages of hobbydrone.cz that are reachable without signing in.

### Does it change anything on hobbydrone.cz, or only read data?

It only reads. It looks things up on hobbydrone.cz and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/hobbydrone.cz/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hobbydrone.cz/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/hobbydrone.cz/get-product
