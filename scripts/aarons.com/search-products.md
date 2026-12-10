# Search Aaron's products

Automatically search Aaron's products on aarons.com. Search Aaron's (rent-to-own) products by free-text query, with the site's sort orders and the filters of its left column (category, sub-category, brand and others), up to a limit. Returns the items in page order, each with its SKU, URL, title, brand, picture, deal badge and sale label, the weekly and monthly lease price with the price before the discount and the term (Own it in 78 weeks), rating and review count; plus the result count, whether more results exist, the filters the search offers (ids to pass back in refinements, with counts) and the sort ids. Prices are lease payments as the site shows them, not purchase prices; Aaron's shows them only to a browser with a delivery location (store) set.

- Site: aarons.com
- Address: `reduck/aarons.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aarons.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aarons.com/search-products
```

## Input

- `query` (string, required): Free-text search query, as typed in the site's search box.
- `sort` (string, optional): Sort order: relevance (Best Matches, the default) or an id from sorts, e.g. price_sort_EC9P19_asc (Payment: Low to High), rating_sort, newest_sort, sales30days_sort.
- `limit` (integer, optional): Maximum number of items to return (the site shows 20 at a time and loads more on View More Products).
- `refinements` (array, optional): Filters to apply, each an id from filters, as attribute:value, e.g. "__primary_category.0:Electronics" or "brand:Samsung". Values of one attribute are alternatives; different attributes all apply.

## Output

- `url` (string, required): The search page read.
- `sort` (string, required): The sort applied.
- `items` (array, required): The results in page order.
- `query` (string, required): The query searched.
- `sorts` (array, required): The sort orders the site offers.
- `filters` (array, required): The filters the search offers.
- `has_more` (boolean, required): True when the search has more results than the items returned.
- `total_results` (integer | null, optional): The result count the page states (e.g. 71 Results for "tv").

## FAQ

### What does "Search Aaron's products" do?

Search Aaron's (rent-to-own) products by free-text query, with the site's sort orders and the filters of its left column (category, sub-category, brand and others), up to a limit. Returns the items in page order, each with its SKU, URL, title, brand, picture, deal badge and sale label, the weekly and monthly lease price with the price before the discount and the term (Own it in 78 weeks), rating and review count; plus the result count, whether more results exist, the filters the search offers (ids to pass back in refinements, with counts) and the sort ids. Prices are lease payments as the site shows them, not purchase prices; Aaron's shows them only to a browser with a delivery location (store) set.

### How do I automatically search Aaron's products on aarons.com?

Ask an AI agent connected to Reduck to run reduck/aarons.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aarons.com/search-products

### Is there a aarons.com API to search Aaron's products?

You do not need one. "Search Aaron's products" drives the real aarons.com pages in a browser, so it works whether or not aarons.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: sort, limit, refinements.

### What does it return?

It returns url, sort, items, query, sorts, filters, has_more, total_results.

### Do I need to be logged in to aarons.com?

No. It only uses pages of aarons.com that are reachable without signing in.

### Does it change anything on aarons.com, or only read data?

It only reads. It looks things up on aarons.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aarons.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aarons.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aarons.com/search-products
