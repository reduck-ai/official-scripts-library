# Search Coolblue Germany products

Automatically search Coolblue Germany products on coolblue.de. Search Coolblue Germany and get one page of products with prices, review scores and availability.

- Site: coolblue.de
- Address: `reduck/coolblue.de/search-products`
- Updated: 2026-12-25 (v8)
- Author: Reduck AI (reduck)

## About

Use it to compare electronics and appliances. You can sort, set a price range and use the site's filters. For each product you get the title, brand, price, earlier price, review score and count, and if it is Coolblue's choice or sponsored. Some queries open a category or brand page, and then you get that link. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/coolblue.de/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/coolblue.de/search-products
```

## Input

- `query` (string, required): Free-text search query, e.g. "hdmi kabel".
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance (the default), rating (best review score), price_asc, price_desc, bestseller (most popular).
- `filters` (array, optional): Filters from the site's filter column, each as field:value exactly as the filter of a value in facets gives it, e.g. "producttype:laptops". Values of one field are alternatives; different fields all apply.
- `zipCode` (string, optional): A German postcode (Postleitzahl), e.g. 10115: the delivery lines and costs are then those the site shows for it. Without it, the site's default promise for Germany.
- `price_max` (number, optional): Maximum price in euros.
- `price_min` (number, optional): Minimum price in euros.

## Output

- `url` (string, required): The page that gave the results.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `facets` (array, required)
- `currency` (string, required): The currency of price, as a code: EUR.
- `page_count` (integer | null, required)
- `price_range` (object | null, required)
- `redirect_url` (string | null, required): Set when Coolblue opened a category, brand or landing page for this query instead of the search results.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)

## FAQ

### What does "Search Coolblue Germany products" do?

Search Coolblue Germany (coolblue.de) by free-text query, with the site's sort orders, a price range, the filters of its filter column and an optional German postcode for the delivery lines. Returns one page of products: product number, name, link, brand, price and the reference price before the reduction in euros, review score out of 10 as Coolblue gives it, review count, image, availability, delivery line and cost, the postcode they are for, Coolblue's choice, promotion label and a sponsored flag, plus the total count, page count, has_next_page, the filter values the site offers (each with the filter string to pass back and its count) and the price range of the list. Some queries open a category or brand page instead: then redirect_url gives it. A search with no result returns an empty list.

### How do I automatically search Coolblue Germany products on coolblue.de?

Ask an AI agent connected to Reduck to run reduck/coolblue.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coolblue.de/search-products

### Is there a coolblue.de API to search Coolblue Germany products?

You do not need one. "Search Coolblue Germany products" drives the real coolblue.de pages in a browser, so it works whether or not coolblue.de offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, zipCode, price_max, price_min.

### What does it return?

It returns url, page, items, query, facets, currency, page_count, price_range, redirect_url, has_next_page, total_results.

### Do I need to be logged in to coolblue.de?

No. It only uses pages of coolblue.de that are reachable without signing in.

### Does it change anything on coolblue.de, or only read data?

It only reads. It looks things up on coolblue.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/coolblue.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coolblue.de/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/coolblue.de/search-products
