# Search Bunnings Australia products

Automatically search Bunnings Australia products on bunnings.com.au. Search bunnings.com.au by free text, with the site's sort order and paging (36 results a page). Returns query, page, url, total_count, has_next_page, currency (AUD) and items: item_number (the id that Get Bunnings product takes), url, name, brand, price, images, rating, review_count, sponsored, offers (the card's offer labels, such as "Redemption Offer" or "New Arrival"), fulfilment (Click & Collect, Delivery, In-store) and categories. Prices are those of the site's default store, shown to a shopper who has not chosen one. A search with no match returns an empty list. When the site answers with another page (a category), the products of that page are returned. When Bunnings refuses this browser, the run fails with cause "blocked": run it again from another browser in Australia.

- Site: bunnings.com.au
- Address: `reduck/bunnings.com.au/search-products`
- Updated: 2026-12-18 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bunnings.com.au/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bunnings.com.au/search-products
```

## Input

- `query` (string, required): Free-text search, as typed in the site's search box.
- `page` (integer, optional): Result page, 36 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: Relevance (the default), PriceAscending (price low to high) or PriceDescending (price high to low).

## Output

- `url` (string, required): The page the browser ended on.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): The currency of every price: AUD.
- `total_count` (integer, required): The number of results the page states.
- `has_next_page` (boolean, required)

## FAQ

### What does "Search Bunnings Australia products" do?

Search bunnings.com.au by free text, with the site's sort order and paging (36 results a page). Returns query, page, url, total_count, has_next_page, currency (AUD) and items: item_number (the id that Get Bunnings product takes), url, name, brand, price, images, rating, review_count, sponsored, offers (the card's offer labels, such as "Redemption Offer" or "New Arrival"), fulfilment (Click & Collect, Delivery, In-store) and categories. Prices are those of the site's default store, shown to a shopper who has not chosen one. A search with no match returns an empty list. When the site answers with another page (a category), the products of that page are returned. When Bunnings refuses this browser, the run fails with cause "blocked": run it again from another browser in Australia.

### How do I automatically search Bunnings Australia products on bunnings.com.au?

Ask an AI agent connected to Reduck to run reduck/bunnings.com.au/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bunnings.com.au/search-products

### Is there a bunnings.com.au API to search Bunnings Australia products?

You do not need one. "Search Bunnings Australia products" drives the real bunnings.com.au pages in a browser, so it works whether or not bunnings.com.au offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, items, query, currency, total_count, has_next_page.

### Do I need to be logged in to bunnings.com.au?

No. It only uses pages of bunnings.com.au that are reachable without signing in.

### Does it change anything on bunnings.com.au, or only read data?

It only reads. It looks things up on bunnings.com.au and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bunnings.com.au/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bunnings.com.au/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bunnings.com.au/search-products
