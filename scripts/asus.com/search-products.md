# Search ASUS store products

Automatically search ASUS store products on asus.com. Search the products of the ASUS store of one country (asus.com) by free-text query, optionally within a product line and its category (values from filters, for example laptops / for-home). Set country to the shopper's country: us (default), uk, de, fr, nl, it, es, be-nl, be-fr, pt, fi, pl, se, dk, cz, hu or ro. Austria, Switzerland, Ireland and Norway have no ASUS store price. Prices, currency and offers are those of that country's store. Returns one page of 9 results in items: product id, name, URL, image, store price and regular price with the text the page shows, currency, the saving, in EU stores the lowest price of the 30 days before a promotion, the price label, deal label, badges, series, size, rating, review count and the store's button; plus the total count, has_next_page, and the product lines and categories the page offers for this query with their counts. The cards show no stock, delivery or condition: those fields are null. The site offers no sort. A query with no match returns items empty. Some products show no store price in a country: their price is null.

- Site: asus.com
- Address: `reduck/asus.com/search-products`
- Updated: 2026-12-10 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/asus.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/asus.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 9 products each. has_next_page says when to stop.
- `country` (string, optional): The ASUS store to read, by the code of its country site: us (United States), uk (United Kingdom), de (Germany), fr (France), nl (Netherlands), it (Italy), es (Spain), be-nl and be-fr (Belgium, in Dutch or in French), pt (Portugal), fi (Finland), pl (Poland), se (Sweden), dk (Denmark), cz (Czech Republic), hu (Hungary), ro (Romania). Pick the country of the shopper: prices, currency and offers are those of that store.
- `category` (string, optional): A category of that product line from filters (category), for example for-home. Needs product_line.
- `product_line` (string, optional): A product line from filters (product_line), for example laptops or displays-desktops.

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

## FAQ

### What does "Search ASUS store products" do?

Search the products of the ASUS store of one country (asus.com) by free-text query, optionally within a product line and its category (values from filters, for example laptops / for-home). Set country to the shopper's country: us (default), uk, de, fr, nl, it, es, be-nl, be-fr, pt, fi, pl, se, dk, cz, hu or ro. Austria, Switzerland, Ireland and Norway have no ASUS store price. Prices, currency and offers are those of that country's store. Returns one page of 9 results in items: product id, name, URL, image, store price and regular price with the text the page shows, currency, the saving, in EU stores the lowest price of the 30 days before a promotion, the price label, deal label, badges, series, size, rating, review count and the store's button; plus the total count, has_next_page, and the product lines and categories the page offers for this query with their counts. The cards show no stock, delivery or condition: those fields are null. The site offers no sort. A query with no match returns items empty. Some products show no store price in a country: their price is null.

### How do I automatically search ASUS store products on asus.com?

Ask an AI agent connected to Reduck to run reduck/asus.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asus.com/search-products

### Is there a asus.com API to search ASUS store products?

You do not need one. "Search ASUS store products" drives the real asus.com pages in a browser, so it works whether or not asus.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, country, category, product_line.

### What does it return?

It returns url, page, items, query, country, filters, currency, total_count, has_next_page.

### Do I need to be logged in to asus.com?

No. It only uses pages of asus.com that are reachable without signing in.

### Does it change anything on asus.com, or only read data?

It only reads. It looks things up on asus.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/asus.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asus.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/asus.com/search-products
