# Search Carter-Cash products

Automatically search Carter-Cash products on carter-cash.com. Search Carter-Cash (carter-cash.com, France) by free text: car parts, batteries, oils, accessories and tyres. Returns one page of results as the site lists them: name, URL, price in euros, the refundable deposit of a part (consigne) and the price with it, picture, brand, reference, rating and review count, the pickup-in-store line and the delivery line, and the total result count. With a French postcode, the nearest store is set: ships_to names it, and the pickup lines are for it. Carter-Cash can answer a search with a category page (a search for "batterie" opens the car battery category): the results are then that page's products, and url gives the page. A search with no match returns an empty list.

- Site: carter-cash.com
- Address: `reduck/carter-cash.com/search-products`
- Updated: 2026-12-28 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/carter-cash.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/carter-cash.com/search-products
```

## Input

- `query` (string, required): Free-text search: a product, a reference or an OEM number.
- `page` (integer, optional): Result page (10 results a page on the search page, 24 on a category page). has_next_page says when to stop.
- `zipCode` (string, optional): A French postcode, for example 69003. The store nearest to it is set, as in the site's store picker: the pickup lines are for that store, and ships_to names it. Without it, no store is set.

## Output

- `url` (string, required): The page the search ended on: the search page, or the category page the site opened instead.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `title` (string | null, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search Carter-Cash products" do?

Search Carter-Cash (carter-cash.com, France) by free text: car parts, batteries, oils, accessories and tyres. Returns one page of results as the site lists them: name, URL, price in euros, the refundable deposit of a part (consigne) and the price with it, picture, brand, reference, rating and review count, the pickup-in-store line and the delivery line, and the total result count. With a French postcode, the nearest store is set: ships_to names it, and the pickup lines are for it. Carter-Cash can answer a search with a category page (a search for "batterie" opens the car battery category): the results are then that page's products, and url gives the page. A search with no match returns an empty list.

### How do I automatically search Carter-Cash products on carter-cash.com?

Ask an AI agent connected to Reduck to run reduck/carter-cash.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carter-cash.com/search-products

### Is there a carter-cash.com API to search Carter-Cash products?

You do not need one. "Search Carter-Cash products" drives the real carter-cash.com pages in a browser, so it works whether or not carter-cash.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, zipCode.

### What does it return?

It returns url, page, items, query, title, currency, has_next_page, total_results.

### Do I need to be logged in to carter-cash.com?

No. It only uses pages of carter-cash.com that are reachable without signing in.

### Does it change anything on carter-cash.com, or only read data?

It only reads. It looks things up on carter-cash.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/carter-cash.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carter-cash.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/carter-cash.com/search-products
