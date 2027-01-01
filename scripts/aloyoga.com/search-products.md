# Search Alo Yoga products

Automatically search Alo Yoga products on aloyoga.com. Search Alo Yoga (aloyoga.com, US activewear brand) by free text, with the store's own sort orders and filters (size, color, fabric, percent off, length), one page at a time. Each colour of a style is its own product: id, URL (which Get Alo Yoga product takes), name with the colour, price and the price before a discount, currency, pictures, badge ("Best Seller"), sizes and the other colours. availability is the label the card shows ("Sold Out", "Almost Gone"), null when it shows none. For some words (for example "men" or "sale") the store opens a category in place of results: the products of that category are returned, with its address in opened_page. country gives the prices and currency for delivery to another country. Cards show no rating, delivery line or delivery price: those fields are null, and Get Alo Yoga product gives them. A search with no match returns an empty list.

- Site: aloyoga.com
- Address: `reduck/aloyoga.com/search-products`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aloyoga.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aloyoga.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, from 1. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the store: DEFAULT, PRICE_LOW_TO_HIGH, PRICE_HIGH_TO_LOW, NEWEST, BEST_SELLING. The store sorts by its US prices, so the prices of another country can be slightly out of order.
- `limit` (integer, optional): Products per page (the store shows 25). Keep the same limit from one page to the next.
- `country` (string, optional): A country code (FR) for delivery to another country, from the store's "Ship To" list: prices are then in the currency of that country.
- `filters` (array, optional): Filters of the store as group:value, taken from filters of an earlier call, for example "color:pink", "Size:Clothing:M" or "Percent Off:20-30%". Values of one group are alternatives; different groups all apply.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `filters` (array, optional): The filters the store offers for these results.
- `opened_page` (string | null, optional): The category page the store opens for these words in place of results. Null for a normal search.
- `opened_page_title` (string | null, optional)

## FAQ

### What does "Search Alo Yoga products" do?

Search Alo Yoga (aloyoga.com, US activewear brand) by free text, with the store's own sort orders and filters (size, color, fabric, percent off, length), one page at a time. Each colour of a style is its own product: id, URL (which Get Alo Yoga product takes), name with the colour, price and the price before a discount, currency, pictures, badge ("Best Seller"), sizes and the other colours. availability is the label the card shows ("Sold Out", "Almost Gone"), null when it shows none. For some words (for example "men" or "sale") the store opens a category in place of results: the products of that category are returned, with its address in opened_page. country gives the prices and currency for delivery to another country. Cards show no rating, delivery line or delivery price: those fields are null, and Get Alo Yoga product gives them. A search with no match returns an empty list.

### How do I automatically search Alo Yoga products on aloyoga.com?

Ask an AI agent connected to Reduck to run reduck/aloyoga.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aloyoga.com/search-products

### Is there a aloyoga.com API to search Alo Yoga products?

You do not need one. "Search Alo Yoga products" drives the real aloyoga.com pages in a browser, so it works whether or not aloyoga.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, country, filters.

### What does it return?

It returns url, page, items, query, filters, opened_page, has_next_page, total_results, opened_page_title.

### Do I need to be logged in to aloyoga.com?

No. It only uses pages of aloyoga.com that are reachable without signing in.

### Does it change anything on aloyoga.com, or only read data?

It only reads. It looks things up on aloyoga.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aloyoga.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aloyoga.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aloyoga.com/search-products
