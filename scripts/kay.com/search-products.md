# Search Kay Jewelers products

Automatically search Kay Jewelers products on kay.com. Search kay.com (Kay Jewelers, US store, prices in USD): one page of products for the words given, each with its id, URL, name, price, price before discount and discount, pictures, the delivery promise the card shows, specials such as Holiday Deal or Closeout, rating and review count. Optional sort by price and filters taken from the filters this script returns (style, metal, price range, quick ship and more). Pass next_page back as page for the next page; it is null on the last page. A search with no match returns an empty list.

- Site: kay.com
- Address: `reduck/kay.com/search-products`
- Updated: 2026-12-19 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/kay.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/kay.com/search-products
```

## Input

- `query` (string, required): The words to search for.
- `page` (integer, optional): Page of results, from 1.
- `sort` (string, optional): The site's Sort By. Price low to high sorts by the lowest price of any option of a product, as the site does.
- `limit` (integer, optional): Products per page (the site shows 40).
- `filters` (array, optional): Filters as field:value, taken from the value of an option in filters of an earlier call (for example v_facetStyle_uFilter:Halo). Values of one field are combined with OR.

## Output

- `items` (array, required)
- `total_results` (integer | null, required)
- `page` (integer, optional)
- `query` (string, optional)
- `filters` (array, optional)
- `currency` (string, optional)
- `next_page` (integer | null, optional)

## FAQ

### What does "Search Kay Jewelers products" do?

Search kay.com (Kay Jewelers, US store, prices in USD): one page of products for the words given, each with its id, URL, name, price, price before discount and discount, pictures, the delivery promise the card shows, specials such as Holiday Deal or Closeout, rating and review count. Optional sort by price and filters taken from the filters this script returns (style, metal, price range, quick ship and more). Pass next_page back as page for the next page; it is null on the last page. A search with no match returns an empty list.

### How do I automatically search Kay Jewelers products on kay.com?

Ask an AI agent connected to Reduck to run reduck/kay.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/kay.com/search-products

### Is there a kay.com API to search Kay Jewelers products?

You do not need one. "Search Kay Jewelers products" drives the real kay.com pages in a browser, so it works whether or not kay.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters.

### What does it return?

It returns page, items, query, filters, currency, next_page, total_results.

### Do I need to be logged in to kay.com?

No. It only uses pages of kay.com that are reachable without signing in.

### Does it change anything on kay.com, or only read data?

It only reads. It looks things up on kay.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/kay.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/kay.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/kay.com/search-products
