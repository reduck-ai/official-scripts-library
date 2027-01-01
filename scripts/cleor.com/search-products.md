# Search Cleor products

Automatically search Cleor products on cleor.com. Search the jewellery and watches of Cleor (cleor.com, France) by free text, with Cleor's sort orders, one page of up to 96 results at a time. Returns query, page, url, currency, total_results, has_next_page and items (id, url, name, price, price_text, list_price, coupon, currency, images, badges, availability, rating, review_count, condition, shipping_price, delivery, ships_to). badges are the labels of the card, such as "Ventes Privées" (a members' sale, whose price is shown only to signed-in members) or "Nouveau". Cards show no stock, rating or delivery: those fields are null, and Get Cleor product gives them. A search with no match returns an empty list. Cleor delivers from France with one promise for the whole country, so the search takes no place.

- Site: cleor.com
- Address: `reduck/cleor.com/search-products`
- Updated: 2027-01-01 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cleor.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cleor.com/search-products
```

## Input

- `query` (string, required): Free-text search, as typed in Cleor's search box.
- `page` (integer, optional): Result page, 96 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: wanted|desc (most searched, the site's default), is_featured|desc (chosen for you), is_new|desc (new arrivals), price|asc, price|desc, qty|desc (availability).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string | null, required): ISO 4217 code of every price of the page (EUR).
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): The number of products the page says match.

## FAQ

### What does "Search Cleor products" do?

Search the jewellery and watches of Cleor (cleor.com, France) by free text, with Cleor's sort orders, one page of up to 96 results at a time. Returns query, page, url, currency, total_results, has_next_page and items (id, url, name, price, price_text, list_price, coupon, currency, images, badges, availability, rating, review_count, condition, shipping_price, delivery, ships_to). badges are the labels of the card, such as "Ventes Privées" (a members' sale, whose price is shown only to signed-in members) or "Nouveau". Cards show no stock, rating or delivery: those fields are null, and Get Cleor product gives them. A search with no match returns an empty list. Cleor delivers from France with one promise for the whole country, so the search takes no place.

### How do I automatically search Cleor products on cleor.com?

Ask an AI agent connected to Reduck to run reduck/cleor.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cleor.com/search-products

### Is there a cleor.com API to search Cleor products?

You do not need one. "Search Cleor products" drives the real cleor.com pages in a browser, so it works whether or not cleor.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, items, query, currency, has_next_page, total_results.

### Do I need to be logged in to cleor.com?

No. It only uses pages of cleor.com that are reachable without signing in.

### Does it change anything on cleor.com, or only read data?

It only reads. It looks things up on cleor.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cleor.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cleor.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cleor.com/search-products
