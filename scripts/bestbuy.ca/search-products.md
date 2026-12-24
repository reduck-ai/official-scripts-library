# Search Best Buy Canada products

Automatically search Best Buy Canada products on bestbuy.ca. Search Best Buy Canada (bestbuy.ca) by free-text query, in English or French, with its sort order and its left-column filters (Current Offers such as On Sale or Open Box, brand, condition, price band, seller and the product's own attributes), passed as the filter path that facets returns. zipCode sets the Canadian postal code to shop from, and ships_to names the one used (Toronto by default); Best Buy Canada delivers in Canada only. Returns one page of 24 results: total_results, page, total_pages, has_next_page, currency (CAD), the facets Best Buy offers for this search with each value's count and path, and per product its SKU, name, link, image, price, regular price, environmental handling fee (included in the price in Quebec and New Brunswick, as on the site), sale end date, availability and store pickup in Best Buy's words, rating, review count, category, seller (a Marketplace seller's name, or null when Best Buy sells it), whether it is a Marketplace offer, sponsored, on clearance, online only or in store only. A query with no match returns an empty list; a page past the last one returns an empty list with has_next_page false. A postal code that Best Buy does not know fails with an error that says so.

- Site: bestbuy.ca
- Address: `reduck/bestbuy.ca/search-products`
- Updated: 2026-12-23 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bestbuy.ca/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bestbuy.ca/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `lang` (string, optional): Language of the site: en-CA (English) or fr-CA (French). Names and links come back in that language.
- `page` (integer, optional): Result page, 24 results a page. has_next_page says when to stop.
- `path` (string, optional): Filters, as the path of one facet value from facets of an earlier call for the same query, e.g. "currentoffers0enrchstring:On Sale". A value's path already holds the filters selected in that call, so pass the path of the last value picked. Omit for no filter.
- `sort` (string, optional): Sort order: relevance (Best Match, the default), price-asc (price low to high), price-desc (price high to low).
- `region` (string, optional): Canadian province code (ON, QC, BC, AB...) to shop from when zipCode is not given. Not used with zipCode, whose province applies.
- `zipCode` (string, optional): Canadian postal code to shop from, e.g. "V6B 1A1": availability and prices are for that place. Default: Best Buy's own postal code for region (M5G 2C3, Toronto, for ON).

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `facets` (array, required)
- `currency` (string, required): ISO 4217 code of every price: CAD.
- `total_pages` (integer | null, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)
- `redirect_url` (string | null, optional): The page Best Buy sends this query to instead of results (a brand store, a category), when it does.

## FAQ

### What does "Search Best Buy Canada products" do?

Search Best Buy Canada (bestbuy.ca) by free-text query, in English or French, with its sort order and its left-column filters (Current Offers such as On Sale or Open Box, brand, condition, price band, seller and the product's own attributes), passed as the filter path that facets returns. zipCode sets the Canadian postal code to shop from, and ships_to names the one used (Toronto by default); Best Buy Canada delivers in Canada only. Returns one page of 24 results: total_results, page, total_pages, has_next_page, currency (CAD), the facets Best Buy offers for this search with each value's count and path, and per product its SKU, name, link, image, price, regular price, environmental handling fee (included in the price in Quebec and New Brunswick, as on the site), sale end date, availability and store pickup in Best Buy's words, rating, review count, category, seller (a Marketplace seller's name, or null when Best Buy sells it), whether it is a Marketplace offer, sponsored, on clearance, online only or in store only. A query with no match returns an empty list; a page past the last one returns an empty list with has_next_page false. A postal code that Best Buy does not know fails with an error that says so.

### How do I automatically search Best Buy Canada products on bestbuy.ca?

Ask an AI agent connected to Reduck to run reduck/bestbuy.ca/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bestbuy.ca/search-products

### Is there a bestbuy.ca API to search Best Buy Canada products?

You do not need one. "Search Best Buy Canada products" drives the real bestbuy.ca pages in a browser, so it works whether or not bestbuy.ca offers an API for this.

### What information do I need to provide?

Required: query. Optional: lang, page, path, sort, region, zipCode.

### What does it return?

It returns page, items, query, facets, currency, total_pages, redirect_url, has_next_page, total_results.

### Do I need to be logged in to bestbuy.ca?

No. It only uses pages of bestbuy.ca that are reachable without signing in.

### Does it change anything on bestbuy.ca, or only read data?

It only reads. It looks things up on bestbuy.ca and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bestbuy.ca/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bestbuy.ca/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bestbuy.ca/search-products
