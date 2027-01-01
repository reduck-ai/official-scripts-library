# Search Coolshop.dk products

Automatically search Coolshop.dk products on coolshop.dk. Search Coolshop.dk (Denmark) by free text or by product id, with the shop's own sort orders and filters: price, category, and the filters of its results page such as brand, stock and store pickup. Returns one page of up to 20 products with id, name, link, price in Danish kroner, the price before a discount, discount badge, other badges, picture, stock line, delivery line with its cost, rating and review count, plus the total count, has_next_page and the categories of the results. condition is what the shop writes for a used product ("Brugt") and null for a new one. rating is the stars the result shows, in steps of a half; get-product gives the exact average. Set include_refinements to get the filters this search offers, with their values. The shop names no delivery place, so ships_to is null. When nothing matches, items is empty; a page past the last one is empty too. A filter or a category the shop does not have is refused.

- Site: coolshop.dk
- Address: `reduck/coolshop.dk/search-products`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/coolshop.dk/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/coolshop.dk/search-products
```

## Input

- `query` (string, required): Free text, or a product id.
- `page` (integer, optional): Result page, 20 products a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance (the shop's default), popularity, price_asc, price_desc, newest, discount (biggest saving first).
- `limit` (integer, optional): The most products to return from the page.
- `category` (string, optional): Category to search in, as its path from categories of an earlier search, for example legetoej or spil-og-konsoller/playstation-5.
- `price_max` (integer, optional): Highest price, in Danish kroner.
- `price_min` (integer, optional): Lowest price, in Danish kroner.
- `refinements` (array, optional): Filters as group:value, from refinements of an earlier search: for example maerke:lego (brand), vis-kun:paa-lager (in stock), vis-kun:brugt (used). Values of one group are alternatives; different groups all apply.
- `include_refinements` (boolean, optional): Return the filters this search offers, with every value and its count. The brand list can be long.

## Output

- `url` (string, required): The results page on the shop.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): The currency of every price.
- `categories` (array, required): The categories of the results.
- `refinements` (array | null, required): The filters of this search. Null unless include_refinements is set.
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "Search Coolshop.dk products" do?

Search Coolshop.dk (Denmark) by free text or by product id, with the shop's own sort orders and filters: price, category, and the filters of its results page such as brand, stock and store pickup. Returns one page of up to 20 products with id, name, link, price in Danish kroner, the price before a discount, discount badge, other badges, picture, stock line, delivery line with its cost, rating and review count, plus the total count, has_next_page and the categories of the results. condition is what the shop writes for a used product ("Brugt") and null for a new one. rating is the stars the result shows, in steps of a half; get-product gives the exact average. Set include_refinements to get the filters this search offers, with their values. The shop names no delivery place, so ships_to is null. When nothing matches, items is empty; a page past the last one is empty too. A filter or a category the shop does not have is refused.

### How do I automatically search Coolshop.dk products on coolshop.dk?

Ask an AI agent connected to Reduck to run reduck/coolshop.dk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coolshop.dk/search-products

### Is there a coolshop.dk API to search Coolshop.dk products?

You do not need one. "Search Coolshop.dk products" drives the real coolshop.dk pages in a browser, so it works whether or not coolshop.dk offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, category, price_max, price_min, refinements, include_refinements.

### What does it return?

It returns url, page, items, query, currency, categories, refinements, has_next_page, total_results.

### Do I need to be logged in to coolshop.dk?

No. It only uses pages of coolshop.dk that are reachable without signing in.

### Does it change anything on coolshop.dk, or only read data?

It only reads. It looks things up on coolshop.dk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/coolshop.dk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coolshop.dk/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/coolshop.dk/search-products
