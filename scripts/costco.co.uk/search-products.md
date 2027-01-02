# Search Costco UK products

Automatically search Costco UK products on costco.co.uk. Search Costco UK (costco.co.uk) by free-text query, with the site's sort orders and the filters of its left column, one page of up to 48 results at a time. Returns query, page, sort, url, currency, total_results, has_next_page, filters (each filter of this search with its values, to pass back as facet:value) and items. Each item gives what its card shows: product id, name, link, price in pounds (price_is_from is true when the card says "Starting at"), list_price (the price before the saving), promo (the saving line, for example "After £8.00 OFF", already in price), coupon (a further reduction that is not in price, for example "A further £130 reduction automatically applied at checkout"), unit price, picture, rating, review count, delivery line, energy rating and purchase limit. A "Member Only Item" shows no price without a sign-in: its price is null and members_only is true. shipping_price is 0 when the card says Shipping Included. zipCode sets the delivery postcode, which the site uses for groceries and business delivery only: ships_to names it on those items, and shipping_restrictions is true on them when no postcode is set. Costco shows no item condition. For some searches (for example tv) Costco opens a category page: its products are returned, and url is that page. For others (for example tyres or dyson) it opens a page that is not a list of products: redirect_url gives it, and items are the products the search finds. When nothing matches, items is empty. When Costco refuses the browser, the run fails with cause "blocked".

- Site: costco.co.uk
- Address: `reduck/costco.co.uk/search-products`
- Updated: 2026-12-31 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/costco.co.uk/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/costco.co.uk/search-products
```

## Input

- `query` (string, required): Free-text search query, as typed in Costco's search box.
- `page` (integer, optional): Result page, starting at 1. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the page's Sort by list: relevance, name-asc, name-desc, price-asc, price-desc, ratings-desc, ratings-asc, sellCount-desc (Top Sellers). Without it, the page's own: relevance for a search.
- `limit` (integer, optional): Results per page, 48 as on the site by default. Keep the same value from page to page.
- `filters` (array, optional): Filters of the left column, each as facet:value taken from filters of an earlier call, e.g. brand:Bose. Values of one facet are alternatives; different facets all apply.
- `zipCode` (string, optional): A full UK postcode to deliver to (e.g. M1 1AE), set as the site's Set Delivery Postcode form does.

## Output

- `url` (string, required): The search page.
- `page` (integer, required)
- `sort` (string, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): The currency of the shop: GBP.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): The number of results Costco counts. Null past the last page, where it counts none.
- `filters` (array, optional)
- `redirect_url` (string | null, optional): The page Costco opens for this search in place of its results. Null for most searches.

## FAQ

### What does "Search Costco UK products" do?

Search Costco UK (costco.co.uk) by free-text query, with the site's sort orders and the filters of its left column, one page of up to 48 results at a time. Returns query, page, sort, url, currency, total_results, has_next_page, filters (each filter of this search with its values, to pass back as facet:value) and items. Each item gives what its card shows: product id, name, link, price in pounds (price_is_from is true when the card says "Starting at"), list_price (the price before the saving), promo (the saving line, for example "After £8.00 OFF", already in price), coupon (a further reduction that is not in price, for example "A further £130 reduction automatically applied at checkout"), unit price, picture, rating, review count, delivery line, energy rating and purchase limit. A "Member Only Item" shows no price without a sign-in: its price is null and members_only is true. shipping_price is 0 when the card says Shipping Included. zipCode sets the delivery postcode, which the site uses for groceries and business delivery only: ships_to names it on those items, and shipping_restrictions is true on them when no postcode is set. Costco shows no item condition. For some searches (for example tv) Costco opens a category page: its products are returned, and url is that page. For others (for example tyres or dyson) it opens a page that is not a list of products: redirect_url gives it, and items are the products the search finds. When nothing matches, items is empty. When Costco refuses the browser, the run fails with cause "blocked".

### How do I automatically search Costco UK products on costco.co.uk?

Ask an AI agent connected to Reduck to run reduck/costco.co.uk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/costco.co.uk/search-products

### Is there a costco.co.uk API to search Costco UK products?

You do not need one. "Search Costco UK products" drives the real costco.co.uk pages in a browser, so it works whether or not costco.co.uk offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters, zipCode.

### What does it return?

It returns url, page, sort, items, query, filters, currency, redirect_url, has_next_page, total_results.

### Do I need to be logged in to costco.co.uk?

No. It only uses pages of costco.co.uk that are reachable without signing in.

### Does it change anything on costco.co.uk, or only read data?

It only reads. It looks things up on costco.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/costco.co.uk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/costco.co.uk/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/costco.co.uk/search-products
