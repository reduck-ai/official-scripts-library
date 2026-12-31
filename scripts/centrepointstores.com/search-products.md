# Search Centrepoint products

Automatically search Centrepoint products on centrepointstores.com. Search Centrepoint (centrepointstores.com), the Gulf fashion, beauty, baby and home store, by free-text query, with the site's own sort orders, price range, minimum discount and left-column filters. Reads the Saudi Arabia store unless country names another one (UAE, Bahrain, Kuwait, Qatar, Oman), in English or Arabic. Returns one page of up to 84 results: total_results, total_pages, has_next_page and items, each with its product_id (Get Centrepoint product takes it), link, name, brand, price, the struck-through list_price, currency, coupon (the card's offer badge, for example "2 FOR SAR 49"), picture, colours and badges (for example "NEW IN"). Set include_filters to also get the filters the search offers, whose ids go back in filters. A result card shows no rating, stock, delivery line or promo code: Get Centrepoint product gives them. For words it does not know, the site shows its general catalogue (about 8,000 products) instead of saying that nothing matches, so compare the names with the query. When filters leave nothing, and past the last page, items is empty.

- Site: centrepointstores.com
- Address: `reduck/centrepointstores.com/search-products`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/centrepointstores.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/centrepointstores.com/search-products
```

## Input

- `query` (string, required): Free-text search, in English or Arabic.
- `page` (integer, optional): Result page, 84 products a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance, recent-products (new arrivals), discount, price (low to high), price-revers (high to low).
- `country` (string, optional): Country to shop in and deliver to, as a code from the site's country picker: SA (default), AE, BH, KW, QA or OM. Prices are in that country's currency.
- `filters` (array, optional): Filters of the left column, each as an id taken from filters of an earlier call with include_filters (for example allCategories:women).
- `language` (string, optional): Language of the store: en or ar.
- `price_max` (number, optional): Maximum price, in the currency of the store.
- `price_min` (number, optional): Minimum price, in the currency of the store.
- `min_discount` (integer, optional): Only products reduced by at least this percentage.
- `include_filters` (boolean, optional): Also return the filters this search offers, with their ids and counts.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `country` (string, required): Code of the store read.
- `currency` (string, required): Currency of the store's prices, as a code.
- `total_pages` (integer | null, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): Null past the last page, where the site gives no count.
- `filters` (array, optional): The filters this search offers. Only with include_filters.

## FAQ

### What does "Search Centrepoint products" do?

Search Centrepoint (centrepointstores.com), the Gulf fashion, beauty, baby and home store, by free-text query, with the site's own sort orders, price range, minimum discount and left-column filters. Reads the Saudi Arabia store unless country names another one (UAE, Bahrain, Kuwait, Qatar, Oman), in English or Arabic. Returns one page of up to 84 results: total_results, total_pages, has_next_page and items, each with its product_id (Get Centrepoint product takes it), link, name, brand, price, the struck-through list_price, currency, coupon (the card's offer badge, for example "2 FOR SAR 49"), picture, colours and badges (for example "NEW IN"). Set include_filters to also get the filters the search offers, whose ids go back in filters. A result card shows no rating, stock, delivery line or promo code: Get Centrepoint product gives them. For words it does not know, the site shows its general catalogue (about 8,000 products) instead of saying that nothing matches, so compare the names with the query. When filters leave nothing, and past the last page, items is empty.

### How do I automatically search Centrepoint products on centrepointstores.com?

Ask an AI agent connected to Reduck to run reduck/centrepointstores.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/centrepointstores.com/search-products

### Is there a centrepointstores.com API to search Centrepoint products?

You do not need one. "Search Centrepoint products" drives the real centrepointstores.com pages in a browser, so it works whether or not centrepointstores.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, country, filters, language, price_max, price_min, min_discount, include_filters.

### What does it return?

It returns url, page, items, query, country, filters, currency, total_pages, has_next_page, total_results.

### Do I need to be logged in to centrepointstores.com?

No. It only uses pages of centrepointstores.com that are reachable without signing in.

### Does it change anything on centrepointstores.com, or only read data?

It only reads. It looks things up on centrepointstores.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/centrepointstores.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/centrepointstores.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/centrepointstores.com/search-products
