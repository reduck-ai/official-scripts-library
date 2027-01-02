# Search COS products

Automatically search COS products on cos.com. Search COS (cos.com, the fashion brand) by free text, one page of up to 60 products at a time, with the shop's own sort orders and filters (gender, product type, colour, material, fit, size, sale). Each product has its id, name, link, price, price before a discount, lowest price of the last 30 days when reduced, currency, pictures, colours, and whether it is new, on sale and in stock. country picks the store to buy from and its currency (the United Kingdom by default); a country with several languages also takes language. refinements lists the filters of this search with the values to pass back. The results show no rating, no delivery line and no stock line: Get COS product gives them. The shop matches loosely, so an unusual word can return products that only look like it. A search with no match, and a page past the last one, return an empty list.

- Site: cos.com
- Address: `reduck/cos.com/search-products`
- Updated: 2027-01-01 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cos.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cos.com/search-products
```

## Input

- `query` (string, required): Words to search for, in the language of the store, or a product id.
- `page` (integer, optional): Result page, from 1.
- `sort` (string, optional): Order of the results, as the shop offers it.
- `limit` (integer, optional): Products per page.
- `country` (string, optional): Country to deliver to, as a two-letter code (GB, US, DE, FR, NL, BE...). It picks the store, its prices and its currency. Default GB.
- `language` (string, optional): Language of the store, for a country with several: de or en for DE, de, fr or en for CH, en or fr for CA. Default: the main one.
- `refinements` (array, optional): Filters as group:value, taken from refinements of an earlier call in the same country, for example gender:female or color_filter:black. Values of one group are combined. statuses_gb:on_sale (with the store's code) keeps the reduced products.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer, required)
- `country` (string, required)
- `refinements` (array, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "Search COS products" do?

Search COS (cos.com, the fashion brand) by free text, one page of up to 60 products at a time, with the shop's own sort orders and filters (gender, product type, colour, material, fit, size, sale). Each product has its id, name, link, price, price before a discount, lowest price of the last 30 days when reduced, currency, pictures, colours, and whether it is new, on sale and in stock. country picks the store to buy from and its currency (the United Kingdom by default); a country with several languages also takes language. refinements lists the filters of this search with the values to pass back. The results show no rating, no delivery line and no stock line: Get COS product gives them. The shop matches loosely, so an unusual word can return products that only look like it. A search with no match, and a page past the last one, return an empty list.

### How do I automatically search COS products on cos.com?

Ask an AI agent connected to Reduck to run reduck/cos.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cos.com/search-products

### Is there a cos.com API to search COS products?

You do not need one. "Search COS products" drives the real cos.com pages in a browser, so it works whether or not cos.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, country, language, refinements.

### What does it return?

It returns page, items, query, total, country, refinements, has_next_page.

### Do I need to be logged in to cos.com?

No. It only uses pages of cos.com that are reachable without signing in.

### Does it change anything on cos.com, or only read data?

It only reads. It looks things up on cos.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cos.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cos.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cos.com/search-products
