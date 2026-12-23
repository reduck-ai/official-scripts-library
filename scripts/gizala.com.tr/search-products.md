# Search gizala.com.tr products

Automatically search gizala.com.tr products on gizala.com.tr. Search gizala.com.tr, a Turkish shop of consoles, games, accessories, amiibo, Lego and Funko figures, by keyword, with the filters of its detailed search: category id, brand id and a price range in Turkish lira. Returns one page of 24 results: each product's id, name, URL, price and price before a discount in TRY, discount badge (for example "%17") and pictures, with the page number and the count of pages. A search with no match returns an empty list. Stock, rating and delivery are not on the result cards: Get gizala.com.tr product gives them.

- Site: gizala.com.tr
- Address: `reduck/gizala.com.tr/search-products`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/gizala.com.tr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/gizala.com.tr/search-products
```

## Input

- `query` (string, required): Search keywords, for example "zelda".
- `page` (integer, optional): Result page, 24 results a page. total_pages says how many there are.
- `brand_id` (string, optional): A brand of the site's detailed search, by id (for example 113 8BitDo, 33 2K). Omit for all brands.
- `price_max` (number, optional): Maximum price, in Turkish lira.
- `price_min` (number, optional): Minimum price, in Turkish lira.
- `category_id` (string, optional): A category of the site's detailed search, by id: 159 Konsol, 160 Oyun, 161 Aksesuar, 179 Oyun Ürünleri, 74 amiibo, 168 Lego, 178 Funko POP, 165 Konsol/PS5, 137 Konsol/Nintendo Switch, 191 Aksesuar/Switch 2. Omit for all categories.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): TRY: every price of the result is in Turkish lira.
- `total_pages` (integer, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "Search gizala.com.tr products" do?

Search gizala.com.tr, a Turkish shop of consoles, games, accessories, amiibo, Lego and Funko figures, by keyword, with the filters of its detailed search: category id, brand id and a price range in Turkish lira. Returns one page of 24 results: each product's id, name, URL, price and price before a discount in TRY, discount badge (for example "%17") and pictures, with the page number and the count of pages. A search with no match returns an empty list. Stock, rating and delivery are not on the result cards: Get gizala.com.tr product gives them.

### How do I automatically search gizala.com.tr products on gizala.com.tr?

Ask an AI agent connected to Reduck to run reduck/gizala.com.tr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gizala.com.tr/search-products

### Is there a gizala.com.tr API to search gizala.com.tr products?

You do not need one. "Search gizala.com.tr products" drives the real gizala.com.tr pages in a browser, so it works whether or not gizala.com.tr offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, brand_id, price_max, price_min, category_id.

### What does it return?

It returns url, page, items, query, currency, total_pages, has_next_page.

### Do I need to be logged in to gizala.com.tr?

No. It only uses pages of gizala.com.tr that are reachable without signing in.

### Does it change anything on gizala.com.tr, or only read data?

It only reads. It looks things up on gizala.com.tr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/gizala.com.tr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gizala.com.tr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/gizala.com.tr/search-products
