# Search Back Market US products

Automatically search Back Market US products on backmarket.com. Searches the refurbished products of Back Market US (backmarket.com/en-us) for a query, with the sort of the site (bestsellers, price low to high, price high to low), its filters (condition, brand, model, storage, color, carrier, release year, shipping time and more), a price range and a ZIP code, one page of 31 at a time. Each item has its name, variant, brand, category, condition, starting refurbished price, the price new the card strikes through, the coupon that lowers the price (a discount taken off at checkout, with its code), price drop with its last lowest price, badges, rating, review count, stock, picture, product URL and model URL. The cards show no delivery: get-product gives it. Returns the total, the page count and the filters with their values and counts for this search; pass a value back in refinements. A search with no match returns items empty.

- Site: backmarket.com
- Address: `reduck/backmarket.com/search-products`
- Updated: 2026-12-28 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/backmarket.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/backmarket.com/search-products
```

## Input

- `query` (string, required): Words to search, as typed in the search box of Back Market US.
- `page` (integer, optional): Page of results, from 1, of limit products each.
- `sort` (string, optional): Sort of the site: bestsellers (its default), price_asc (low to high) or price_desc (high to low).
- `limit` (integer, optional): Products per page, as the site pages them (31 on the site). page counts pages of this size.
- `zipCode` (string, optional): ZIP code of the United States to deliver to, for example 10001, set as the site's delivery picker does. The search cards show no delivery: get-product gives it for the same ZIP code.
- `price_max` (number, optional): Maximum refurbished price, in US dollars.
- `price_min` (number, optional): Minimum refurbished price, in US dollars.
- `refinements` (array, optional): Filters as group:value, taken from the value of refinements options of an earlier call (for example backbox_grade:10 Excellent, brand:0 Apple, storage:128 GB). Values of one group are combined with OR, groups with AND, as the site does.

## Output

- `url` (string, required)
- `items` (array, required)
- `query` (string, required)
- `refinements` (array, required)
- `has_next_page` (boolean, required)
- `page` (integer, optional)
- `sort` (string | null, optional)
- `page_count` (number | null, optional)
- `total_results` (number | null, optional): Products that match, on all pages.

## FAQ

### What does "Search Back Market US products" do?

Searches the refurbished products of Back Market US (backmarket.com/en-us) for a query, with the sort of the site (bestsellers, price low to high, price high to low), its filters (condition, brand, model, storage, color, carrier, release year, shipping time and more), a price range and a ZIP code, one page of 31 at a time. Each item has its name, variant, brand, category, condition, starting refurbished price, the price new the card strikes through, the coupon that lowers the price (a discount taken off at checkout, with its code), price drop with its last lowest price, badges, rating, review count, stock, picture, product URL and model URL. The cards show no delivery: get-product gives it. Returns the total, the page count and the filters with their values and counts for this search; pass a value back in refinements. A search with no match returns items empty.

### How do I automatically search Back Market US products on backmarket.com?

Ask an AI agent connected to Reduck to run reduck/backmarket.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backmarket.com/search-products

### Is there a backmarket.com API to search Back Market US products?

You do not need one. "Search Back Market US products" drives the real backmarket.com pages in a browser, so it works whether or not backmarket.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, zipCode, price_max, price_min, refinements.

### What does it return?

It returns url, page, sort, items, query, page_count, refinements, has_next_page, total_results.

### Do I need to be logged in to backmarket.com?

No. It only uses pages of backmarket.com that are reachable without signing in.

### Does it change anything on backmarket.com, or only read data?

It only reads. It looks things up on backmarket.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/backmarket.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backmarket.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/backmarket.com/search-products
