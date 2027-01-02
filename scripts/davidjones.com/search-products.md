# Search David Jones products

Automatically search David Jones products on davidjones.com. Search davidjones.com (Australia, prices in AUD) by free text, with the site's sort and a page number. Returns one page of up to 24 products: id, URL, brand, name, price, price before the discount and the saving as the card writes it ("You save 50%"), coupon when the shopper must act to pay less ("BUY 2 SAVE 15%"), the card's offer line and badge (for example "Bestseller"), pictures and average rating. zipCode, an Australian postcode, is looked up in the site's delivery picker, and ships_to names the place it gives ("Melbourne VIC 3000, Australia"); results and prices are the same for every place, and a postcode the site does not know is refused. The cards show no stock or delivery line: Get David Jones product gives them. When the site answers a search with one of its category or brand pages, the products of that page are returned and url gives it. An empty list means the site found no item.

- Site: davidjones.com
- Address: `reduck/davidjones.com/search-products`
- Updated: 2026-12-29 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/davidjones.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/davidjones.com/search-products
```

## Input

- `query` (string, required): Free-text search, as typed in the site's search box.
- `page` (integer, optional): Result page, 24 products a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: FAVOURITES (Our Favourites, the default), POPULAR (Most Popular), NEW (New In), LOW_TO_HIGH and HIGH_TO_LOW (price), A_Z, Z_A.
- `zipCode` (string, optional): An Australian postcode (3000) to deliver to, as the site's delivery picker takes it. It changes no result and no price here: Get David Jones product gives the delivery options for it.

## Output

- `url` (string, required): The page the search landed on: the search page, or the category or brand page the site sent it to.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `sort` (string | null, optional)
- `ships_to` (string | null, optional): The place the site's delivery picker names for zipCode, for example "Melbourne VIC 3000, Australia". Null without zipCode.

## FAQ

### What does "Search David Jones products" do?

Search davidjones.com (Australia, prices in AUD) by free text, with the site's sort and a page number. Returns one page of up to 24 products: id, URL, brand, name, price, price before the discount and the saving as the card writes it ("You save 50%"), coupon when the shopper must act to pay less ("BUY 2 SAVE 15%"), the card's offer line and badge (for example "Bestseller"), pictures and average rating. zipCode, an Australian postcode, is looked up in the site's delivery picker, and ships_to names the place it gives ("Melbourne VIC 3000, Australia"); results and prices are the same for every place, and a postcode the site does not know is refused. The cards show no stock or delivery line: Get David Jones product gives them. When the site answers a search with one of its category or brand pages, the products of that page are returned and url gives it. An empty list means the site found no item.

### How do I automatically search David Jones products on davidjones.com?

Ask an AI agent connected to Reduck to run reduck/davidjones.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/davidjones.com/search-products

### Is there a davidjones.com API to search David Jones products?

You do not need one. "Search David Jones products" drives the real davidjones.com pages in a browser, so it works whether or not davidjones.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, zipCode.

### What does it return?

It returns url, page, sort, items, query, currency, ships_to, has_next_page, total_results.

### Do I need to be logged in to davidjones.com?

No. It only uses pages of davidjones.com that are reachable without signing in.

### Does it change anything on davidjones.com, or only read data?

It only reads. It looks things up on davidjones.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/davidjones.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/davidjones.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/davidjones.com/search-products
