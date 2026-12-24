# Search Abercrombie & Fitch products

Automatically search Abercrombie & Fitch products on abercrombie.com. Search abercrombie.com by free-text query, with the site's sort order, its filters (gender, size, colour, category and the others it offers for the search) and paging. Returns one page of up to 48 results: each product's id, URL, name, price and price before a discount, the site's price line ("Was $90, now $76.50"), badges ("Top Rated"), short descriptor, colours, department and pictures, plus the total count, the page count, the sort options and the filters to pass back in refinements. country sets the delivery country among those the site lists: products, prices and currency are then those of the store that serves it, and ships_to names it. Default: the US store, in US dollars. A search with no match returns an empty list. A search that the site answers with a page that lists no product (gift card) fails with that page's address.

- Site: abercrombie.com
- Address: `reduck/abercrombie.com/search-products`
- Updated: 2026-12-23 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/abercrombie.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/abercrombie.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, of 48 results. total_pages says when to stop.
- `sort` (string, optional): Sort order: bestmatch (Featured, the default), newest, pricelow2high, pricehigh2low, avgrating (Customer Ratings), metricorderedunits (Best Selling).
- `limit` (integer, optional): The most results to return from the page, which holds 48.
- `country` (string, optional): A country code (NL) for delivery outside the US, from the countries the site's Regional Preferences list. Products, prices and currency are then those of the store that serves it. Default: the United States.
- `refinements` (array, optional): The site's filters, each as group:value, for example "gender:Women's", "colorFamily:Blue", "sizes:M" or "productCategories:Jeans". Take them from filters in the output of the same search. Values of one group are alternatives; different groups all apply.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required): The filters the site offers for this search. Pass the id of a value in refinements.
- `currency` (string, required)
- `ships_to` (string | null, required): The country the site names for delivery.
- `total_pages` (integer | null, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)
- `sort_options` (array, optional)
- `suggested_query` (string | null, optional)

## FAQ

### What does "Search Abercrombie & Fitch products" do?

Search abercrombie.com by free-text query, with the site's sort order, its filters (gender, size, colour, category and the others it offers for the search) and paging. Returns one page of up to 48 results: each product's id, URL, name, price and price before a discount, the site's price line ("Was $90, now $76.50"), badges ("Top Rated"), short descriptor, colours, department and pictures, plus the total count, the page count, the sort options and the filters to pass back in refinements. country sets the delivery country among those the site lists: products, prices and currency are then those of the store that serves it, and ships_to names it. Default: the US store, in US dollars. A search with no match returns an empty list. A search that the site answers with a page that lists no product (gift card) fails with that page's address.

### How do I automatically search Abercrombie & Fitch products on abercrombie.com?

Ask an AI agent connected to Reduck to run reduck/abercrombie.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/abercrombie.com/search-products

### Is there a abercrombie.com API to search Abercrombie & Fitch products?

You do not need one. "Search Abercrombie & Fitch products" drives the real abercrombie.com pages in a browser, so it works whether or not abercrombie.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, country, refinements.

### What does it return?

It returns url, page, items, query, filters, currency, ships_to, total_pages, sort_options, has_next_page, total_results, suggested_query.

### Do I need to be logged in to abercrombie.com?

No. It only uses pages of abercrombie.com that are reachable without signing in.

### Does it change anything on abercrombie.com, or only read data?

It only reads. It looks things up on abercrombie.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/abercrombie.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/abercrombie.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/abercrombie.com/search-products
