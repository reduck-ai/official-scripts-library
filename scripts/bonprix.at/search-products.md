# Search bonprix Austria products

Automatically search bonprix Austria products on bonprix.at. Search bonprix Austria (bonprix.at: fashion, shoes, home) by free text or product number, with the shop's own sort orders, price range and filters. Returns one page of results in the shop's order: each product's id and link (Get bonprix Austria product takes both), name, the colour shown, price in euros, the price before a discount, the lowest price of the last 30 days when the shop gives it, discount, coupon, badges, pictures and every colour with its own price, plus the number of results and whether there is a next page. coupon is what the shop offers on any order to pay less than price, with its condition, such as a discount for a newsletter sign-up; it is the same for every product. vouchers lists the shop's vouchers, those for free delivery included. A page of the shop has up to 108 products; limit says how many of them to return. refinements lists the filters of this search, to pass back as id:value. For some words, such as bettwäsche, the shop opens a category instead of results: its products are returned and redirected_to gives the page. A product number opens that one product. A result shows no rating, stock or delivery line, so these fields are null except for a product number; Get bonprix Austria product gives them. The shop has no setting for a delivery place, so ships_to is null. items is empty when the shop finds nothing. Texts are in German.

- Site: bonprix.at
- Address: `reduck/bonprix.at/search-products`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bonprix.at/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bonprix.at/search-products
```

## Input

- `query` (string, required): Words to search, best in German (winterjacke), or a product number (938675).
- `page` (integer, optional): Result page, up to 108 products each. has_next_page says when to stop.
- `sort` (string, optional): Order: popular (the shop's default), price_asc, price_desc, discount (highest reduction), newest, rating (best rated).
- `limit` (integer, optional): How many products of the page to return, from its top. 108 returns the whole page.
- `price_max` (integer, optional): Highest price, in whole euros.
- `price_min` (integer, optional): Lowest price, in whole euros.
- `refinements` (array, optional): Filters as id:value, from refinements of an earlier call for the same query: suchfarbe:8 (black), sale:1 (reduced only), zielgruppensortiment:2 (men). Values of one filter are alternatives; different filters all apply.

## Output

- `url` (string, required): The page of the shop that was read.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): ISO 4217 code of every price.
- `refinements` (array, required)
- `has_next_page` (boolean, required)
- `redirected_to` (string | null, required): The category or product page that the shop opened instead of results. Null for a page of results.
- `total_results` (integer, required): The number of products the shop counts.
- `vouchers` (array | null, optional): Every voucher of the shop's panel "Gutscheine & Rabatte", those for free delivery included. They are for the whole order, one per order. Null when the panel could not be read.

## FAQ

### What does "Search bonprix Austria products" do?

Search bonprix Austria (bonprix.at: fashion, shoes, home) by free text or product number, with the shop's own sort orders, price range and filters. Returns one page of results in the shop's order: each product's id and link (Get bonprix Austria product takes both), name, the colour shown, price in euros, the price before a discount, the lowest price of the last 30 days when the shop gives it, discount, coupon, badges, pictures and every colour with its own price, plus the number of results and whether there is a next page. coupon is what the shop offers on any order to pay less than price, with its condition, such as a discount for a newsletter sign-up; it is the same for every product. vouchers lists the shop's vouchers, those for free delivery included. A page of the shop has up to 108 products; limit says how many of them to return. refinements lists the filters of this search, to pass back as id:value. For some words, such as bettwäsche, the shop opens a category instead of results: its products are returned and redirected_to gives the page. A product number opens that one product. A result shows no rating, stock or delivery line, so these fields are null except for a product number; Get bonprix Austria product gives them. The shop has no setting for a delivery place, so ships_to is null. items is empty when the shop finds nothing. Texts are in German.

### How do I automatically search bonprix Austria products on bonprix.at?

Ask an AI agent connected to Reduck to run reduck/bonprix.at/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bonprix.at/search-products

### Is there a bonprix.at API to search bonprix Austria products?

You do not need one. "Search bonprix Austria products" drives the real bonprix.at pages in a browser, so it works whether or not bonprix.at offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, price_max, price_min, refinements.

### What does it return?

It returns url, page, items, query, currency, vouchers, refinements, has_next_page, redirected_to, total_results.

### Do I need to be logged in to bonprix.at?

No. It only uses pages of bonprix.at that are reachable without signing in.

### Does it change anything on bonprix.at, or only read data?

It only reads. It looks things up on bonprix.at and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bonprix.at/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bonprix.at/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bonprix.at/search-products
