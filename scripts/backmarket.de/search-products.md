# Search Back Market Germany products

Automatically search Back Market Germany products on backmarket.de. Searches the products of Back Market Germany (backmarket.de) for a query, with the sort of the site (Beliebtheit, price low to high, price high to low), its filters (brand, model, condition, storage, color, release year, shipping time, warranty and more) and a price range in EUR, one page of up to 31 at a time. Each item has its product id, offer id, name, variant, brand, category, the starting price in EUR, the coupon that lowers it (a discount at checkout, or a code of the site's banner for its category), the price when new, condition grade, seller id, warranty, rating, review count, stock, its deals (price drop with the last lowest price, a campaign discount with its code), badges, picture, product page link and model page link. Returns the total, the page count, the promotions of the site's banner and the filters with their values and counts for this search; pass a value back in refinements. A search with no match returns items empty.

- Site: backmarket.de
- Address: `reduck/backmarket.de/search-products`
- Updated: 2026-12-28 (v6)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/backmarket.de/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/backmarket.de/search-products
```

## Input

- `query` (string, required): Words to search, as typed in the search box of Back Market Germany, for example iPhone 13 or Hülle iPhone.
- `page` (integer, optional): Page of results, from 1, of limit products each.
- `sort` (string, optional): Sort of the site: bestsellers (Beliebtheit, its default), price_asc (Preis aufsteigend) or price_desc (Preis absteigend).
- `limit` (integer, optional): Products per page, as the site pages them (31 on the site). page counts pages of this size.
- `price_max` (number, optional): Maximum price, in euros.
- `price_min` (number, optional): Minimum price, in euros.
- `refinements` (array, optional): Filters as group:value, taken from the value of refinements options of an earlier call (for example backbox_grade:10 Hervorragend, brand:0 Apple, storage:128 GB). Values of one group are combined with OR, groups with AND, as the site does.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `refinements` (array, required)
- `has_next_page` (boolean, required)
- `sort` (string | null, optional)
- `page_count` (integer | null, optional)
- `promotions` (array, optional): The promotions of the banner on top of the page, in the site's words. One can be for some products only, as its text says.
- `total_results` (integer | null, optional): Number of products the site found for the search and filters, over all its pages.

## FAQ

### What does "Search Back Market Germany products" do?

Searches the products of Back Market Germany (backmarket.de) for a query, with the sort of the site (Beliebtheit, price low to high, price high to low), its filters (brand, model, condition, storage, color, release year, shipping time, warranty and more) and a price range in EUR, one page of up to 31 at a time. Each item has its product id, offer id, name, variant, brand, category, the starting price in EUR, the coupon that lowers it (a discount at checkout, or a code of the site's banner for its category), the price when new, condition grade, seller id, warranty, rating, review count, stock, its deals (price drop with the last lowest price, a campaign discount with its code), badges, picture, product page link and model page link. Returns the total, the page count, the promotions of the site's banner and the filters with their values and counts for this search; pass a value back in refinements. A search with no match returns items empty.

### How do I automatically search Back Market Germany products on backmarket.de?

Ask an AI agent connected to Reduck to run reduck/backmarket.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backmarket.de/search-products

### Is there a backmarket.de API to search Back Market Germany products?

You do not need one. "Search Back Market Germany products" drives the real backmarket.de pages in a browser, so it works whether or not backmarket.de offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, price_max, price_min, refinements.

### What does it return?

It returns url, page, sort, items, query, page_count, promotions, refinements, has_next_page, total_results.

### Do I need to be logged in to backmarket.de?

No. It only uses pages of backmarket.de that are reachable without signing in.

### Does it change anything on backmarket.de, or only read data?

It only reads. It looks things up on backmarket.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/backmarket.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backmarket.de/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/backmarket.de/search-products
