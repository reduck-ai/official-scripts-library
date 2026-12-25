# Search CCC products

Automatically search CCC products on ccc.eu. Search the shoes, bags and accessories of CCC (ccc.eu) by free text, one page of 25, 50 or 100 at a time, with the sorts and filters of the site: price range, brand, colour, size and the others that a search lists in filters. Each item has its name, brand, colour, price and currency, the first price and the lowest price of the last 30 days when it is reduced, its badges (for example a discount in the cart) and pictures, and the id and URL that Get CCC product takes. country chooses the national shop, Poland by default: its language, assortment and currency follow, so write the query in the language of that shop. An EAN of 13 digits also works as a query. items is empty when nothing matches.

- Site: ccc.eu
- Address: `reduck/ccc.eu/search-products`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ccc.eu/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ccc.eu/search-products
```

## Input

- `query` (string, required): Free text, in the language of the shop ("sneakersy" in Poland), or a 13-digit EAN.
- `page` (integer, optional): The page of results. has_next_page says when to stop.
- `sort` (string, optional): Largest discount, newest, lowest price or highest price first. Omit for the site's own order.
- `country` (string, optional): The country to deliver to, which chooses the national shop: PL, CZ, RO, HU, SK, BG, HR, SI, RS or UA.
- `filters` (array, optional): Filters by the id of an option in filters of an earlier search, for example marka:adidas. For several options of one filter, join them with a hyphen: marka:adidas-puma.
- `page_size` (integer, optional): Products per page, as the site offers.
- `price_max` (integer, optional): Highest price, in the currency of the shop.
- `price_min` (integer, optional): Lowest price, in the currency of the shop.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `page_count` (integer, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "Search CCC products" do?

Search the shoes, bags and accessories of CCC (ccc.eu) by free text, one page of 25, 50 or 100 at a time, with the sorts and filters of the site: price range, brand, colour, size and the others that a search lists in filters. Each item has its name, brand, colour, price and currency, the first price and the lowest price of the last 30 days when it is reduced, its badges (for example a discount in the cart) and pictures, and the id and URL that Get CCC product takes. country chooses the national shop, Poland by default: its language, assortment and currency follow, so write the query in the language of that shop. An EAN of 13 digits also works as a query. items is empty when nothing matches.

### How do I automatically search CCC products on ccc.eu?

Ask an AI agent connected to Reduck to run reduck/ccc.eu/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ccc.eu/search-products

### Is there a ccc.eu API to search CCC products?

You do not need one. "Search CCC products" drives the real ccc.eu pages in a browser, so it works whether or not ccc.eu offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, country, filters, page_size, price_max, price_min.

### What does it return?

It returns url, page, items, query, filters, page_count, has_next_page, total_results.

### Do I need to be logged in to ccc.eu?

No. It only uses pages of ccc.eu that are reachable without signing in.

### Does it change anything on ccc.eu, or only read data?

It only reads. It looks things up on ccc.eu and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ccc.eu/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ccc.eu/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ccc.eu/search-products
