# Search Depop products

Automatically search Depop products on depop.com. Search Depop's US marketplace by free text, with its filters (price range, On sale, condition, colour, men's or women's) and sort (relevance, newly listed, price up or down). Returns the first page of results (about 20 to 24 listings, fewer with limit): id, slug and URL (which Get Depop product takes), the brand line the card shows, the seller's description, price with its currency and whether it includes Depop's marketplace fee (Depop includes it in some US states only), price before a discount and discount percentage when the seller reduced it, sizes, condition code, colours, location, likes and pictures. Also the count of results Depop states and whether more exist. A search with no match returns an empty list. Depop refuses some datacenter addresses: run it on a cloud browser with a US address (browser "cloud", country "US"). When Depop refuses the browser, the run fails with cause "blocked": run it again on another browser.

- Site: depop.com
- Address: `reduck/depop.com/search-products`
- Updated: 2026-12-16 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/depop.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/depop.com/search-products
```

## Input

- `query` (string, required): Free-text search, as typed in Depop's search box.
- `sort` (string, optional): Sort order: relevance (Depop's default), recent (newly listed), priceAscending, priceDescending.
- `limit` (integer, optional): How many results to return, at most 24: the first page of results.
- `gender` (string, optional): Depop's men's or women's department.
- `colours` (array, optional): Depop's Color filter, as its colour ids (black, white, grey, blue, navy, red, pink, green, brown, beige...).
- `on_sale` (boolean, optional): Only the listings whose seller reduced the price (Depop's On sale filter).
- `price_max` (number, optional): Maximum price, in US dollars.
- `price_min` (number, optional): Minimum price, in US dollars.
- `conditions` (array, optional): Depop's Condition filter; values combine as alternatives.

## Output

- `url` (string, required)
- `items` (array, required)
- `query` (string, required)
- `has_more` (boolean, required): True when Depop has more results than those returned.
- `total_count` (integer | null, required): The count of results Depop states for the search.

## FAQ

### What does "Search Depop products" do?

Search Depop's US marketplace by free text, with its filters (price range, On sale, condition, colour, men's or women's) and sort (relevance, newly listed, price up or down). Returns the first page of results (about 20 to 24 listings, fewer with limit): id, slug and URL (which Get Depop product takes), the brand line the card shows, the seller's description, price with its currency and whether it includes Depop's marketplace fee (Depop includes it in some US states only), price before a discount and discount percentage when the seller reduced it, sizes, condition code, colours, location, likes and pictures. Also the count of results Depop states and whether more exist. A search with no match returns an empty list. Depop refuses some datacenter addresses: run it on a cloud browser with a US address (browser "cloud", country "US"). When Depop refuses the browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically search Depop products on depop.com?

Ask an AI agent connected to Reduck to run reduck/depop.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/depop.com/search-products

### Is there a depop.com API to search Depop products?

You do not need one. "Search Depop products" drives the real depop.com pages in a browser, so it works whether or not depop.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: sort, limit, gender, colours, on_sale, price_max, price_min, conditions.

### What does it return?

It returns url, items, query, has_more, total_count.

### Do I need to be logged in to depop.com?

No. It only uses pages of depop.com that are reachable without signing in.

### Does it change anything on depop.com, or only read data?

It only reads. It looks things up on depop.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/depop.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/depop.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/depop.com/search-products
