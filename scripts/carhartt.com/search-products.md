# Search Carhartt products

Automatically search Carhartt products on carhartt.com. Search Carhartt.com (US store) by free text or style number, one page of 24 styles at a time, with the sort orders and the filters the site offers. Each item is a style: product_id (the style number Get Carhartt product takes), name, link, price in US dollars, list_price (the original price struck beside it), the price texts as the card draws them (a range when colors or sizes have different prices), picture, badge names and colors. price is the first price of the card, the lowest of the range; Get Carhartt product gives the price of each color and size. refinements gives the filters of these results: pass their values back in refinements. A card shows no stock, rating, condition or delivery, so these fields are null. The site has no place to set for a search. When nothing matches, items is empty. For a few words such as "gift card" or "returns", Carhartt has no product but a page of its own: the run then fails with that page's link. When Carhartt refuses the browser, the run fails with cause "blocked".

- Site: carhartt.com
- Address: `reduck/carhartt.com/search-products`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/carhartt.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/carhartt.com/search-products
```

## Input

- `query` (string, required): Free text or a style number, as typed in Carhartt's search box, e.g. "beanie" or "K87".
- `page` (integer, optional): Result page, 24 styles a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order, as in the page's Sort By list.
- `limit` (integer, optional): The most items to return from the page.
- `refinements` (array, optional): Filters as group:value, taken from refinements of an earlier call for the same query, e.g. "classification.Gender:Men's" or "priceRange:0 - 35". Values of one group are alternatives; different groups all apply. A value the site does not offer matches nothing.

## Output

- `url` (string, required): The search page.
- `page` (integer, required)
- `sort` (string, required)
- `items` (array, required): The cards of the page, in page order.
- `query` (string, required)
- `currency` (string, required): The currency of every price in this result: USD.
- `refinements` (array, required): The filters the site offers for these results.
- `redirect_url` (string | null, required): The page of its own that Carhartt links to these words, for example its sale page for "sale". Null for most searches.
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "Search Carhartt products" do?

Search Carhartt.com (US store) by free text or style number, one page of 24 styles at a time, with the sort orders and the filters the site offers. Each item is a style: product_id (the style number Get Carhartt product takes), name, link, price in US dollars, list_price (the original price struck beside it), the price texts as the card draws them (a range when colors or sizes have different prices), picture, badge names and colors. price is the first price of the card, the lowest of the range; Get Carhartt product gives the price of each color and size. refinements gives the filters of these results: pass their values back in refinements. A card shows no stock, rating, condition or delivery, so these fields are null. The site has no place to set for a search. When nothing matches, items is empty. For a few words such as "gift card" or "returns", Carhartt has no product but a page of its own: the run then fails with that page's link. When Carhartt refuses the browser, the run fails with cause "blocked".

### How do I automatically search Carhartt products on carhartt.com?

Ask an AI agent connected to Reduck to run reduck/carhartt.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carhartt.com/search-products

### Is there a carhartt.com API to search Carhartt products?

You do not need one. "Search Carhartt products" drives the real carhartt.com pages in a browser, so it works whether or not carhartt.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, refinements.

### What does it return?

It returns url, page, sort, items, query, currency, refinements, redirect_url, has_next_page, total_results.

### Do I need to be logged in to carhartt.com?

No. It only uses pages of carhartt.com that are reachable without signing in.

### Does it change anything on carhartt.com, or only read data?

It only reads. It looks things up on carhartt.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/carhartt.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carhartt.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/carhartt.com/search-products
