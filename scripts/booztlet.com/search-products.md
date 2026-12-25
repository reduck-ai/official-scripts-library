# Search Booztlet products

Automatically search Booztlet products on booztlet.com. Search Booztlet, Boozt's outlet, by free text, in the German store (EUR) or, with country, in the store that delivers to that country, with the site's filters (department, brand, category, size, colour, price range) and sort (popular, price low to high, price high to low). Returns one page of 60 results: each product's id, URL, name, brand, price and struck-through price as the card shows them, the place it ships to, the discount line ("49.95 € mit 50% Rabatt"), badges, pictures, colour, sizes and stock flag, plus the total, the page count and the filters the page offers with their ids. Prices shown are those with Booztlet's discount switch on, its default. A country Booztlet does not deliver to fails with cause "no_delivery". Booztlet can answer a query it does not know with other popular products instead of an empty page.

- Site: booztlet.com
- Address: `reduck/booztlet.com/search-products`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/booztlet.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/booztlet.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 60 results a page. page_count says how many there are.
- `sort` (string, optional): popular (Beliebt, the default), price_asc (price low to high), price_desc (price high to low).
- `sizes` (array, optional): Size ids from filters (key sizes).
- `brands` (array, optional): Brand ids from filters (key brands).
- `colors` (array, optional): Colour ids from filters (key colors).
- `country` (string, optional): The country to deliver to, as a two-letter code, for example NL. Prices, currency and texts are then those of Booztlet's store for that country. Default: DE. DK, SE, NO, FI, NL, DE, AT, PL, IS, EE, LV, LT and CH have a store each; BE, HR, CZ, FR, GR, HU, IE, IT, LU, PT, RO, SK, SI and ES share the one named Europe.
- `price_max` (number, optional): Maximum price, in the store's currency (EUR by default).
- `price_min` (number, optional): Minimum price, in the store's currency (EUR by default).
- `categories` (array, optional): Category ids from filters (key categories).
- `department` (string, optional): Department id from filters (key departments). Default: all.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer | null, required)
- `filters` (array, required)
- `currency` (string, required)
- `page_count` (integer | null, required)
- `sort` (string | null, optional): The sort the page applied, in its words.
- `has_next_page` (boolean, optional)

## FAQ

### What does "Search Booztlet products" do?

Search Booztlet, Boozt's outlet, by free text, in the German store (EUR) or, with country, in the store that delivers to that country, with the site's filters (department, brand, category, size, colour, price range) and sort (popular, price low to high, price high to low). Returns one page of 60 results: each product's id, URL, name, brand, price and struck-through price as the card shows them, the place it ships to, the discount line ("49.95 € mit 50% Rabatt"), badges, pictures, colour, sizes and stock flag, plus the total, the page count and the filters the page offers with their ids. Prices shown are those with Booztlet's discount switch on, its default. A country Booztlet does not deliver to fails with cause "no_delivery". Booztlet can answer a query it does not know with other popular products instead of an empty page.

### How do I automatically search Booztlet products on booztlet.com?

Ask an AI agent connected to Reduck to run reduck/booztlet.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/booztlet.com/search-products

### Is there a booztlet.com API to search Booztlet products?

You do not need one. "Search Booztlet products" drives the real booztlet.com pages in a browser, so it works whether or not booztlet.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, sizes, brands, colors, country, price_max, price_min, categories, department.

### What does it return?

It returns url, page, sort, items, query, total, filters, currency, page_count, has_next_page.

### Do I need to be logged in to booztlet.com?

No. It only uses pages of booztlet.com that are reachable without signing in.

### Does it change anything on booztlet.com, or only read data?

It only reads. It looks things up on booztlet.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/booztlet.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/booztlet.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/booztlet.com/search-products
