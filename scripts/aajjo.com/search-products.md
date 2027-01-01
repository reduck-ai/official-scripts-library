# Search Aajjo products

Automatically search Aajjo products on aajjo.com. Search Aajjo.com, an Indian marketplace of manufacturers and suppliers, by free text. Returns one page of results: each product or service with its name, link, price in Indian rupees and its unit, price before a discount, picture, star rating, specifications, stock line when the seller gives one, and its seller (name, location, GST number, rating, badge). A page holds up to 50 suppliers, each with one main result and up to a few more of its products, marked by more_from_seller: about 60 to 170 results. The price is null when the seller asks buyers to request one. city puts the suppliers near a city first; without it, the site takes the city it infers from the browser's address, returned as city. The site shows no delivery price, delivery date or number of ratings, so those fields are null. The order of the suppliers can change between two calls, so a product can appear on two pages. A search with no match returns an empty list. An extra product of a seller shows its price before any discount: Get Aajjo product gives the price of its page.

- Site: aajjo.com
- Address: `reduck/aajjo.com/search-products`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aajjo.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aajjo.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `city` (string, optional): A city of India, by its name in English (Mumbai, New Delhi), as the city box of the results takes it: its suppliers come first. Default: the city that the site infers from the browser's address.
- `page` (integer, optional): Page of results. has_next_page says when to stop.
- `limit` (integer, optional): The most results to return, from the top of the page. Default: the whole page.

## Output

- `url` (string, required)
- `city` (string | null, required): The city that the results are ordered for, as the page names it. Null when nothing matches.
- `page` (integer, required)
- `items` (array, required): The results in page order. Empty when nothing matches.
- `query` (string, required)
- `total_pages` (integer, required): 0 when nothing matches.
- `has_next_page` (boolean, required)

## FAQ

### What does "Search Aajjo products" do?

Search Aajjo.com, an Indian marketplace of manufacturers and suppliers, by free text. Returns one page of results: each product or service with its name, link, price in Indian rupees and its unit, price before a discount, picture, star rating, specifications, stock line when the seller gives one, and its seller (name, location, GST number, rating, badge). A page holds up to 50 suppliers, each with one main result and up to a few more of its products, marked by more_from_seller: about 60 to 170 results. The price is null when the seller asks buyers to request one. city puts the suppliers near a city first; without it, the site takes the city it infers from the browser's address, returned as city. The site shows no delivery price, delivery date or number of ratings, so those fields are null. The order of the suppliers can change between two calls, so a product can appear on two pages. A search with no match returns an empty list. An extra product of a seller shows its price before any discount: Get Aajjo product gives the price of its page.

### How do I automatically search Aajjo products on aajjo.com?

Ask an AI agent connected to Reduck to run reduck/aajjo.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aajjo.com/search-products

### Is there a aajjo.com API to search Aajjo products?

You do not need one. "Search Aajjo products" drives the real aajjo.com pages in a browser, so it works whether or not aajjo.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: city, page, limit.

### What does it return?

It returns url, city, page, items, query, total_pages, has_next_page.

### Do I need to be logged in to aajjo.com?

No. It only uses pages of aajjo.com that are reachable without signing in.

### Does it change anything on aajjo.com, or only read data?

It only reads. It looks things up on aajjo.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aajjo.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aajjo.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aajjo.com/search-products
