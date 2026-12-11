# Search HobbyDrone.cz products

Automatically search HobbyDrone.cz products on hobbydrone.cz. Search the German store of HobbyDrone.cz, a Czech FPV, drone and RC shop that ships to all EU countries, by free text. Returns one page of 24 results as the shop lists them, with has_next_page. Each item has its url (the input of get-product), name, sku (the shop's article number, whose end tells the stick mode and the radio version, for example "-M2" or "-LBT"), price, price_without_vat, list_price and discount when the item is reduced, availability as the shop writes it ("Auf Lager (>5 St)", "Ausverkauft", "Derzeit nicht verfügbar", "Produktion abgeschlossen"), condition ("Geöffnete Box" for an open-box item, "Vorführgerät" for a demo unit), badges ("Sale", "Neu") and its picture. price is the price the buyer pays: VAT included, as the page shows it. The prices of the shop's pages include the Czech VAT rate (21 percent) and do not change with the delivery country: the pages have no country choice, and the shop's terms say its prices include VAT, with no rate per country. The price without VAT ("ohne MwSt.") is in price_without_vat only: only a business with a valid EU VAT number outside the Czech Republic pays it, after the shop checks the number. Some comparators show that lower price as if it were the shop price: do not compare it with the prices of other shops. The search page shows no rating and no shipping cost, so rating, review_count, shipping_price and delivery are always null here: get-product reads the rating, and the shop gives its shipping costs only in its checkout (its page "Versand und Zahlungen" says from 2.90 EUR to a parcel point and from 5.90 EUR to the home in the EU). The shop sells each stick mode, radio version and colour as a product of its own. Its search has no filter and no sort. A search that finds nothing returns items empty.

- Site: hobbydrone.cz
- Address: `reduck/hobbydrone.cz/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/hobbydrone.cz/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/hobbydrone.cz/search-products
```

## Input

- `query` (string, required): Free-text search, for example "radiomaster pocket" or an article number.
- `page` (integer, optional): Result page, 24 results a page. has_next_page says when to stop.
- `currency` (string, optional): The currency the shop shows its prices in. The shop offers EUR, CZK and PLN.

## Output

- `url` (string, required): The search page of the shop.
- `page` (integer, required)
- `items` (array, required): The results in the order of the page. Empty when the shop finds nothing.
- `query` (string, required)
- `currency` (string, required): ISO 4217 code of every price in this result.
- `has_next_page` (boolean, required): True when the shop offers more results after this page.

## FAQ

### What does "Search HobbyDrone.cz products" do?

Search the German store of HobbyDrone.cz, a Czech FPV, drone and RC shop that ships to all EU countries, by free text. Returns one page of 24 results as the shop lists them, with has_next_page. Each item has its url (the input of get-product), name, sku (the shop's article number, whose end tells the stick mode and the radio version, for example "-M2" or "-LBT"), price, price_without_vat, list_price and discount when the item is reduced, availability as the shop writes it ("Auf Lager (>5 St)", "Ausverkauft", "Derzeit nicht verfügbar", "Produktion abgeschlossen"), condition ("Geöffnete Box" for an open-box item, "Vorführgerät" for a demo unit), badges ("Sale", "Neu") and its picture. price is the price the buyer pays: VAT included, as the page shows it. The prices of the shop's pages include the Czech VAT rate (21 percent) and do not change with the delivery country: the pages have no country choice, and the shop's terms say its prices include VAT, with no rate per country. The price without VAT ("ohne MwSt.") is in price_without_vat only: only a business with a valid EU VAT number outside the Czech Republic pays it, after the shop checks the number. Some comparators show that lower price as if it were the shop price: do not compare it with the prices of other shops. The search page shows no rating and no shipping cost, so rating, review_count, shipping_price and delivery are always null here: get-product reads the rating, and the shop gives its shipping costs only in its checkout (its page "Versand und Zahlungen" says from 2.90 EUR to a parcel point and from 5.90 EUR to the home in the EU). The shop sells each stick mode, radio version and colour as a product of its own. Its search has no filter and no sort. A search that finds nothing returns items empty.

### How do I automatically search HobbyDrone.cz products on hobbydrone.cz?

Ask an AI agent connected to Reduck to run reduck/hobbydrone.cz/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hobbydrone.cz/search-products

### Is there a hobbydrone.cz API to search HobbyDrone.cz products?

You do not need one. "Search HobbyDrone.cz products" drives the real hobbydrone.cz pages in a browser, so it works whether or not hobbydrone.cz offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, currency.

### What does it return?

It returns url, page, items, query, currency, has_next_page.

### Do I need to be logged in to hobbydrone.cz?

No. It only uses pages of hobbydrone.cz that are reachable without signing in.

### Does it change anything on hobbydrone.cz, or only read data?

It only reads. It looks things up on hobbydrone.cz and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/hobbydrone.cz/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hobbydrone.cz/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/hobbydrone.cz/search-products
