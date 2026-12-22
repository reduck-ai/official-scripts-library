# Search Fanatics products

Automatically search Fanatics products on fanatics.com. Search Fanatics.com by free-text query, with the store's sort orders, page size and filters. Returns one page of results: the total count, has_next_page, currency, the filters the store offers for this search, and items (product_id, name, url, price, price_max, list_price, price_text, price_note, images, badges, labels, availability, ships_to). price is the first price the card shows; when the card shows a range, price_max is its upper end. price_note is the line under the price, for example a coupon code that the price needs, or "Promo Exclusion". zipCode sets a US delivery ZIP as the store's shipping location picker does; the cards show no rating, no condition, no delivery line and no place, so these fields are null. When nothing matches, the store can still show loosely related products.

- Site: fanatics.com
- Address: `reduck/fanatics.com/search-products`
- Updated: 2026-12-20 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/fanatics.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/fanatics.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order. Default: TopSellers.
- `filter` (string, optional): One filter of the store's left column, as the value of an entry of filters from a search with the same query, for example a league, a department or Sale Items.
- `zipCode` (string, optional): A US ZIP code for delivery, as the store's shipping location picker takes it. The result cards show no delivery line, so it changes no field of the cards.
- `page_size` (integer, optional): Results a page. Default: 72.

## Output

- `url` (string, required): The page that was read.
- `page` (integer, required)
- `items` (array, required): The results in page order.
- `query` (string, required)
- `filters` (array, required): The filters the store offers for this search. Pass a value as filter.
- `currency` (string | null, required): ISO 4217 code of every price in this result, as the store gives it. Null when the page has no product.
- `has_next_page` (boolean, required)
- `total_results` (integer, required): The number of products the store counts for this search.

## FAQ

### What does "Search Fanatics products" do?

Search Fanatics.com by free-text query, with the store's sort orders, page size and filters. Returns one page of results: the total count, has_next_page, currency, the filters the store offers for this search, and items (product_id, name, url, price, price_max, list_price, price_text, price_note, images, badges, labels, availability, ships_to). price is the first price the card shows; when the card shows a range, price_max is its upper end. price_note is the line under the price, for example a coupon code that the price needs, or "Promo Exclusion". zipCode sets a US delivery ZIP as the store's shipping location picker does; the cards show no rating, no condition, no delivery line and no place, so these fields are null. When nothing matches, the store can still show loosely related products.

### How do I automatically search Fanatics products on fanatics.com?

Ask an AI agent connected to Reduck to run reduck/fanatics.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fanatics.com/search-products

### Is there a fanatics.com API to search Fanatics products?

You do not need one. "Search Fanatics products" drives the real fanatics.com pages in a browser, so it works whether or not fanatics.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filter, zipCode, page_size.

### What does it return?

It returns url, page, items, query, filters, currency, has_next_page, total_results.

### Do I need to be logged in to fanatics.com?

No. It only uses pages of fanatics.com that are reachable without signing in.

### Does it change anything on fanatics.com, or only read data?

It only reads. It looks things up on fanatics.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/fanatics.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fanatics.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/fanatics.com/search-products
