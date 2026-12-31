# Search Caseking products

Automatically search Caseking products on caseking.de. Search caseking.de, the German PC hardware shop, by free text, with its sort orders and its pages of 40 results. Returns the query, page, url, currency (EUR), total_results, has_next_page and items: each with its id (the Caseking article number that Get Caseking product takes), name, url, price, list_price (the struck-through price of a reduced item), coupon (a voucher or code that the card shows, null when it shows none), availability as the card writes it (Auf Lager, Vorbestellung with its date), rating, review_count, images, badges (Spare 9%, Neu, Topseller), brand and short description. country sets the delivery country, from those Caseking delivers to: prices then hold that country's VAT. Caseking takes a country only with an item in the cart, so the run puts one in, then takes it out again. ships_to names the country the prices are for, Germany by default. When a query names a category (rtx 5080), Caseking opens that category page instead of results: the items are then that page's products and url is its address. A query with no match returns an empty list.

- Site: caseking.de
- Address: `reduck/caseking.de/search-products`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/caseking.de/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/caseking.de/search-products
```

## Input

- `query` (string, required): Free-text search query, as typed in Caseking's search box.
- `page` (integer, optional): Result page, 40 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: Best Results (Beste Ergebnisse, the default), Price Ascending, Price Descending, Availability, New items (Neuheiten), TopSellers, name-az, name-za.
- `country` (string, optional): The country to deliver to, as a code (NL, AT, FR), from the list of delivery countries (Lieferland) in Caseking's cart. Prices then hold that country's VAT. Default: the country Caseking sets, Germany. A country it does not deliver to fails with the list of those it does.

## Output

- `url` (string, required): The address of the page read: the search, or the category page Caseking opened for the query.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): ISO 4217 code of every price: EUR.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, optional): The count of results the page states. Null when it states none.

## FAQ

### What does "Search Caseking products" do?

Search caseking.de, the German PC hardware shop, by free text, with its sort orders and its pages of 40 results. Returns the query, page, url, currency (EUR), total_results, has_next_page and items: each with its id (the Caseking article number that Get Caseking product takes), name, url, price, list_price (the struck-through price of a reduced item), coupon (a voucher or code that the card shows, null when it shows none), availability as the card writes it (Auf Lager, Vorbestellung with its date), rating, review_count, images, badges (Spare 9%, Neu, Topseller), brand and short description. country sets the delivery country, from those Caseking delivers to: prices then hold that country's VAT. Caseking takes a country only with an item in the cart, so the run puts one in, then takes it out again. ships_to names the country the prices are for, Germany by default. When a query names a category (rtx 5080), Caseking opens that category page instead of results: the items are then that page's products and url is its address. A query with no match returns an empty list.

### How do I automatically search Caseking products on caseking.de?

Ask an AI agent connected to Reduck to run reduck/caseking.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/caseking.de/search-products

### Is there a caseking.de API to search Caseking products?

You do not need one. "Search Caseking products" drives the real caseking.de pages in a browser, so it works whether or not caseking.de offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, country.

### What does it return?

It returns url, page, items, query, currency, has_next_page, total_results.

### Do I need to be logged in to caseking.de?

No. It only uses pages of caseking.de that are reachable without signing in.

### Does it change anything on caseking.de, or only read data?

It only reads. It looks things up on caseking.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/caseking.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/caseking.de/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/caseking.de/search-products
