# Search King Jouet products

Automatically search King Jouet products on king-jouet.com. Search King Jouet (king-jouet.com) by free-text query and return one page of about 50 results, in the site's own order: for each product its reference, name, link, picture, price and original price in euros, discount, rating and vote count (null when nobody rated it), brand, licence, category path, whether it can be bought on the web site, and whether it is a pre-order or under embargo. Also returns the total result and page counts and has_next_page. A search with no match, and a page past the last one, give an empty list. Pass a link to Get King Jouet product or King Jouet add to cart.

- Site: king-jouet.com
- Address: `reduck/king-jouet.com/search-products`
- Updated: 2026-12-19 (v7)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/king-jouet.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/king-jouet.com/search-products
```

## Input

- `query` (string, required): Free-text search, for example lego or pokemon.
- `page` (integer, optional): Result page, 1 for the first.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): The currency of price, as a code: EUR.
- `total_pages` (integer, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "Search King Jouet products" do?

Search King Jouet (king-jouet.com) by free-text query and return one page of about 50 results, in the site's own order: for each product its reference, name, link, picture, price and original price in euros, discount, rating and vote count (null when nobody rated it), brand, licence, category path, whether it can be bought on the web site, and whether it is a pre-order or under embargo. Also returns the total result and page counts and has_next_page. A search with no match, and a page past the last one, give an empty list. Pass a link to Get King Jouet product or King Jouet add to cart.

### How do I automatically search King Jouet products on king-jouet.com?

Ask an AI agent connected to Reduck to run reduck/king-jouet.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/king-jouet.com/search-products

### Is there a king-jouet.com API to search King Jouet products?

You do not need one. "Search King Jouet products" drives the real king-jouet.com pages in a browser, so it works whether or not king-jouet.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns page, items, query, currency, total_pages, has_next_page, total_results.

### Do I need to be logged in to king-jouet.com?

No. It only uses pages of king-jouet.com that are reachable without signing in.

### Does it change anything on king-jouet.com, or only read data?

It only reads. It looks things up on king-jouet.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/king-jouet.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/king-jouet.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/king-jouet.com/search-products
