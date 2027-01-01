# Search Amevista products

Automatically search Amevista products on amevista.com. Search Amevista (sunglasses, eyeglasses and ski masks) by free text, one page of up to 16 products at a time, with the shop's own sort orders, price range and filters (gender, category, brand, shape, colours, lens type). Each product has its name, link, id, price and currency, picture, delivery line and number of colours. country picks the store of a country, with its prices, currency and delivery dates: Italy by default. The Italian store does not show the price before a discount in its lists, so list_price is null there; Get Amevista product gives it when the product page shows one. For the name of a brand, Amevista opens the brand's page, and its products are returned. items is empty when nothing matches, and past the last page. with_filters adds the filters of this search, whose ids go in filters.

- Site: amevista.com
- Address: `reduck/amevista.com/search-products`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amevista.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amevista.com/search-products
```

## Input

- `query` (string, required): Free-text search query, for example a brand, a model or a frame code.
- `page` (integer, optional): Result page, 16 products a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: p.sort_order:ASC (popularity), p.price:ASC (cheapest first), p.price:DESC (most expensive first), p.date_added:DESC (newest). Omit for the shop's default.
- `country` (string, optional): Country code of the store to search and to deliver to (IT, FR, DE, GB, US), from the countries of Amevista's own picker. Default IT.
- `filters` (array, optional): Filters of the shop, as the ids that with_filters returns, for example filter:7 (women), filter:3276 (sunglasses), disp:1 (ships now).
- `price_max` (integer, optional): Highest price, in the store's currency.
- `price_min` (integer, optional): Lowest price, in the store's currency.
- `with_filters` (boolean, optional): Also return the filters that the shop offers for this search.

## Output

- `url` (string, required): The page that was read.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `title` (string | null, required)
- `filters` (array | null, required): The filters that the shop offers for this search. Null without with_filters.
- `currency` (string | null, required)
- `ships_to` (string | null, required): The delivery country that the page names, in its words.
- `empty_reason` (string | null, required): The page's own words when it shows no product. Null when it shows some.
- `has_next_page` (boolean, required)

## FAQ

### What does "Search Amevista products" do?

Search Amevista (sunglasses, eyeglasses and ski masks) by free text, one page of up to 16 products at a time, with the shop's own sort orders, price range and filters (gender, category, brand, shape, colours, lens type). Each product has its name, link, id, price and currency, picture, delivery line and number of colours. country picks the store of a country, with its prices, currency and delivery dates: Italy by default. The Italian store does not show the price before a discount in its lists, so list_price is null there; Get Amevista product gives it when the product page shows one. For the name of a brand, Amevista opens the brand's page, and its products are returned. items is empty when nothing matches, and past the last page. with_filters adds the filters of this search, whose ids go in filters.

### How do I automatically search Amevista products on amevista.com?

Ask an AI agent connected to Reduck to run reduck/amevista.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amevista.com/search-products

### Is there a amevista.com API to search Amevista products?

You do not need one. "Search Amevista products" drives the real amevista.com pages in a browser, so it works whether or not amevista.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, country, filters, price_max, price_min, with_filters.

### What does it return?

It returns url, page, items, query, title, filters, currency, ships_to, empty_reason, has_next_page.

### Do I need to be logged in to amevista.com?

No. It only uses pages of amevista.com that are reachable without signing in.

### Does it change anything on amevista.com, or only read data?

It only reads. It looks things up on amevista.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amevista.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amevista.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amevista.com/search-products
