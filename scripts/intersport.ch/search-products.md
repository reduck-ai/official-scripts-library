# Search INTERSPORT Switzerland products

Automatically search INTERSPORT Switzerland products on intersport.ch. Search the INTERSPORT Switzerland online shop (intersport.ch) by free text, with its sort (relevance, price ascending or descending), price range, brand and its Sale filter, in German or French. Returns one page of 24 results: total_results, has_next_page, currency (CHF) and items, each with its name as the card writes it (brand · name), brand, the card's gender and sport line, price, list_price (the struck-through price on a reduced item), badges (such as -30% and SALE), its picture, URL and id for Get INTERSPORT Switzerland product. Cards show no stock, rating or delivery: those fields are null. A search with no match returns an empty list.

- Site: intersport.ch
- Address: `reduck/intersport.ch/search-products`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/intersport.ch/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/intersport.ch/search-products
```

## Input

- `query` (string, required): Free-text search, e.g. "laufschuhe" or "On Cloudmonster".
- `page` (integer, optional): Result page, 24 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the site: relevance (default), price-ascending, price-descending.
- `brand` (string, optional): Brand as the site's brand filter names it, e.g. "On", "Nike", "adidas".
- `language` (string, optional): Language of the shop: de (German, default) or fr (French).
- `price_max` (number, optional): Maximum price in CHF.
- `price_min` (number, optional): Minimum price in CHF.
- `sale_only` (boolean, optional): Keep only the products of the site's Sale filter.

## Output

- `url` (string, required): The search page read.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): ISO code of every price: CHF.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): The result count the page shows.

## FAQ

### What does "Search INTERSPORT Switzerland products" do?

Search the INTERSPORT Switzerland online shop (intersport.ch) by free text, with its sort (relevance, price ascending or descending), price range, brand and its Sale filter, in German or French. Returns one page of 24 results: total_results, has_next_page, currency (CHF) and items, each with its name as the card writes it (brand · name), brand, the card's gender and sport line, price, list_price (the struck-through price on a reduced item), badges (such as -30% and SALE), its picture, URL and id for Get INTERSPORT Switzerland product. Cards show no stock, rating or delivery: those fields are null. A search with no match returns an empty list.

### How do I automatically search INTERSPORT Switzerland products on intersport.ch?

Ask an AI agent connected to Reduck to run reduck/intersport.ch/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/intersport.ch/search-products

### Is there a intersport.ch API to search INTERSPORT Switzerland products?

You do not need one. "Search INTERSPORT Switzerland products" drives the real intersport.ch pages in a browser, so it works whether or not intersport.ch offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, brand, language, price_max, price_min, sale_only.

### What does it return?

It returns url, page, items, query, currency, has_next_page, total_results.

### Do I need to be logged in to intersport.ch?

No. It only uses pages of intersport.ch that are reachable without signing in.

### Does it change anything on intersport.ch, or only read data?

It only reads. It looks things up on intersport.ch and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/intersport.ch/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/intersport.ch/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/intersport.ch/search-products
