# Search Albert Heijn Belgium (ah.be) products

Automatically search Albert Heijn Belgium (ah.be) products on ah.be. Search the Belgian Albert Heijn webshop (ah.be) by free text. Returns one page of up to 40 products as the results page lists them, sponsored ones included: id, URL, name, brand, price in euros, coupon, the struck-through price and the Bonus deal (its label such as "2 voor 5.50" or "1+1 gratis", and its period such as "vanaf maandag" when the deal has not started yet) when the product is in the Bonus, pack size, images, whether it can be ordered online and its stock label. price is what one costs; coupon is what the shopper must do to pay less, in the card's words: buy several ("2 voor 5.50", "1+1 gratis"). It is null when the discount is already in price. delivery is the free delivery offer of the product with its minimum ("gratis levering bij 15 euro"), null when it has none. Also returns the total count, has_next_page, the sort options and every filter of the page with its values and counts (pass them back as filters, name:value, or bonus for Bonus products only). For a query with no exact match ah.be still shows its closest products, and the script returns them. Prices are the national webshop prices; ah.be shows no rating or delivery price on its results, so those fields are null.

- Site: ah.be
- Address: `reduck/ah.be/search-products`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ah.be/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ah.be/search-products
```

## Input

- `query` (string, required): Free-text search, e.g. "halfvolle melk".
- `page` (integer, optional): Result page, up to 40 products each. has_next_page says when to stop.
- `sort` (string, optional): Sort order, as sort_options lists them. Default: relevance.
- `bonus` (boolean, optional): Only products that are in the Bonus (on offer), this week or announced for the next.
- `filters` (array, optional): Filters of the results page, each as name:value from facets of an earlier search, e.g. "Dieet:biologisch", "Merk:ah", "Prijs:[100,200)" (price in cents).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `facets` (array, required)
- `currency` (string, required)
- `sort_options` (array, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)

## FAQ

### What does "Search Albert Heijn Belgium (ah.be) products" do?

Search the Belgian Albert Heijn webshop (ah.be) by free text. Returns one page of up to 40 products as the results page lists them, sponsored ones included: id, URL, name, brand, price in euros, coupon, the struck-through price and the Bonus deal (its label such as "2 voor 5.50" or "1+1 gratis", and its period such as "vanaf maandag" when the deal has not started yet) when the product is in the Bonus, pack size, images, whether it can be ordered online and its stock label. price is what one costs; coupon is what the shopper must do to pay less, in the card's words: buy several ("2 voor 5.50", "1+1 gratis"). It is null when the discount is already in price. delivery is the free delivery offer of the product with its minimum ("gratis levering bij 15 euro"), null when it has none. Also returns the total count, has_next_page, the sort options and every filter of the page with its values and counts (pass them back as filters, name:value, or bonus for Bonus products only). For a query with no exact match ah.be still shows its closest products, and the script returns them. Prices are the national webshop prices; ah.be shows no rating or delivery price on its results, so those fields are null.

### How do I automatically search Albert Heijn Belgium (ah.be) products on ah.be?

Ask an AI agent connected to Reduck to run reduck/ah.be/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ah.be/search-products

### Is there a ah.be API to search Albert Heijn Belgium (ah.be) products?

You do not need one. "Search Albert Heijn Belgium (ah.be) products" drives the real ah.be pages in a browser, so it works whether or not ah.be offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, bonus, filters.

### What does it return?

It returns url, page, items, query, facets, currency, sort_options, has_next_page, total_results.

### Do I need to be logged in to ah.be?

No. It only uses pages of ah.be that are reachable without signing in.

### Does it change anything on ah.be, or only read data?

It only reads. It looks things up on ah.be and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ah.be/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ah.be/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ah.be/search-products
