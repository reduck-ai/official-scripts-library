# Search Dior products

Automatically search Dior products on dior.com. Search Dior (dior.com) by free text, in its two shops: Fashion & Accessories, and Fragrance & Beauty. By default both are searched and their results alternate, each shop in its own order; universe keeps one. Returns one page: for each product its id and link (Get Dior product takes both), name, subtitle, price, pictures, colour and sizes (fashion), tags, and rating and review count where the page shows them, plus the number of results of each shop and whether there is a next page. A fashion page has 24 products and a beauty page 12. filters and available_online are the filter panel of the fashion shop, and need universe fashion; filters in the output gives their values. For some words, such as sauvage or lipstick, the beauty shop opens a collection page instead of results: all the products of that page are returned, on page 1, and shops gives its address. country searches the store of another country that Dior delivers to, with its prices, currency and language (the United States by default); a country without an online store is refused. A result shows no stock or delivery line, so availability, delivery and shipping_price are null; Get Dior product gives them. A search with no match returns an empty list.

- Site: dior.com
- Address: `reduck/dior.com/search-products`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dior.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dior.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Page of results of each shop. has_next_page says when to stop.
- `limit` (integer, optional): Return at most this many products of the page. All of them by default.
- `country` (string, optional): A country code (FR) to search the store of that country, with delivery there. Default: US.
- `filters` (array, optional): Filters of the fashion shop as group:value, taken from filters in the output, for example color:Black or subcategory:Handbags. Values of one group are alternatives; different groups all apply. Needs universe fashion.
- `universe` (string, optional): Search one shop only: fashion (Fashion & Accessories) or beauty (Fragrance & Beauty). Both by default.
- `available_online` (boolean, optional): Keep the products that can be bought online. A filter of the fashion shop: needs universe fashion.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `shops` (array, required): The page that answered in each shop searched.
- `filters` (array, required): The filters the fashion shop offers for this search. Empty for a beauty search.
- `ships_to` (string | null, required): The country the site names, in its words.
- `has_next_page` (boolean, required)

## FAQ

### What does "Search Dior products" do?

Search Dior (dior.com) by free text, in its two shops: Fashion & Accessories, and Fragrance & Beauty. By default both are searched and their results alternate, each shop in its own order; universe keeps one. Returns one page: for each product its id and link (Get Dior product takes both), name, subtitle, price, pictures, colour and sizes (fashion), tags, and rating and review count where the page shows them, plus the number of results of each shop and whether there is a next page. A fashion page has 24 products and a beauty page 12. filters and available_online are the filter panel of the fashion shop, and need universe fashion; filters in the output gives their values. For some words, such as sauvage or lipstick, the beauty shop opens a collection page instead of results: all the products of that page are returned, on page 1, and shops gives its address. country searches the store of another country that Dior delivers to, with its prices, currency and language (the United States by default); a country without an online store is refused. A result shows no stock or delivery line, so availability, delivery and shipping_price are null; Get Dior product gives them. A search with no match returns an empty list.

### How do I automatically search Dior products on dior.com?

Ask an AI agent connected to Reduck to run reduck/dior.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dior.com/search-products

### Is there a dior.com API to search Dior products?

You do not need one. "Search Dior products" drives the real dior.com pages in a browser, so it works whether or not dior.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, limit, country, filters, universe, available_online.

### What does it return?

It returns page, items, query, shops, filters, ships_to, has_next_page.

### Do I need to be logged in to dior.com?

No. It only uses pages of dior.com that are reachable without signing in.

### Does it change anything on dior.com, or only read data?

It only reads. It looks things up on dior.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dior.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dior.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dior.com/search-products
