# Search Bunnings New Zealand products

Automatically search Bunnings New Zealand products on bunnings.co.nz. Search bunnings.co.nz by free text, with the site's sort order and paging (36 results a page). Returns query, page, url, total_count, has_next_page, currency (NZD) and items: item_number (the id that Get Bunnings New Zealand product takes), url, name, brand, seller (for a Marketplace item), price, comparison_price and comparison_unit (such as 4.39 per 100ml), images, availability ("In-store only" when the item is not sold online), rating, review_count, offers (labels such as "Redemption Offer", "New Arrival" or "Delivery Included"), fulfilment (Click & Collect, Delivery, In-store), categories and key_selling_points. list_price and coupon are null: Bunnings shows no price before a discount and no coupon, and a "Redemption Offer" is a bonus product with a purchase. Prices are those of the site's default store, shown to a shopper who has not chosen one. A search with no match returns an empty list. The site answers a few very broad searches, such as "paint" or "sale", with a department or campaign page: the products that page shows first are returned, with no next page, and url names the page. When that page shows no product, the error asks for a more precise search.

- Site: bunnings.co.nz
- Address: `reduck/bunnings.co.nz/search-products`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bunnings.co.nz/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bunnings.co.nz/search-products
```

## Input

- `query` (string, required): Free-text search, as typed in the site's search box. An item number works too.
- `page` (integer, optional): Result page, 36 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: Relevance (the default), PriceAscending (price low to high) or PriceDescending (price high to low).

## Output

- `url` (string, required): The page the browser ended on.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): The currency of every price: NZD.
- `total_count` (integer | null, required): The number of results the page states. Null on a department page, which states none.
- `has_next_page` (boolean, required)

## FAQ

### What does "Search Bunnings New Zealand products" do?

Search bunnings.co.nz by free text, with the site's sort order and paging (36 results a page). Returns query, page, url, total_count, has_next_page, currency (NZD) and items: item_number (the id that Get Bunnings New Zealand product takes), url, name, brand, seller (for a Marketplace item), price, comparison_price and comparison_unit (such as 4.39 per 100ml), images, availability ("In-store only" when the item is not sold online), rating, review_count, offers (labels such as "Redemption Offer", "New Arrival" or "Delivery Included"), fulfilment (Click & Collect, Delivery, In-store), categories and key_selling_points. list_price and coupon are null: Bunnings shows no price before a discount and no coupon, and a "Redemption Offer" is a bonus product with a purchase. Prices are those of the site's default store, shown to a shopper who has not chosen one. A search with no match returns an empty list. The site answers a few very broad searches, such as "paint" or "sale", with a department or campaign page: the products that page shows first are returned, with no next page, and url names the page. When that page shows no product, the error asks for a more precise search.

### How do I automatically search Bunnings New Zealand products on bunnings.co.nz?

Ask an AI agent connected to Reduck to run reduck/bunnings.co.nz/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bunnings.co.nz/search-products

### Is there a bunnings.co.nz API to search Bunnings New Zealand products?

You do not need one. "Search Bunnings New Zealand products" drives the real bunnings.co.nz pages in a browser, so it works whether or not bunnings.co.nz offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, items, query, currency, total_count, has_next_page.

### Do I need to be logged in to bunnings.co.nz?

No. It only uses pages of bunnings.co.nz that are reachable without signing in.

### Does it change anything on bunnings.co.nz, or only read data?

It only reads. It looks things up on bunnings.co.nz and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bunnings.co.nz/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bunnings.co.nz/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bunnings.co.nz/search-products
