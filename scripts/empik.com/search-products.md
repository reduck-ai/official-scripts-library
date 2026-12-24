# Search Empik products

Automatically search Empik products on empik.com. Search empik.com (Poland) by free text, with Empik's sort, price range, page size and the filters of its left column (for example goodChoiceFacet=promocja, brandFacet=lego, mpShopIdFacet=0 for items sold by Empik). Returns one page of results in page order, sponsored ones included: id, URL, name, price in PLN, the struck price and its label (regular price or publisher's suggested price), the lowest price of the last 30 days, picture, rating, shipping line, delivery line, seller, author, category, format and badges. An empty list when Empik says nothing matches. has_next_page says whether Empik offers a next page.

- Site: empik.com
- Address: `reduck/empik.com/search-products`
- Updated: 2026-12-23 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/empik.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/empik.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page.
- `sort` (string, optional): Sort order: scoreDesc (relevance, the default), popularityDesc, priceAsc, priceDesc, biggestDiscount (percent), biggestDiscountAmount, publishDesc (newest).
- `filters` (array, optional): Filters of Empik's left column as name=value, as its links carry them, e.g. goodChoiceFacet=promocja, brandFacet=lego, freeDelivery=mpfreedelivery, mpShopIdFacet=0.
- `per_page` (integer, optional): Results per page, as Empik offers: 30, 45 or 60.
- `price_max` (number, optional): Maximum price in PLN.
- `price_min` (number, optional): Minimum price in PLN.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string | null, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "Search Empik products" do?

Search empik.com (Poland) by free text, with Empik's sort, price range, page size and the filters of its left column (for example goodChoiceFacet=promocja, brandFacet=lego, mpShopIdFacet=0 for items sold by Empik). Returns one page of results in page order, sponsored ones included: id, URL, name, price in PLN, the struck price and its label (regular price or publisher's suggested price), the lowest price of the last 30 days, picture, rating, shipping line, delivery line, seller, author, category, format and badges. An empty list when Empik says nothing matches. has_next_page says whether Empik offers a next page.

### How do I automatically search Empik products on empik.com?

Ask an AI agent connected to Reduck to run reduck/empik.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/empik.com/search-products

### Is there a empik.com API to search Empik products?

You do not need one. "Search Empik products" drives the real empik.com pages in a browser, so it works whether or not empik.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, per_page, price_max, price_min.

### What does it return?

It returns url, page, items, query, currency, has_next_page.

### Do I need to be logged in to empik.com?

No. It only uses pages of empik.com that are reachable without signing in.

### Does it change anything on empik.com, or only read data?

It only reads. It looks things up on empik.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/empik.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/empik.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/empik.com/search-products
