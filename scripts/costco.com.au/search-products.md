# Search Costco Australia products

Automatically search Costco Australia products on costco.com.au. Search Costco Australia (costco.com.au) by free-text query, with the site's sort orders and the filters of its left column, one page of up to 48 results at a time. Returns query, page, sort, url, currency, total_results, has_next_page, filters (each filter of this search with its values, to pass back as facet:value) and items. Each item gives what its card shows: product id, name, link, price in Australian dollars, list_price (the price before the saving), promo (the saving line, for example "Save $130.00", already in price), coupon (an offer that is not in price, such as a multi-buy), unit price, picture, badges, rating, review count, delivery line, and the minimum and maximum purchase. more_options is true when the product comes in several options. A "Member Only Item" shows no price without a sign-in: its price is null and members_only is true. Tyres show no price in a search: get-product gives it. Business delivery items have a price only for a postcode: give zipCode (an Australian postcode, for example 3134), which ships_to then names on those items; without it their price is null and needs_postcode is true. The other products have one price and one delivery promise for the whole country. shipping_price is 0 when the card says "Price includes delivery". Costco shows no item condition. For some searches (for example tv) Costco opens a category page: its products are returned, and url is that page. For others (for example milk or tyres) it opens a page that is not a list of products: redirect_url gives it, and items are the products the search finds. The search also returns loosely related products when nothing matches exactly. A postcode that Costco does not support fails with cause "invalid_postcode". When Costco refuses the browser, the run fails with cause "blocked".

- Site: costco.com.au
- Address: `reduck/costco.com.au/search-products`
- Updated: 2027-01-01 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/costco.com.au/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/costco.com.au/search-products
```

## Input

- `query` (string, required): Free-text search query, as typed in Costco's search box.
- `page` (integer, optional): Result page, starting at 1. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the page's Sort by list: relevance, name-asc, name-desc, price-asc, price-desc, sellCount-desc (Top Sellers), ratings-desc (Top Rated). Without it, the page's own.
- `limit` (integer, optional): Results per page, 48 as on the site by default. Keep the same value from page to page.
- `filters` (array, optional): Filters of the left column, each as facet:value taken from filters of an earlier call, e.g. Brand:Bose. Values of one facet are alternatives; different facets all apply.
- `zipCode` (string, optional): An Australian postcode to deliver to (e.g. 3134), set as the site's Set Delivery Postal Code form does.

## Output

- `url` (string, required): The search page.
- `page` (integer, required)
- `sort` (string, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): The currency of the shop: AUD.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): The number of results Costco counts. Null past the last page, where it counts none.
- `filters` (array, optional)
- `redirect_url` (string | null, optional): The page Costco opens for this search in place of its results. Null for most searches.

## FAQ

### What does "Search Costco Australia products" do?

Search Costco Australia (costco.com.au) by free-text query, with the site's sort orders and the filters of its left column, one page of up to 48 results at a time. Returns query, page, sort, url, currency, total_results, has_next_page, filters (each filter of this search with its values, to pass back as facet:value) and items. Each item gives what its card shows: product id, name, link, price in Australian dollars, list_price (the price before the saving), promo (the saving line, for example "Save $130.00", already in price), coupon (an offer that is not in price, such as a multi-buy), unit price, picture, badges, rating, review count, delivery line, and the minimum and maximum purchase. more_options is true when the product comes in several options. A "Member Only Item" shows no price without a sign-in: its price is null and members_only is true. Tyres show no price in a search: get-product gives it. Business delivery items have a price only for a postcode: give zipCode (an Australian postcode, for example 3134), which ships_to then names on those items; without it their price is null and needs_postcode is true. The other products have one price and one delivery promise for the whole country. shipping_price is 0 when the card says "Price includes delivery". Costco shows no item condition. For some searches (for example tv) Costco opens a category page: its products are returned, and url is that page. For others (for example milk or tyres) it opens a page that is not a list of products: redirect_url gives it, and items are the products the search finds. The search also returns loosely related products when nothing matches exactly. A postcode that Costco does not support fails with cause "invalid_postcode". When Costco refuses the browser, the run fails with cause "blocked".

### How do I automatically search Costco Australia products on costco.com.au?

Ask an AI agent connected to Reduck to run reduck/costco.com.au/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/costco.com.au/search-products

### Is there a costco.com.au API to search Costco Australia products?

You do not need one. "Search Costco Australia products" drives the real costco.com.au pages in a browser, so it works whether or not costco.com.au offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters, zipCode.

### What does it return?

It returns url, page, sort, items, query, filters, currency, redirect_url, has_next_page, total_results.

### Do I need to be logged in to costco.com.au?

No. It only uses pages of costco.com.au that are reachable without signing in.

### Does it change anything on costco.com.au, or only read data?

It only reads. It looks things up on costco.com.au and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/costco.com.au/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/costco.com.au/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/costco.com.au/search-products
