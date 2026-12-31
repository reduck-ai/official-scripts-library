# Search Canac products

Automatically search Canac products on canac.ca. Search the products of Canac (canac.ca, hardware stores in Quebec, Canada) by words or product code, with Canac's own sort, filters and pages. Each product has its product code, URL, name, price in Canadian dollars with its unit, price before a discount, badge (special, flyer, clearance), picture and stock at the store. Flooring is priced by the square foot here: get-product gives the price of the box. Canac hides some prices online: price is then null and price_text says so. Canac corrects misspelled words: corrected_query says which words it searched. For a few words, such as gift card, Canac opens an information page and no results: the run then fails and names that page. zipCode sets the store that delivers to a Quebec postal code; without it, the store is the one Canac picks for the browser. The results show no rating and no delivery line. filters returns the filters that the same search takes. A search with no match returns an empty list.

- Site: canac.ca
- Address: `reduck/canac.ca/search-products`
- Updated: 2026-12-29 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/canac.ca/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/canac.ca/search-products
```

## Input

- `query` (string, required): Words, in the language of the site searched, or a product code.
- `page` (integer, optional)
- `sort` (string, optional)
- `limit` (integer, optional): Products per page. Canac shows 48.
- `filters` (array, optional): Filters of the site, by their id from filters of an earlier run, for example ec_prd_brand:DEWALT. Values of one filter are alternatives; different filters all apply.
- `zipCode` (string, optional): A Quebec postal code, for example G1V 2M2: prices and stock are those of the store that delivers to it.
- `language` (string, optional): The language of the site. The French site is the main one.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `store` (object, required): The store whose prices and stock are read.
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `filters` (array, optional)
- `corrected_query` (string | null, optional): The words Canac searched in place of the query. Null when it kept them.

## FAQ

### What does "Search Canac products" do?

Search the products of Canac (canac.ca, hardware stores in Quebec, Canada) by words or product code, with Canac's own sort, filters and pages. Each product has its product code, URL, name, price in Canadian dollars with its unit, price before a discount, badge (special, flyer, clearance), picture and stock at the store. Flooring is priced by the square foot here: get-product gives the price of the box. Canac hides some prices online: price is then null and price_text says so. Canac corrects misspelled words: corrected_query says which words it searched. For a few words, such as gift card, Canac opens an information page and no results: the run then fails and names that page. zipCode sets the store that delivers to a Quebec postal code; without it, the store is the one Canac picks for the browser. The results show no rating and no delivery line. filters returns the filters that the same search takes. A search with no match returns an empty list.

### How do I automatically search Canac products on canac.ca?

Ask an AI agent connected to Reduck to run reduck/canac.ca/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/canac.ca/search-products

### Is there a canac.ca API to search Canac products?

You do not need one. "Search Canac products" drives the real canac.ca pages in a browser, so it works whether or not canac.ca offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters, zipCode, language.

### What does it return?

It returns url, page, items, query, store, filters, currency, has_next_page, total_results, corrected_query.

### Do I need to be logged in to canac.ca?

No. It only uses pages of canac.ca that are reachable without signing in.

### Does it change anything on canac.ca, or only read data?

It only reads. It looks things up on canac.ca and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/canac.ca/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/canac.ca/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/canac.ca/search-products
