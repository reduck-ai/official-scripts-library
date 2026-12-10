# Search deporvillage.de products

Automatically search deporvillage.de products on deporvillage.de. Searches the deporvillage.de catalogue by words, with the site's filters (brand, gender, category, size, color), a price range and a price sort, one page at a time.

- Site: deporvillage.de
- Address: `reduck/deporvillage.de/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/deporvillage.de/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/deporvillage.de/search-products
```

## Input

- `query` (string, required): The words to search for, e.g. "laufschuhe".
- `sort` (string, optional): priceAsc: lowest price first. priceDesc: highest price first. Without it, the site sorts by popularity.
- `price` (object, optional): A price range in EUR. `price_range` of a previous result gives the bounds.
- `cursor` (string, optional): The next_cursor of a previous result, to read the next page.
- `filters` (array, optional): Filters of the site, each as id:value, e.g. "brands:ASICS", "gender:Damen", "categories:Laufschuhe", "sizes:42" or "color:13755|Schwarz". The ids and values are in `filters` of a previous result. Values of one id are alternatives; different ids all apply.

## Output

- `url` (string, optional)
- `page` (integer, optional)
- `items` (array, optional): The products of this page, in the order of the site.
- `query` (string, optional)
- `total` (integer, optional): The number of products that match.
- `filters` (array, optional): The filters the site offers for this search, with the product count of each value. Empty when nothing matches.
- `page_count` (integer, optional): The number of pages the site serves. It can stop before the last match.
- `next_cursor` (string | null, optional): Null on the last page.
- `price_range` (object | null, optional): The lowest and highest price of the matches, in EUR.

## FAQ

### What does "Search deporvillage.de products" do?

Searches the deporvillage.de catalogue by words, with the site's filters (brand, gender, category, size, color), a price range and a price sort, one page at a time.

### How do I automatically search deporvillage.de products on deporvillage.de?

Ask an AI agent connected to Reduck to run reduck/deporvillage.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/deporvillage.de/search-products

### Is there a deporvillage.de API to search deporvillage.de products?

You do not need one. "Search deporvillage.de products" drives the real deporvillage.de pages in a browser, so it works whether or not deporvillage.de offers an API for this.

### What information do I need to provide?

Required: query. Optional: sort, price, cursor, filters.

### What does it return?

It returns url, page, items, query, total, filters, page_count, next_cursor, price_range.

### Do I need to be logged in to deporvillage.de?

No. It only uses pages of deporvillage.de that are reachable without signing in.

### Does it change anything on deporvillage.de, or only read data?

It only reads. It looks things up on deporvillage.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/deporvillage.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/deporvillage.de/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/deporvillage.de/search-products
