# Search Bureau Vallée products

Automatically search Bureau Vallée products on bureau-vallee.fr. Search Bureau Vallée France (bureau-vallee.fr: office supplies, paper, ink cartridges, printers, furniture) by free text or product reference, 20 products a page, with the site's sort orders, a price range and the filters it offers for the search. For each product: its reference, link, name, brand, price in euros with taxes, struck-through price, recommended price, the volume price or promotion to claim (coupon), badges, picture, rating, review count, colours, and the delivery line. Pass a French postcode as zipCode to get the prices, stock, delivery and pickup of the Bureau Vallée store nearest to it, named in ships_to; without it, those of the web store. Also returns the total, the page count, has_next_page and the filters with the string to pass back. A card shows no delivery price: delivery is free from a basket amount only. Bureau Vallée answers a query it only knows in part with the products that match some of its words. A search with no match, or a page past the last one, returns an empty list. A postcode the site does not know fails with an error that says so. Texts are in French.

- Site: bureau-vallee.fr
- Address: `reduck/bureau-vallee.fr/search-products`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bureau-vallee.fr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bureau-vallee.fr/search-products
```

## Input

- `query` (string, required): Free-text search, in French, for example ramette papier a4, or a product reference.
- `page` (integer, optional): Result page, starting at 1. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the site: default (best sellers), review_summary_desc (best customer reviews), avg_price_asc (price, low to high), avg_price_desc (price, high to low).
- `filters` (array, optional): Filters of the site as name=value, taken from filters of an earlier call for the same query, for example option_text_cnet_brand=Rapid (a brand) or categs_names=Papier blanc (a category). Different names all apply.
- `zipCode` (string, optional): A French postcode, for example 69003: prices, stock, delivery and pickup are those of the store nearest to it. Without it, those of the web store.
- `price_max` (number, optional): Maximum price in euros, taxes included.
- `price_min` (number, optional): Minimum price in euros, taxes included.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `currency` (string, required)
- `page_count` (integer | null, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)
- `price_range` (object | null, optional): The lowest and highest price of the results, in euros.

## FAQ

### What does "Search Bureau Vallée products" do?

Search Bureau Vallée France (bureau-vallee.fr: office supplies, paper, ink cartridges, printers, furniture) by free text or product reference, 20 products a page, with the site's sort orders, a price range and the filters it offers for the search. For each product: its reference, link, name, brand, price in euros with taxes, struck-through price, recommended price, the volume price or promotion to claim (coupon), badges, picture, rating, review count, colours, and the delivery line. Pass a French postcode as zipCode to get the prices, stock, delivery and pickup of the Bureau Vallée store nearest to it, named in ships_to; without it, those of the web store. Also returns the total, the page count, has_next_page and the filters with the string to pass back. A card shows no delivery price: delivery is free from a basket amount only. Bureau Vallée answers a query it only knows in part with the products that match some of its words. A search with no match, or a page past the last one, returns an empty list. A postcode the site does not know fails with an error that says so. Texts are in French.

### How do I automatically search Bureau Vallée products on bureau-vallee.fr?

Ask an AI agent connected to Reduck to run reduck/bureau-vallee.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bureau-vallee.fr/search-products

### Is there a bureau-vallee.fr API to search Bureau Vallée products?

You do not need one. "Search Bureau Vallée products" drives the real bureau-vallee.fr pages in a browser, so it works whether or not bureau-vallee.fr offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, zipCode, price_max, price_min.

### What does it return?

It returns url, page, items, query, filters, currency, page_count, price_range, has_next_page, total_results.

### Do I need to be logged in to bureau-vallee.fr?

No. It only uses pages of bureau-vallee.fr that are reachable without signing in.

### Does it change anything on bureau-vallee.fr, or only read data?

It only reads. It looks things up on bureau-vallee.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bureau-vallee.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bureau-vallee.fr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bureau-vallee.fr/search-products
