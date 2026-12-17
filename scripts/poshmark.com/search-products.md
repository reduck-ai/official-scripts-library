# Search Poshmark listings

Automatically search Poshmark listings on poshmark.com. Search listings on Poshmark (US), 48 per page: each listing's id, URL, title, price, original price and price drop, cover picture, brand, size, NWT badge, shipping badge, seller, likes, department and category. Filters: availability (available by default, sold_out, all), sort, department, brands, price range, free or discounted shipping, condition. Pass next_page back as page for the next page; it is null after the last. An empty list means the search has no listing. When Poshmark refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: poshmark.com
- Address: `reduck/poshmark.com/search-products`
- Updated: 2026-12-16 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/poshmark.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/poshmark.com/search-products
```

## Input

- `query` (string, required): What to search for.
- `page` (integer, optional): Page of 48 listings; next_page of the previous call.
- `brands` (array, optional): Brand names, as the Brand filter writes them (Nike).
- `sort_by` (string, optional): The site's sort: price_drop (Recently Price Dropped), price_asc, price_desc, added_desc (Just In), like_count (Most Liked). Omit for Relevance.
- `shipping` (string, optional): free: Free Shipping; discounted: Discounted + Free Shipping.
- `condition` (string, optional): nwt for New With Tags, as the Condition filter sets it.
- `max_price` (number, optional): Maximum price in US dollars.
- `min_price` (number, optional): Minimum price in US dollars.
- `department` (string, optional): Department, as the site names it: Women, Men, Kids, Home, Pets, Electronics.
- `availability` (string, optional): available, sold_out, or all, as the Availability filter offers.

## Output

- `url` (string, required)
- `items` (array, required)
- `next_page` (integer | null, required)
- `page` (integer, optional)
- `total` (integer | null, optional)
- `currency` (string | null, optional)

## FAQ

### What does "Search Poshmark listings" do?

Search listings on Poshmark (US), 48 per page: each listing's id, URL, title, price, original price and price drop, cover picture, brand, size, NWT badge, shipping badge, seller, likes, department and category. Filters: availability (available by default, sold_out, all), sort, department, brands, price range, free or discounted shipping, condition. Pass next_page back as page for the next page; it is null after the last. An empty list means the search has no listing. When Poshmark refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically search Poshmark listings on poshmark.com?

Ask an AI agent connected to Reduck to run reduck/poshmark.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/poshmark.com/search-products

### Is there a poshmark.com API to search Poshmark listings?

You do not need one. "Search Poshmark listings" drives the real poshmark.com pages in a browser, so it works whether or not poshmark.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, brands, sort_by, shipping, condition, max_price, min_price, department, availability.

### What does it return?

It returns url, page, items, total, currency, next_page.

### Do I need to be logged in to poshmark.com?

No. It only uses pages of poshmark.com that are reachable without signing in.

### Does it change anything on poshmark.com, or only read data?

It only reads. It looks things up on poshmark.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/poshmark.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/poshmark.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/poshmark.com/search-products
