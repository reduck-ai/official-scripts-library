# Search Coolblue Belgium products

Automatically search Coolblue Belgium products on coolblue.be. Search Coolblue Belgium (coolblue.be) by free-text query, on its Dutch pages, with the site's sort orders, one page of results at a time. Returns for each product its product number, link, name, brand, price and the reference price before the reduction in euros, coupon, condition of a refurbished product, review score out of 10 as Coolblue gives it, review count, image, stock or delivery line, Coolblue's choice, promotion label and a sponsored flag, plus the total count and has_next_page. coupon is a saving that price does not include, such as a manufacturer's cashback or a trade-in discount; Get Coolblue Belgium product gives its conditions. A search with no result returns an empty list with a count of 0.

- Site: coolblue.be
- Address: `reduck/coolblue.be/search-products`
- Updated: 2026-12-28 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/coolblue.be/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/coolblue.be/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): EUR.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): Number of products that match, as the page shows it. Null when the page shows no count.

## FAQ

### What does "Search Coolblue Belgium products" do?

Search Coolblue Belgium (coolblue.be) by free-text query, on its Dutch pages, with the site's sort orders, one page of results at a time. Returns for each product its product number, link, name, brand, price and the reference price before the reduction in euros, coupon, condition of a refurbished product, review score out of 10 as Coolblue gives it, review count, image, stock or delivery line, Coolblue's choice, promotion label and a sponsored flag, plus the total count and has_next_page. coupon is a saving that price does not include, such as a manufacturer's cashback or a trade-in discount; Get Coolblue Belgium product gives its conditions. A search with no result returns an empty list with a count of 0.

### How do I automatically search Coolblue Belgium products on coolblue.be?

Ask an AI agent connected to Reduck to run reduck/coolblue.be/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coolblue.be/search-products

### Is there a coolblue.be API to search Coolblue Belgium products?

You do not need one. "Search Coolblue Belgium products" drives the real coolblue.be pages in a browser, so it works whether or not coolblue.be offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, items, query, currency, has_next_page, total_results.

### Do I need to be logged in to coolblue.be?

No. It only uses pages of coolblue.be that are reachable without signing in.

### Does it change anything on coolblue.be, or only read data?

It only reads. It looks things up on coolblue.be and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/coolblue.be/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coolblue.be/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/coolblue.be/search-products
