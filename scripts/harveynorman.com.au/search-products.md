# Search Harvey Norman Australia products

Automatically search Harvey Norman Australia products on harveynorman.com.au. Search Harvey Norman Australia (harveynorman.com.au) by free text, with the shop's sort orders and its filters (product type, brand, price range, current offers, colour and the others it offers for the search). Returns one page of up to 40 results with the total count, whether there is a next page, the filters with their values, and items: id (Get Harvey Norman Australia product takes it), SKU, link, name, price in Australian dollars, the offer label beside the price as the shop writes it (for example "SAVE $335" or "HOT DEAL"), the badge (for example "ONLINE ONLY"), the bonus offer, picture, rating and review count. The shop shows no price before a discount, so list_price is null. A product with "Contact us for price" has a null price. The cards show no delivery and no place: Get Harvey Norman Australia product gives them for a postcode. A search with no match returns an empty list.

- Site: harveynorman.com.au
- Address: `reduck/harveynorman.com.au/search-products`
- Updated: 2026-12-25 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/harveynorman.com.au/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/harveynorman.com.au/search-products
```

## Input

- `query` (string, required): The words to search, e.g. dyson vacuum.
- `page` (integer, optional): The page of results, 40 products a page.
- `sort` (string, optional): The order of the results, one of the shop's own.
- `limit` (integer, optional): The most products to return from the page.
- `filters` (array, optional): Filters as facet:value, taken from facets of an earlier call with the same query, e.g. def_general_brand:Dyson or price_bracket:000200-000500. Two values of one facet give the products that have either.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer, required)
- `facets` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `url` (string, optional)

## FAQ

### What does "Search Harvey Norman Australia products" do?

Search Harvey Norman Australia (harveynorman.com.au) by free text, with the shop's sort orders and its filters (product type, brand, price range, current offers, colour and the others it offers for the search). Returns one page of up to 40 results with the total count, whether there is a next page, the filters with their values, and items: id (Get Harvey Norman Australia product takes it), SKU, link, name, price in Australian dollars, the offer label beside the price as the shop writes it (for example "SAVE $335" or "HOT DEAL"), the badge (for example "ONLINE ONLY"), the bonus offer, picture, rating and review count. The shop shows no price before a discount, so list_price is null. A product with "Contact us for price" has a null price. The cards show no delivery and no place: Get Harvey Norman Australia product gives them for a postcode. A search with no match returns an empty list.

### How do I automatically search Harvey Norman Australia products on harveynorman.com.au?

Ask an AI agent connected to Reduck to run reduck/harveynorman.com.au/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/harveynorman.com.au/search-products

### Is there a harveynorman.com.au API to search Harvey Norman Australia products?

You do not need one. "Search Harvey Norman Australia products" drives the real harveynorman.com.au pages in a browser, so it works whether or not harveynorman.com.au offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters.

### What does it return?

It returns url, page, items, query, total, facets, currency, has_next_page.

### Do I need to be logged in to harveynorman.com.au?

No. It only uses pages of harveynorman.com.au that are reachable without signing in.

### Does it change anything on harveynorman.com.au, or only read data?

It only reads. It looks things up on harveynorman.com.au and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/harveynorman.com.au/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/harveynorman.com.au/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/harveynorman.com.au/search-products
