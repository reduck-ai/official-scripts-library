# Search Philips US products

Automatically search Philips US products on usa.philips.com. Search the products of the Philips US store (usa.philips.com) by free-text query or model number, with the store's minimum customer rating filter, one page of 10 results at a time as the site pages them. Each item has its model number, title, product URL, picture, average rating, key features, price and the price before a discount in US dollars with the label the page gives it ("Suggested retail price", "Price was"), and whether it can be added to the cart now (a product out of stock offers Notify me instead). total_results is the number of results for the query and filter; pass next_page back as page, it is null on the last page. A query with no result returns an empty list. Results without a product page of the store (support articles) are not returned.

- Site: usa.philips.com
- Address: `reduck/usa.philips.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/usa.philips.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/usa.philips.com/search-products
```

## Input

- `query` (string, required): Words or a model number, as typed in the site's search box (for example toothbrush, or HX9990/12).
- `page` (integer, optional): Page of 10 results, from next_page of the previous call.
- `min_rating` (integer, optional): The site's Rating filter: 5, or 4, 3, 2 and up. Omit for all.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `url` (string, optional)
- `next_page` (integer | null, optional): Pass it back as page; null on the last page.
- `total_results` (integer | null, optional)

## FAQ

### What does "Search Philips US products" do?

Search the products of the Philips US store (usa.philips.com) by free-text query or model number, with the store's minimum customer rating filter, one page of 10 results at a time as the site pages them. Each item has its model number, title, product URL, picture, average rating, key features, price and the price before a discount in US dollars with the label the page gives it ("Suggested retail price", "Price was"), and whether it can be added to the cart now (a product out of stock offers Notify me instead). total_results is the number of results for the query and filter; pass next_page back as page, it is null on the last page. A query with no result returns an empty list. Results without a product page of the store (support articles) are not returned.

### How do I automatically search Philips US products on usa.philips.com?

Ask an AI agent connected to Reduck to run reduck/usa.philips.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/usa.philips.com/search-products

### Is there a usa.philips.com API to search Philips US products?

You do not need one. "Search Philips US products" drives the real usa.philips.com pages in a browser, so it works whether or not usa.philips.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, min_rating.

### What does it return?

It returns url, page, items, query, next_page, total_results.

### Do I need to be logged in to usa.philips.com?

No. It only uses pages of usa.philips.com that are reachable without signing in.

### Does it change anything on usa.philips.com, or only read data?

It only reads. It looks things up on usa.philips.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/usa.philips.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/usa.philips.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/usa.philips.com/search-products
