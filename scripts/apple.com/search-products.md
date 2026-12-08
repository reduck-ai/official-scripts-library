# Search Apple Store products

Automatically search Apple Store products on apple.com. Search the US Apple Store for products and accessories by keyword.

- Site: apple.com
- Address: `reduck/apple.com/search-products`
- Updated: 2026-12-07 (v5)
- Author: Reduck AI (reduck)

## About

Use it to compare Apple products and prices. You get the total number of results, the page count and, for each product, its part number, name, link, price, image and colors. It returns one results page at a time. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/apple.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/apple.com/search-products
```

## Input

- `query` (string, required): Search keywords, in any language, for example "usb-c cable" or "câble usb-c".
- `page` (integer, optional): Results page number, starting at 1. The store shows up to 30 products per page.
- `sort` (string, optional): Order of the results, as the store offers it: relevance, best sellers, newest, price low to high, price high to low.
- `country` (string, optional): The Apple Store to search: us (English, US dollars), fr (French, euros) or de (German, euros).

## Output

- `page` (integer, required)
- `items` (array, required): The products of this page, in the store's order. Empty when nothing matches.
- `query` (string, required)
- `country` (string, required): The store searched: us, fr or de.
- `has_next_page` (boolean, required): False on the last page and when nothing matches.
- `sort` (string, optional): The order the store applied.
- `total_pages` (integer | null, optional)
- `total_results` (integer | null, optional): Number of products found, across all pages.

## FAQ

### What does "Search Apple Store products" do?

Search the Apple Store of the US, France or Germany for products and accessories with a keyword, in any of the store's sort orders, one page of up to 30 results at a time. Returns the total number of results, the page count, whether a next page exists and, for each product, its part number, name, link, price and currency, every image, colors and labels (New, Only at Apple). Devices such as AirPods, iPhone and iPad link to their configuration page, which Get Apple Store product reads. A search with no match, and a page past the last one, return an empty list. The Apple Store shows no customer ratings.

### How do I automatically search Apple Store products on apple.com?

Ask an AI agent connected to Reduck to run reduck/apple.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/apple.com/search-products

### Is there a apple.com API to search Apple Store products?

You do not need one. "Search Apple Store products" drives the real apple.com pages in a browser, so it works whether or not apple.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, country.

### What does it return?

It returns page, sort, items, query, country, total_pages, has_next_page, total_results.

### Do I need to be logged in to apple.com?

No. It only uses pages of apple.com that are reachable without signing in.

### Does it change anything on apple.com, or only read data?

It only reads. It looks things up on apple.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/apple.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/apple.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/apple.com/search-products
