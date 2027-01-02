# Search David Yurman products

Automatically search David Yurman products on davidyurman.com. Search David Yurman (davidyurman.com) and get one page of products, for a shipping country the site offers (US by default, or CA, FR, GB, IT, DE): name as the tile writes it, product id, URL, price (the first price of a range) with the top of the range, price before a discount when shown, currency, pictures, metal, badge (for example "Most Loved"), colours offered, stock status, the delivery line and its cost, and the country it ships to. Sort by best matches, price or best sellers; page with start and a limit of up to 96. Returns an empty list when the site says it found no result, the total of results, and has_more when more results follow. Pieces sold by appointment have a null price.

- Site: davidyurman.com
- Address: `reduck/davidyurman.com/search-products`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/davidyurman.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/davidyurman.com/search-products
```

## Input

- `query` (string, required): The search terms, for example "cable bracelet".
- `sort` (string, optional): The site's sort: Best Matches, Price: Low To High, Price: High to Low, Best Sellers.
- `limit` (integer, optional): How many results to read from start (the site shows 32 a page).
- `start` (integer, optional): Index of the first result: 0, then next_start of the previous page.
- `country` (string, optional): Country code of the delivery, which sets the store, its prices and its currency: US (the default), CA, FR, GB, IT or DE, the countries of the site's picker.

## Output

- `items` (array, required)
- `currency` (string | null, required)
- `url` (string, optional)
- `query` (string, optional)
- `has_more` (boolean, optional)
- `ships_to` (string | null, optional)
- `next_start` (integer | null, optional)
- `no_results` (boolean, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search David Yurman products" do?

Search David Yurman (davidyurman.com) and get one page of products, for a shipping country the site offers (US by default, or CA, FR, GB, IT, DE): name as the tile writes it, product id, URL, price (the first price of a range) with the top of the range, price before a discount when shown, currency, pictures, metal, badge (for example "Most Loved"), colours offered, stock status, the delivery line and its cost, and the country it ships to. Sort by best matches, price or best sellers; page with start and a limit of up to 96. Returns an empty list when the site says it found no result, the total of results, and has_more when more results follow. Pieces sold by appointment have a null price.

### How do I automatically search David Yurman products on davidyurman.com?

Ask an AI agent connected to Reduck to run reduck/davidyurman.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/davidyurman.com/search-products

### Is there a davidyurman.com API to search David Yurman products?

You do not need one. "Search David Yurman products" drives the real davidyurman.com pages in a browser, so it works whether or not davidyurman.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: sort, limit, start, country.

### What does it return?

It returns url, items, query, currency, has_more, ships_to, next_start, no_results, total_results.

### Do I need to be logged in to davidyurman.com?

No. It only uses pages of davidyurman.com that are reachable without signing in.

### Does it change anything on davidyurman.com, or only read data?

It only reads. It looks things up on davidyurman.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/davidyurman.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/davidyurman.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/davidyurman.com/search-products
