# Search ASUS eShop products (EU)

Automatically search ASUS eShop products (EU) on estore.asus.com. Search the products of the ASUS eShop of one EU country (estore.asus.com), where ASUS sells each exact configuration of a model under its part number: nl, de, fr, it, es, be-nl, be-fr, pt, fi, pl, se, dk, cz or hu. Returns one page of 12 results in items: product id, part number (sku), name, URL, image, price and the higher price the card shows beside it (regular or recommended price) with the text the page shows, currency, the price label (for example "starting at" for a product with several configurations), the options a configurable product offers, and the store's button; plus the total count, has_next_page, the filters the page offers with their counts, and related searches. A search by part number (90NB17E1-M002N0) finds that configuration; a search by model name with its suffix (H7606WX-SE003X) finds nothing, so search by model (ProArt P16) and read the configurations with get-product. The cards show no stock, delivery or rating: those fields are null. A query with no match returns items empty.

- Site: estore.asus.com
- Address: `reduck/estore.asus.com/search-products`
- Updated: 2026-12-10 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/estore.asus.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/estore.asus.com/search-products
```

## Input

- `query` (string, required): Free-text search: a model (ProArt P16), a product name, or a part number (90NB17E1-M002N0).
- `country` (string, required): The ASUS eShop to search, by the code of its country: nl (Netherlands), de (Germany), fr (France), it (Italy), es (Spain), be-nl and be-fr (Belgium, in Dutch or in French), pt (Portugal), fi (Finland), pl (Poland), se (Sweden), dk (Denmark), cz (Czech Republic), hu (Hungary). Prices, currency and offers are those of that store.
- `page` (integer, optional): Result page, 12 products each. has_next_page says when to stop.
- `sort` (string, optional): The sort the store offers: relevance (default), price or name.
- `category` (string, optional): A value of the filter whose param is cat, from filters.
- `direction` (string, optional): The direction of the sort: asc or desc. Omit for the store's default.
- `single_purchase` (boolean, optional): The store's Single purchasable filter: true keeps the products sold on their own, false the others.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `country` (string, required)
- `filters` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_count` (integer | null, optional)
- `related_searches` (array, optional)

## FAQ

### What does "Search ASUS eShop products (EU)" do?

Search the products of the ASUS eShop of one EU country (estore.asus.com), where ASUS sells each exact configuration of a model under its part number: nl, de, fr, it, es, be-nl, be-fr, pt, fi, pl, se, dk, cz or hu. Returns one page of 12 results in items: product id, part number (sku), name, URL, image, price and the higher price the card shows beside it (regular or recommended price) with the text the page shows, currency, the price label (for example "starting at" for a product with several configurations), the options a configurable product offers, and the store's button; plus the total count, has_next_page, the filters the page offers with their counts, and related searches. A search by part number (90NB17E1-M002N0) finds that configuration; a search by model name with its suffix (H7606WX-SE003X) finds nothing, so search by model (ProArt P16) and read the configurations with get-product. The cards show no stock, delivery or rating: those fields are null. A query with no match returns items empty.

### How do I automatically search ASUS eShop products (EU) on estore.asus.com?

Ask an AI agent connected to Reduck to run reduck/estore.asus.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/estore.asus.com/search-products

### Is there a estore.asus.com API to search ASUS eShop products (EU)?

You do not need one. "Search ASUS eShop products (EU)" drives the real estore.asus.com pages in a browser, so it works whether or not estore.asus.com offers an API for this.

### What information do I need to provide?

Required: query, country. Optional: page, sort, category, direction, single_purchase.

### What does it return?

It returns url, page, items, query, country, filters, currency, total_count, has_next_page, related_searches.

### Do I need to be logged in to estore.asus.com?

No. It only uses pages of estore.asus.com that are reachable without signing in.

### Does it change anything on estore.asus.com, or only read data?

It only reads. It looks things up on estore.asus.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/estore.asus.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/estore.asus.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/estore.asus.com/search-products
