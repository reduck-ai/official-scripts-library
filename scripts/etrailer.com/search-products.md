# Search etrailer.com products

Automatically search etrailer.com products on etrailer.com. Search etrailer.com (towing, trailer, RV and vehicle parts, US store) and get one page of 24 products: name, URL, part number, price in USD, retail price when the card shows one, picture, stock line, rating and review count, plus the total result count. Optional sort (most popular, best match, price low to high or high to low, alphabetical) and page number. A search with no match returns an empty list; a query that the site answers with a product page returns that one product.

- Site: etrailer.com
- Address: `reduck/etrailer.com/search-products`
- Updated: 2026-12-25 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/etrailer.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/etrailer.com/search-products
```

## Input

- `query` (string, required): Search terms or a part number, as typed in etrailer's search box.
- `page` (integer, optional): Page of results, 24 per page.
- `sort` (string, optional): Rating is Most popular (the site's default), Match is Best match, PriceAscending and PriceDescending sort by price, Alphabetical by name. Omit for the site's default.
- `zipCode` (string, optional): A US ZIP code the shopper is at. Result cards show no delivery line; a product page answered for a part number gives its delivery estimate for this ZIP.

## Output

- `url` (string, required)
- `items` (array, required)
- `page` (integer, optional)
- `currency` (string | null, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search etrailer.com products" do?

Search etrailer.com (towing, trailer, RV and vehicle parts, US store) and get one page of 24 products: name, URL, part number, price in USD, retail price when the card shows one, picture, stock line, rating and review count, plus the total result count. Optional sort (most popular, best match, price low to high or high to low, alphabetical) and page number. A search with no match returns an empty list; a query that the site answers with a product page returns that one product.

### How do I automatically search etrailer.com products on etrailer.com?

Ask an AI agent connected to Reduck to run reduck/etrailer.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/etrailer.com/search-products

### Is there a etrailer.com API to search etrailer.com products?

You do not need one. "Search etrailer.com products" drives the real etrailer.com pages in a browser, so it works whether or not etrailer.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, zipCode.

### What does it return?

It returns url, page, items, currency, total_results.

### Do I need to be logged in to etrailer.com?

No. It only uses pages of etrailer.com that are reachable without signing in.

### Does it change anything on etrailer.com, or only read data?

It only reads. It looks things up on etrailer.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/etrailer.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/etrailer.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/etrailer.com/search-products
