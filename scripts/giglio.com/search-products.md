# Search GIGLIO.COM products

Automatically search GIGLIO.COM products on giglio.com. Search GIGLIO.COM (Italian store) by free text, with the site's sort order and paging (120 products a page), for the shipping country you pick (country, a two-letter code; Italy when omitted): prices, currency and the products offered follow it. Returns the query, page, total_results as the site counts them, has_next_page, currency, ships_to (the shipping country as the site names it, e.g. "ITA - EUR") and items: product_id, url (which Get GIGLIO.COM product takes), brand, name, short name, price, list_price and discount when the card shows a reduced price, images, availability ("non disponibile" when the card says so), in_stock, badge (for example "Novità"), the sizes with their availability, and ships_to. GIGLIO.COM shows no rating, review count, condition or delivery on its cards: these fields are null. The site takes a country, not a postcode. A country the site does not ship to fails with cause "unsupported_country".

- Site: giglio.com
- Address: `reduck/giglio.com/search-products`
- Updated: 2026-12-25 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/giglio.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/giglio.com/search-products
```

## Input

- `query` (string, required): What to search for, e.g. "gucci borsa".
- `page` (integer, optional): Page of results, 120 products each.
- `sort` (string, optional): Sort order: relevance (the site's default), lowest price, highest price, latest arrivals, or highest discount.
- `country` (string, optional): The country to ship to, as a two-letter code ("DE", "US"), as the site's shipping-country picker sets it: prices, currency and the products offered follow it. Italy when omitted. A country the site does not ship to fails with cause "unsupported_country".

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `url` (string, optional)
- `currency` (string | null, optional)
- `ships_to` (string | null, optional)
- `has_next_page` (boolean, optional)
- `total_results` (integer | null, optional)
- `total_results_text` (string | null, optional)

## FAQ

### What does "Search GIGLIO.COM products" do?

Search GIGLIO.COM (Italian store) by free text, with the site's sort order and paging (120 products a page), for the shipping country you pick (country, a two-letter code; Italy when omitted): prices, currency and the products offered follow it. Returns the query, page, total_results as the site counts them, has_next_page, currency, ships_to (the shipping country as the site names it, e.g. "ITA - EUR") and items: product_id, url (which Get GIGLIO.COM product takes), brand, name, short name, price, list_price and discount when the card shows a reduced price, images, availability ("non disponibile" when the card says so), in_stock, badge (for example "Novità"), the sizes with their availability, and ships_to. GIGLIO.COM shows no rating, review count, condition or delivery on its cards: these fields are null. The site takes a country, not a postcode. A country the site does not ship to fails with cause "unsupported_country".

### How do I automatically search GIGLIO.COM products on giglio.com?

Ask an AI agent connected to Reduck to run reduck/giglio.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/giglio.com/search-products

### Is there a giglio.com API to search GIGLIO.COM products?

You do not need one. "Search GIGLIO.COM products" drives the real giglio.com pages in a browser, so it works whether or not giglio.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, country.

### What does it return?

It returns url, page, items, query, currency, ships_to, has_next_page, total_results, total_results_text.

### Do I need to be logged in to giglio.com?

No. It only uses pages of giglio.com that are reachable without signing in.

### Does it change anything on giglio.com, or only read data?

It only reads. It looks things up on giglio.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/giglio.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/giglio.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/giglio.com/search-products
