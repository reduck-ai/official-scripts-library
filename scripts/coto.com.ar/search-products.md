# Search Coto products

Automatically search Coto products on coto.com.ar. Search Coto (coto.com.ar), the Argentine supermarket that also sells appliances, clothing and homeware, by free text, barcode or product code, 24 results a page, with the site's sort orders and filters (category, brand, offers and more). Returns the total count, has_next_page and, for each product, its id, link, name, brand, barcode, price in Argentine pesos, the regular price when a discount lowers it, price per litre or kilo, installments, picture and promotions in the site's words. price is what any shopper pays for one unit. coupon says how to pay less, in the site's words: buy several units ("Llevando 2 2x1 $2.128,00") or be a member of the Comunidad programme; promotions gives the same offers in detail. Set include_filters to get the filter values of a search, to pass back in filters. Prices are those Coto shows to a visitor who is not signed in; a delivery address can only be chosen in an account. Results show no rating, stock or delivery line, so those fields are null. For words it does not know, Coto often lists loosely related products instead of none.

- Site: coto.com.ar
- Address: `reduck/coto.com.ar/search-products`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/coto.com.ar/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/coto.com.ar/search-products
```

## Input

- `query` (string, required): Free text in Spanish ("leche descremada"), a barcode (EAN), or Coto's product code (PLU, up to 8 digits).
- `page` (integer, optional): Result page, 24 products a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance-descending (Lo más relevante, the default), name A to Z or Z to A, price low to high or high to low (Coto sorts by the regular price).
- `limit` (integer, optional): Most products to return from the page.
- `filters` (array, optional): The site's filters, each as id:value from filters of an earlier search, for example "product_brand:ARCOR", "sale_type:2X1" or "group_id:catv00001254" (a category). Values of one filter are alternatives; different filters all apply.
- `include_filters` (boolean, optional): Also return the filters this search offers, with their values and counts.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `filters` (array | null, optional): The filters this search offers. Null unless include_filters is set.

## FAQ

### What does "Search Coto products" do?

Search Coto (coto.com.ar), the Argentine supermarket that also sells appliances, clothing and homeware, by free text, barcode or product code, 24 results a page, with the site's sort orders and filters (category, brand, offers and more). Returns the total count, has_next_page and, for each product, its id, link, name, brand, barcode, price in Argentine pesos, the regular price when a discount lowers it, price per litre or kilo, installments, picture and promotions in the site's words. price is what any shopper pays for one unit. coupon says how to pay less, in the site's words: buy several units ("Llevando 2 2x1 $2.128,00") or be a member of the Comunidad programme; promotions gives the same offers in detail. Set include_filters to get the filter values of a search, to pass back in filters. Prices are those Coto shows to a visitor who is not signed in; a delivery address can only be chosen in an account. Results show no rating, stock or delivery line, so those fields are null. For words it does not know, Coto often lists loosely related products instead of none.

### How do I automatically search Coto products on coto.com.ar?

Ask an AI agent connected to Reduck to run reduck/coto.com.ar/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coto.com.ar/search-products

### Is there a coto.com.ar API to search Coto products?

You do not need one. "Search Coto products" drives the real coto.com.ar pages in a browser, so it works whether or not coto.com.ar offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters, include_filters.

### What does it return?

It returns url, page, items, query, filters, currency, has_next_page, total_results.

### Do I need to be logged in to coto.com.ar?

No. It only uses pages of coto.com.ar that are reachable without signing in.

### Does it change anything on coto.com.ar, or only read data?

It only reads. It looks things up on coto.com.ar and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/coto.com.ar/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coto.com.ar/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/coto.com.ar/search-products
