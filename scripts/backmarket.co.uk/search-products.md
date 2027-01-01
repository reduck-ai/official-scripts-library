# Search Back Market UK products

Automatically search Back Market UK products on backmarket.co.uk. Searches the products of Back Market UK (backmarket.co.uk) for a query, with the sort of the site (best sellers, price low to high, price high to low), its filters (brand, model, condition, storage, colour, release year, shipping time and more) and a price range in pounds, one page of up to 31 at a time. Each item has its product id, name, variant, brand, category, condition, starting price in GBP, the price new the card strikes through, the coupon that lowers it (a discount taken off at checkout, or a code of the site's banner for its category), price drop with its last lowest price, badges, rating, review count, stock, seller id, warranty, picture, product page link and model page link. The cards show no delivery: get-product gives it. Returns the total, the page count, the banner promotions and the filters with their values and counts for this search; pass a value back in refinements. A search with no match returns items empty.

- Site: backmarket.co.uk
- Address: `reduck/backmarket.co.uk/search-products`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/backmarket.co.uk/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/backmarket.co.uk/search-products
```

## Input

- `query` (string, required): Words to search, as typed in the search box of Back Market UK, for example iPhone 13.
- `page` (integer, optional): Page of results, from 1, of limit products each.
- `sort` (string, optional): Sort of the site: bestsellers (Best sellers, its default), price_asc (price low to high) or price_desc (price high to low).
- `limit` (integer, optional): Products per page (31 on the site). page counts pages of this size.
- `price_max` (number, optional): Maximum price, in pounds.
- `price_min` (number, optional): Minimum price, in pounds.
- `refinements` (array, optional): Filters as group:value, taken from the value of refinements options of an earlier call (for example backbox_grade:10 Excellent, storage:128 GB). Values of one group are combined with OR, groups with AND, as the site does.

## Output

- `url` (string, required)
- `items` (array, required)
- `query` (string, required)
- `refinements` (array, required)
- `has_next_page` (boolean, required)
- `page` (integer, optional)
- `sort` (string | null, optional)
- `page_count` (number | null, optional)
- `promotions` (array, optional)
- `total_results` (number | null, optional): Products that match, on all pages.

## FAQ

### What does "Search Back Market UK products" do?

Searches the products of Back Market UK (backmarket.co.uk) for a query, with the sort of the site (best sellers, price low to high, price high to low), its filters (brand, model, condition, storage, colour, release year, shipping time and more) and a price range in pounds, one page of up to 31 at a time. Each item has its product id, name, variant, brand, category, condition, starting price in GBP, the price new the card strikes through, the coupon that lowers it (a discount taken off at checkout, or a code of the site's banner for its category), price drop with its last lowest price, badges, rating, review count, stock, seller id, warranty, picture, product page link and model page link. The cards show no delivery: get-product gives it. Returns the total, the page count, the banner promotions and the filters with their values and counts for this search; pass a value back in refinements. A search with no match returns items empty.

### How do I automatically search Back Market UK products on backmarket.co.uk?

Ask an AI agent connected to Reduck to run reduck/backmarket.co.uk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backmarket.co.uk/search-products

### Is there a backmarket.co.uk API to search Back Market UK products?

You do not need one. "Search Back Market UK products" drives the real backmarket.co.uk pages in a browser, so it works whether or not backmarket.co.uk offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, price_max, price_min, refinements.

### What does it return?

It returns url, page, sort, items, query, page_count, promotions, refinements, has_next_page, total_results.

### Do I need to be logged in to backmarket.co.uk?

No. It only uses pages of backmarket.co.uk that are reachable without signing in.

### Does it change anything on backmarket.co.uk, or only read data?

It only reads. It looks things up on backmarket.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/backmarket.co.uk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backmarket.co.uk/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/backmarket.co.uk/search-products
