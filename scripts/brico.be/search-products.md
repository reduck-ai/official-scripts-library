# Search Brico.be products

Automatically search Brico.be products on brico.be. Search brico.be (the Belgian DIY stores Brico, BricoPlanit and BricoCity) by free text, in French or Dutch, with the site's sort orders and filters. Returns one page of up to 24 results with the total count and has_next_page: for each product its id, name, link, brand, price in euros, the price before a discount, the discount and other badges, picture, rating and review count, stock line, seller (Brico or a marketplace partner) and barcode. price_label says when the price needs the free customer card ("Avec la carte"). A search with no match returns an empty list. For some words Brico opens a category or a collection of its own: its products are then returned, and heading names it. The search page names no delivery place, cost or date: Get Brico.be product gives them. Set include_filters to get the filters and values this search offers, and pass them back as group:value. A page past the last one fails with an error that says so.

- Site: brico.be
- Address: `reduck/brico.be/search-products`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/brico.be/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/brico.be/search-products
```

## Input

- `query` (string, required): Free-text search, in the language of language (for example perceuse, or boormachine in Dutch).
- `page` (integer, optional): Result page, 24 products a page. Stop when has_next_page is false.
- `sort` (string, optional): Sort order: default (popular), price_asc, price_desc, highest_discount_desc (best promotions), newest_desc, reviews_desc (best rated). The site widens its results when it sorts by anything but default.
- `limit` (integer, optional): The most products to return from the page.
- `filters` (array, optional): The site's filters as group:value, for example core_brand_name:Bosch, seller:Brico or promotions:Promotions. Take them from filters of a run with include_filters. Values of one group are alternatives; different groups all apply. Values are in the language of the search.
- `language` (string, optional): Language of the site: fr (French) or nl (Dutch).
- `include_filters` (boolean, optional): Return the filters this search offers, with their values and counts.

## Output

- `url` (string, required)
- `page` (integer, required)
- `sort` (string | null, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required): The filters of this search. Empty unless include_filters is true.
- `heading` (string | null, required): The title of the page the products come from: the search, or the category or collection Brico opened for it.
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "Search Brico.be products" do?

Search brico.be (the Belgian DIY stores Brico, BricoPlanit and BricoCity) by free text, in French or Dutch, with the site's sort orders and filters. Returns one page of up to 24 results with the total count and has_next_page: for each product its id, name, link, brand, price in euros, the price before a discount, the discount and other badges, picture, rating and review count, stock line, seller (Brico or a marketplace partner) and barcode. price_label says when the price needs the free customer card ("Avec la carte"). A search with no match returns an empty list. For some words Brico opens a category or a collection of its own: its products are then returned, and heading names it. The search page names no delivery place, cost or date: Get Brico.be product gives them. Set include_filters to get the filters and values this search offers, and pass them back as group:value. A page past the last one fails with an error that says so.

### How do I automatically search Brico.be products on brico.be?

Ask an AI agent connected to Reduck to run reduck/brico.be/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brico.be/search-products

### Is there a brico.be API to search Brico.be products?

You do not need one. "Search Brico.be products" drives the real brico.be pages in a browser, so it works whether or not brico.be offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters, language, include_filters.

### What does it return?

It returns url, page, sort, items, query, filters, heading, has_next_page, total_results.

### Do I need to be logged in to brico.be?

No. It only uses pages of brico.be that are reachable without signing in.

### Does it change anything on brico.be, or only read data?

It only reads. It looks things up on brico.be and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/brico.be/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brico.be/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/brico.be/search-products
