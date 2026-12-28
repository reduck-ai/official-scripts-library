# Search Coop.se products

Automatically search Coop.se products on coop.se. Search the Coop online grocery store (coop.se) by free text, 24 products a page, with its brand and label filters. Each product has its EAN id, name, brand, package size, URL, price in SEK, the ordinary price and the offer when one runs (its label as the card writes it, such as "2 för 30 kr", the number to buy, and whether it is for members only), comparative price, labels, category and picture. Prices are those of the assortment the page names in ships_to (by default home delivery in Stockholm). total is the number of matches; an empty list means Coop found nothing. Coop shows no rating and no delivery line on its cards: those fields are null.

- Site: coop.se
- Address: `reduck/coop.se/search-products`
- Updated: 2026-12-26 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/coop.se/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/coop.se/search-products
```

## Input

- `query` (string, required): Free-text search, in Swedish (e.g. mjölk).
- `page` (integer, optional): Result page, 24 products a page. has_next_page says when to stop.
- `brands` (array, optional): Brands to keep, as the Varumärke filter names them (values from filters.brands).
- `labels` (array, optional): Labels to keep, as the Märkning filter names them (e.g. KRAV, Ekologiskt; values from filters.labels).
- `zipCode` (string, optional): A Swedish postcode (41101) to show the assortment and prices of the store that delivers there. Default: home delivery in Stockholm.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer, required)
- `filters` (object, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `ships_to` (string | null, optional)

## FAQ

### What does "Search Coop.se products" do?

Search the Coop online grocery store (coop.se) by free text, 24 products a page, with its brand and label filters. Each product has its EAN id, name, brand, package size, URL, price in SEK, the ordinary price and the offer when one runs (its label as the card writes it, such as "2 för 30 kr", the number to buy, and whether it is for members only), comparative price, labels, category and picture. Prices are those of the assortment the page names in ships_to (by default home delivery in Stockholm). total is the number of matches; an empty list means Coop found nothing. Coop shows no rating and no delivery line on its cards: those fields are null.

### How do I automatically search Coop.se products on coop.se?

Ask an AI agent connected to Reduck to run reduck/coop.se/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coop.se/search-products

### Is there a coop.se API to search Coop.se products?

You do not need one. "Search Coop.se products" drives the real coop.se pages in a browser, so it works whether or not coop.se offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, brands, labels, zipCode.

### What does it return?

It returns page, items, query, total, filters, currency, ships_to, has_next_page.

### Do I need to be logged in to coop.se?

No. It only uses pages of coop.se that are reachable without signing in.

### Does it change anything on coop.se, or only read data?

It only reads. It looks things up on coop.se and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/coop.se/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coop.se/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/coop.se/search-products
