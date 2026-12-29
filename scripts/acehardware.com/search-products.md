# Search Ace Hardware products

Automatically search Ace Hardware products on acehardware.com. Search acehardware.com by free text, with its sort orders and the filters of its left column (category, brand, price range, special offers such as Sale, Ace Rewards or Clearance, customer rating), 30 results a page. Returns the total count, has_next_page, the filters the page offers with their values, and items: item number, name, URL, brand, price and the struck-through price before a discount, coupon (what to do to pay less, such as "$30.00 off Ace Rewards Exclusive"), currency, images, rating and review count, badges such as Sale, and the pickup and shipping lines for the store ships_to names. zipCode sets the nearest store to a US ZIP code; without it, the site picks one from the browser's location. A search for an exact model can return the one product whose page the site opens. A search that finds nothing, that the site answers with a service page, or a page past the last one, returns an empty list.

- Site: acehardware.com
- Address: `reduck/acehardware.com/search-products`
- Updated: 2026-12-28 (v7)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/acehardware.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/acehardware.com/search-products
```

## Input

- `query` (string, required): Free-text search, as typed in the site's search box.
- `page` (integer, optional): Result page, 30 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: price asc (Price: Low to High), price desc, productName asc (A-Z), productName desc, createDate desc (most recent first), createDate asc. Omit for the site's default (Recommended).
- `filters` (array, optional): Filters of the left column, each as the value field of filters in an earlier result, e.g. "tenant~promotional-code:sale" (Sale), "tenant~brand-name-attribute:craftsman", "price:[25 TO 50]", "tenant~rating:[4 TO *]". Values of different groups all apply.
- `zipCode` (string, optional): A US ZIP code: the results are read for the nearest Ace store to it, as the site's store picker sets it. Omit for the store the site picks from the browser's location.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)
- `store` (string | null, optional): The store the cards show pickup for.

## FAQ

### What does "Search Ace Hardware products" do?

Search acehardware.com by free text, with its sort orders and the filters of its left column (category, brand, price range, special offers such as Sale, Ace Rewards or Clearance, customer rating), 30 results a page. Returns the total count, has_next_page, the filters the page offers with their values, and items: item number, name, URL, brand, price and the struck-through price before a discount, coupon (what to do to pay less, such as "$30.00 off Ace Rewards Exclusive"), currency, images, rating and review count, badges such as Sale, and the pickup and shipping lines for the store ships_to names. zipCode sets the nearest store to a US ZIP code; without it, the site picks one from the browser's location. A search for an exact model can return the one product whose page the site opens. A search that finds nothing, that the site answers with a service page, or a page past the last one, returns an empty list.

### How do I automatically search Ace Hardware products on acehardware.com?

Ask an AI agent connected to Reduck to run reduck/acehardware.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/acehardware.com/search-products

### Is there a acehardware.com API to search Ace Hardware products?

You do not need one. "Search Ace Hardware products" drives the real acehardware.com pages in a browser, so it works whether or not acehardware.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, zipCode.

### What does it return?

It returns url, page, items, query, store, filters, currency, has_next_page, total_results.

### Do I need to be logged in to acehardware.com?

No. It only uses pages of acehardware.com that are reachable without signing in.

### Does it change anything on acehardware.com, or only read data?

It only reads. It looks things up on acehardware.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/acehardware.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/acehardware.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/acehardware.com/search-products
