# List Bulk deals

Automatically list Bulk deals on bulk.com. List the products of a deals page of Bulk's UK store (bulk.com/uk), 20 a page: by default its Offers page, or another page of its Offers menu (Clearance, Money Saving Menu, ...) by the id from tabs. Each deal gives its name and variant, URL, SKU, price and price before the discount in pounds, the sale text (e.g. "Winter Restock: Up to 75% off - no code required"), picture, rating and review count, and badge. Takes the page's sort (price low to high, high to low) and its filters, whose values facets gives. Returns the tabs of the Offers menu, the total count and whether a next page exists. A page with no deal today returns an empty list.

- Site: bulk.com
- Address: `reduck/bulk.com/list_deals`
- Updated: 2026-12-14 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bulk.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bulk.com/list_deals
```

## Input

- `tab` (string, optional): A page of the Offers menu, by its id from tabs (e.g. "special-sale" for Clearance). Omit for the Offers page (todays-offers).
- `page` (integer, optional): Result page, 20 a page. has_next_page says when to stop.
- `sort` (string, optional): relevance (the page's own order), price-asc, price-desc.
- `filters` (array, optional): Filters as facet:value from facets of an earlier call, e.g. "bp_flavour_label:Chocolate".

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required): The pages of the site's Offers menu.
- `deals` (array, required)
- `facets` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "List Bulk deals" do?

List the products of a deals page of Bulk's UK store (bulk.com/uk), 20 a page: by default its Offers page, or another page of its Offers menu (Clearance, Money Saving Menu, ...) by the id from tabs. Each deal gives its name and variant, URL, SKU, price and price before the discount in pounds, the sale text (e.g. "Winter Restock: Up to 75% off - no code required"), picture, rating and review count, and badge. Takes the page's sort (price low to high, high to low) and its filters, whose values facets gives. Returns the tabs of the Offers menu, the total count and whether a next page exists. A page with no deal today returns an empty list.

### How do I automatically list Bulk deals on bulk.com?

Ask an AI agent connected to Reduck to run reduck/bulk.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bulk.com/list_deals

### Is there a bulk.com API to list Bulk deals?

You do not need one. "List Bulk deals" drives the real bulk.com pages in a browser, so it works whether or not bulk.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, filters.

### What does it return?

It returns tab, url, page, tabs, deals, facets, currency, has_next_page, total_results.

### Do I need to be logged in to bulk.com?

No. It only uses pages of bulk.com that are reachable without signing in.

### Does it change anything on bulk.com, or only read data?

It only reads. It looks things up on bulk.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bulk.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bulk.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bulk.com/list_deals
