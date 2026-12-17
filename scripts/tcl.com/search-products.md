# Search TCL US store products

Automatically search TCL US store products on tcl.com. Search the products of the TCL US online store (us.tcl.com) by free-text query, with the store's own filters (technology, screen size, features, series, price band, operating system…), one page of results at a time. Each item has the product id, model title, full name, series label, URL, image, the SKU and size the card shows, its price and regular price (with the store's labels and savings badge when it is on sale), and every size with its own price. Returns the filters the store offers for this search, with the value to pass back in filters, the store's result count, and has_next_page. The store offers no sort order on search. An empty list means nothing matches. A filter the page does not offer is refused.

- Site: tcl.com
- Address: `reduck/tcl.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/tcl.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/tcl.com/search-products
```

## Input

- `query` (string, required): Free-text search query, e.g. "soundbar" or "65 inch".
- `page` (integer, optional): Result page; has_next_page says when to stop.
- `limit` (integer, optional): Return at most this many items of the page. Default: every item of the page.
- `filters` (array, optional): Store filters as name=value, taken from filters[].options[].param of an earlier call for the same query, e.g. filter.p.m.custom.operating=gid://shopify/Metaobject/161608630337. Values of one filter are alternatives; different filters all apply.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `currency` (string, required): ISO 4217 code of every price.
- `has_next_page` (boolean, required)
- `complete` (boolean, optional): False when limit cut the items of the page.
- `total_results` (integer | null, optional): The count the store shows for the search (it can include pages that are not products).

## FAQ

### What does "Search TCL US store products" do?

Search the products of the TCL US online store (us.tcl.com) by free-text query, with the store's own filters (technology, screen size, features, series, price band, operating system…), one page of results at a time. Each item has the product id, model title, full name, series label, URL, image, the SKU and size the card shows, its price and regular price (with the store's labels and savings badge when it is on sale), and every size with its own price. Returns the filters the store offers for this search, with the value to pass back in filters, the store's result count, and has_next_page. The store offers no sort order on search. An empty list means nothing matches. A filter the page does not offer is refused.

### How do I automatically search TCL US store products on tcl.com?

Ask an AI agent connected to Reduck to run reduck/tcl.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tcl.com/search-products

### Is there a tcl.com API to search TCL US store products?

You do not need one. "Search TCL US store products" drives the real tcl.com pages in a browser, so it works whether or not tcl.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, limit, filters.

### What does it return?

It returns url, page, items, query, filters, complete, currency, has_next_page, total_results.

### Do I need to be logged in to tcl.com?

No. It only uses pages of tcl.com that are reachable without signing in.

### Does it change anything on tcl.com, or only read data?

It only reads. It looks things up on tcl.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/tcl.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tcl.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/tcl.com/search-products
