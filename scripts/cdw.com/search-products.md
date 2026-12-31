# Search CDW products

Automatically search CDW products on cdw.com. Search the products of CDW (cdw.com, US) by free-text query, one results page at a time, in the site's order or one of its sorts (best match, best sellers, most reviews, new arrivals, price low to high, price high to low, top rated), with 24, 48 or 72 products per page and the filters the results page offers (taken from the filters output, for example a brand, a price band, in stock). Each product has its CDW product code and link, manufacturer part number, title, image, the advertised price and the struck-through price before a discount in US dollars, the price label and the stock line as the page writes them. Returns the total number of results, the filters the page offers with their counts, and next_page (null on the last page). CDW can narrow a query to one category on its own. A query with no match returns an empty list. A filter the page does not offer is refused.

- Site: cdw.com
- Address: `reduck/cdw.com/search-products`
- Updated: 2026-12-30 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cdw.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cdw.com/search-products
```

## Input

- `query` (string, required): The search text.
- `page` (integer, optional): The results page, from 1; next_page of the previous call.
- `sort` (string, optional): BestMatch (the site's order), TopSellersCombinedDesc (best sellers), MostRated (most reviews), DateSellStart (new arrivals), PriceAsc, PriceDesc, TopRated.
- `filters` (array, optional): Filter ids as key:value, taken from the filters output of an earlier call with the same query (for example b:LOG for the brand Logitech).
- `zipCode` (string, optional): A US ZIP code: the stock and delivery lines are for delivery there. Without it, the site's default ZIP code.
- `page_size` (integer, optional)

## Output

- `url` (string, required)
- `items` (array, required)
- `filters` (array, required)
- `next_page` (integer | null, required): Pass it back as page; null on the last page.
- `page` (integer, optional)
- `currency` (string, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search CDW products" do?

Search the products of CDW (cdw.com, US) by free-text query, one results page at a time, in the site's order or one of its sorts (best match, best sellers, most reviews, new arrivals, price low to high, price high to low, top rated), with 24, 48 or 72 products per page and the filters the results page offers (taken from the filters output, for example a brand, a price band, in stock). Each product has its CDW product code and link, manufacturer part number, title, image, the advertised price and the struck-through price before a discount in US dollars, the price label and the stock line as the page writes them. Returns the total number of results, the filters the page offers with their counts, and next_page (null on the last page). CDW can narrow a query to one category on its own. A query with no match returns an empty list. A filter the page does not offer is refused.

### How do I automatically search CDW products on cdw.com?

Ask an AI agent connected to Reduck to run reduck/cdw.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cdw.com/search-products

### Is there a cdw.com API to search CDW products?

You do not need one. "Search CDW products" drives the real cdw.com pages in a browser, so it works whether or not cdw.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, zipCode, page_size.

### What does it return?

It returns url, page, items, filters, currency, next_page, total_results.

### Do I need to be logged in to cdw.com?

No. It only uses pages of cdw.com that are reachable without signing in.

### Does it change anything on cdw.com, or only read data?

It only reads. It looks things up on cdw.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cdw.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cdw.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cdw.com/search-products
