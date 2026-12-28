# Search Boozt products

Automatically search Boozt products on boozt.com. Search Boozt by free text, in the Swiss store (CHF) or, with country, in the store that delivers to that country, with the site's filters (department, brand, category, colour, material, activity, price range) and sort (popular, price low to high, price high to low). Returns one page of 60 results: each product's id, URL, name, brand, the place it ships to, badges, pictures, colour, sizes and stock flag, plus the total, the page count and the filters the page offers with their ids. price is what one item costs bought alone. Most products also have a deal that applies only when buying several items for a minimum total: coupon gives it with its condition ("CHF 106.60 mit 35% Deal - Shoppen Sie mindestens 2 Artikel für total CHF 69 oder mehr!") and deal_price its price, which is the one the site draws in red, sorts and filters by. A country Boozt does not deliver to fails with cause "no_delivery". Boozt can answer a query it does not know with other popular products instead of an empty page.

- Site: boozt.com
- Address: `reduck/boozt.com/search-products`
- Updated: 2026-12-27 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/boozt.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/boozt.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 60 results a page. page_count says how many there are.
- `sort` (string, optional): popular (Beliebt, the default), price_asc (Preis niedrig-hoch), price_desc (Preis hoch-niedrig). The site sorts by the price with the deal (deal_price), else by price.
- `brands` (array, optional): Brand ids from filters (key brands).
- `colors` (array, optional): Colour ids from filters (key colors).
- `country` (string, optional): The country to deliver to, as a two-letter code, for example NL. Prices, currency and texts are then those of Boozt's store for that country. Default: CH. DK, SE, NO, FI, NL, DE, AT, FR, PL, IS, EE, LV, LT and CH have a store each; BE, HR, CZ, GR, HU, IE, IT, LU, PT, RO, SK, SI and ES share the one named Europe.
- `materials` (array, optional): Material ids from filters (key materials).
- `price_max` (number, optional): Maximum price, in the store's currency (CHF by default). The site compares it with the price with the deal (deal_price), else with price.
- `price_min` (number, optional): Minimum price, in the store's currency (CHF by default). The site compares it with the price with the deal (deal_price), else with price.
- `activities` (array, optional): Activity ids from filters (key activities).
- `categories` (array, optional): Category ids from filters (key categories).
- `department` (string, optional): Department id from filters (key departments): 1 Damen, 2 Herren, and so on. Default: all.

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

### What does "Search Boozt products" do?

Search Boozt by free text, in the Swiss store (CHF) or, with country, in the store that delivers to that country, with the site's filters (department, brand, category, colour, material, activity, price range) and sort (popular, price low to high, price high to low). Returns one page of 60 results: each product's id, URL, name, brand, the place it ships to, badges, pictures, colour, sizes and stock flag, plus the total, the page count and the filters the page offers with their ids. price is what one item costs bought alone. Most products also have a deal that applies only when buying several items for a minimum total: coupon gives it with its condition ("CHF 106.60 mit 35% Deal - Shoppen Sie mindestens 2 Artikel für total CHF 69 oder mehr!") and deal_price its price, which is the one the site draws in red, sorts and filters by. A country Boozt does not deliver to fails with cause "no_delivery". Boozt can answer a query it does not know with other popular products instead of an empty page.

### How do I automatically search Boozt products on boozt.com?

Ask an AI agent connected to Reduck to run reduck/boozt.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boozt.com/search-products

### Is there a boozt.com API to search Boozt products?

You do not need one. "Search Boozt products" drives the real boozt.com pages in a browser, so it works whether or not boozt.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, brands, colors, country, materials, price_max, price_min, activities, categories, department.

### What does it return?

It returns url, page, sort, items, query, total, filters, currency, page_count, has_next_page.

### Do I need to be logged in to boozt.com?

No. It only uses pages of boozt.com that are reachable without signing in.

### Does it change anything on boozt.com, or only read data?

It only reads. It looks things up on boozt.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/boozt.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boozt.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/boozt.com/search-products
