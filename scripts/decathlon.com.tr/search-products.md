# Search Decathlon Türkiye products

Automatically search Decathlon Türkiye products on decathlon.com.tr. Search Decathlon Türkiye (decathlon.com.tr, Turkish site, prices in Turkish lira; sports retailer and marketplace) by free-text query, with the site's own sort orders, price range and filters. Returns one page of 40 results: the total number of results, the page count and has_next_page, then for each product its sku id, name, link, brand, price and struck-through list price in lira, discount, the coupon its card shows (an offer to buy several), badges, rating, review count, picture, the seller (Decathlon or a marketplace seller), the sizes on offer and whether it can be bought online. Also returns the filters that apply and the filters the page offers (brand, color, gender, size, sport, seller and more), each value with its result count and the facet to pass back in facets. A query the site sends to a category page returns that category's products, with its link in category_url. A query the site sends to one product's page, such as a product code, returns that product alone, with its link in product_url. A query with no match, and a page past the last one, give an empty list. Pass a link to Get Decathlon Türkiye product, which also takes a postcode and gives the full terms of a coupon. Texts are in Turkish.

- Site: decathlon.com.tr
- Address: `reduck/decathlon.com.tr/search-products`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decathlon.com.tr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decathlon.com.tr/search-products
```

## Input

- `query` (string, required): Free-text search, for example "çadır" or "koşu ayakkabısı".
- `page` (integer, optional): Page of results, 40 per page, starting at 1. Stop when has_next_page is false.
- `sort` (string, optional): Sort order of the site: relevance, price ascending, price descending, biggest discount, best rated.
- `facets` (array, optional): Filters to apply, each one a facet string taken from the filters of an earlier search (for example "attributes.brandId:1592|QUECHUA_"). Several are combined.
- `price_max` (integer, optional): Highest price, in Turkish lira.
- `price_min` (integer, optional): Lowest price, in Turkish lira.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `currency` (string, required): The currency of every price, as a code: TRY.
- `product_url` (string | null, required): The product page the site opened for this query instead of search results: items then holds that product alone. Null for ordinary search results.
- `total_pages` (integer | null, required)
- `category_url` (string | null, required): The category page the site opened for this query instead of search results, whose listing the items are. Null for ordinary search results.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)
- `applied_filters` (array, required)

## FAQ

### What does "Search Decathlon Türkiye products" do?

Search Decathlon Türkiye (decathlon.com.tr, Turkish site, prices in Turkish lira; sports retailer and marketplace) by free-text query, with the site's own sort orders, price range and filters. Returns one page of 40 results: the total number of results, the page count and has_next_page, then for each product its sku id, name, link, brand, price and struck-through list price in lira, discount, the coupon its card shows (an offer to buy several), badges, rating, review count, picture, the seller (Decathlon or a marketplace seller), the sizes on offer and whether it can be bought online. Also returns the filters that apply and the filters the page offers (brand, color, gender, size, sport, seller and more), each value with its result count and the facet to pass back in facets. A query the site sends to a category page returns that category's products, with its link in category_url. A query the site sends to one product's page, such as a product code, returns that product alone, with its link in product_url. A query with no match, and a page past the last one, give an empty list. Pass a link to Get Decathlon Türkiye product, which also takes a postcode and gives the full terms of a coupon. Texts are in Turkish.

### How do I automatically search Decathlon Türkiye products on decathlon.com.tr?

Ask an AI agent connected to Reduck to run reduck/decathlon.com.tr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.com.tr/search-products

### Is there a decathlon.com.tr API to search Decathlon Türkiye products?

You do not need one. "Search Decathlon Türkiye products" drives the real decathlon.com.tr pages in a browser, so it works whether or not decathlon.com.tr offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, facets, price_max, price_min.

### What does it return?

It returns page, items, query, filters, currency, product_url, total_pages, category_url, has_next_page, total_results, applied_filters.

### Do I need to be logged in to decathlon.com.tr?

No. It only uses pages of decathlon.com.tr that are reachable without signing in.

### Does it change anything on decathlon.com.tr, or only read data?

It only reads. It looks things up on decathlon.com.tr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decathlon.com.tr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.com.tr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decathlon.com.tr/search-products
