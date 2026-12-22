# Search deporvillage.com products

Automatically search deporvillage.com products on deporvillage.com. Searches the deporvillage.com (Spain) catalogue by words, with the site's filters (brand, gender, category, size, color), a price range and a price sort, one page at a time. Each product has its name, brand, price and recommended price in EUR, pictures, sizes and stock, and the URL that Get deporvillage.com product takes. A search card shows no rating and no delivery line: those fields are null. A search with no match returns an empty list (the site then shows only a spinner, and its data counts 0 results).

- Site: deporvillage.com
- Address: `reduck/deporvillage.com/search-products`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/deporvillage.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/deporvillage.com/search-products
```

## Input

- `query` (string, required): The words to search for, e.g. "zapatillas running".
- `sort` (string, optional): priceAsc: lowest price first. priceDesc: highest price first. Without it, the site sorts by popularity.
- `price` (object, optional): A price range in EUR. `price_range` of a previous result gives the bounds.
- `cursor` (string, optional): The next_cursor of a previous result, to read the next page.
- `filters` (array, optional): Filters of the site, each as id:value, e.g. "brands:ASICS", "gender:Mujer", "sizes:42". The ids and values are in `filters` of a previous result. Values of one id are alternatives; different ids all apply.

## Output

- `url` (string, optional)
- `page` (integer, optional)
- `items` (array, optional): The products of this page, in the order of the site.
- `query` (string, optional)
- `total` (integer, optional): The number of products that match.
- `filters` (array, optional): The filters the site offers for this search, with the product count of each value.
- `currency` (string | null, optional): ISO 4217 code of the prices: EUR.
- `page_count` (integer, optional)
- `next_cursor` (string | null, optional): Null on the last page.
- `price_range` (object | null, optional)

## FAQ

### What does "Search deporvillage.com products" do?

Searches the deporvillage.com (Spain) catalogue by words, with the site's filters (brand, gender, category, size, color), a price range and a price sort, one page at a time. Each product has its name, brand, price and recommended price in EUR, pictures, sizes and stock, and the URL that Get deporvillage.com product takes. A search card shows no rating and no delivery line: those fields are null. A search with no match returns an empty list (the site then shows only a spinner, and its data counts 0 results).

### How do I automatically search deporvillage.com products on deporvillage.com?

Ask an AI agent connected to Reduck to run reduck/deporvillage.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/deporvillage.com/search-products

### Is there a deporvillage.com API to search deporvillage.com products?

You do not need one. "Search deporvillage.com products" drives the real deporvillage.com pages in a browser, so it works whether or not deporvillage.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: sort, price, cursor, filters.

### What does it return?

It returns url, page, items, query, total, filters, currency, page_count, next_cursor, price_range.

### Do I need to be logged in to deporvillage.com?

No. It only uses pages of deporvillage.com that are reachable without signing in.

### Does it change anything on deporvillage.com, or only read data?

It only reads. It looks things up on deporvillage.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/deporvillage.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/deporvillage.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/deporvillage.com/search-products
