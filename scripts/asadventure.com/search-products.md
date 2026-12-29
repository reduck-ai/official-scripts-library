# Search A.S.Adventure products

Automatically search A.S.Adventure products on asadventure.com. Search A.S.Adventure (asadventure.com, the Belgian outdoor, travel and fashion shop) by free-text query, with the shop's own sort orders, price range and filters. Returns one page of up to 48 product cards in page order, each with its name, brand, colour, price in euros, price before a discount, coupon, discount and other labels, rating, review count, sizes in stock, other colours and pictures. A product can appear once per colour. price is what one item costs when bought alone. In the shop's bundle sales (Koppelverkoop, Kerstpromo), the reduced price the card shows holds only when any second product is bought with it: it is in coupon_price, and coupon says the offer. For a general word or a brand (tent, patagonia), the shop opens a category or brand page instead of results: its products are then returned, and url is that page. When the shop corrects a spelling, searched_for gives the words it used. No match gives an empty list. Set include_filters to get the filters the shop offers for this search. Cards show no stock line, delivery or place: Get A.S.Adventure product gives the stock line and the delivery.

- Site: asadventure.com
- Address: `reduck/asadventure.com/search-products`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/asadventure.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/asadventure.com/search-products
```

## Input

- `query` (string, required): Free-text search, best in the chosen language. A product code (B42A190091) works too.
- `page` (integer, optional): Result page, of 48 cards. has_next_page says when to stop.
- `sort` (string, optional): Sort order: bestselling (the shop's default), price, brand, be_v_saving_percentage,desc (highest discount first) or date_first_online,desc (newest first). By price, the shop sorts on coupon_price where a card has one.
- `limit` (integer, optional): The most products to return from the page.
- `filters` (array, optional): The shop's filters as group:value, for example be_gender_4mw:women. Take them from filters of an earlier call with include_filters. Values of one group are alternatives; different groups all apply. For a group with min and max: group:[min;max].
- `language` (string, optional): Language of the shop: Dutch, French or English.
- `price_max` (number, optional): Maximum price, in euros. The shop applies it to coupon_price where a card has one.
- `price_min` (number, optional): Minimum price, in euros. The shop applies it to coupon_price where a card has one.
- `include_filters` (boolean, optional): Also return the filters the shop offers for this search, with their values.

## Output

- `url` (string, required): The page that lists these products: the search results, or the category or brand page the shop opens for this query.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `title` (string | null, optional): The name of the category or brand page the shop opened instead of results. Null for search results.
- `filters` (array | null, optional): The filters the shop offers for this search, when include_filters is set. Null otherwise.
- `searched_for` (string | null, optional): The words the shop searched instead of the query, when it corrected or shortened it. Null otherwise.

## FAQ

### What does "Search A.S.Adventure products" do?

Search A.S.Adventure (asadventure.com, the Belgian outdoor, travel and fashion shop) by free-text query, with the shop's own sort orders, price range and filters. Returns one page of up to 48 product cards in page order, each with its name, brand, colour, price in euros, price before a discount, coupon, discount and other labels, rating, review count, sizes in stock, other colours and pictures. A product can appear once per colour. price is what one item costs when bought alone. In the shop's bundle sales (Koppelverkoop, Kerstpromo), the reduced price the card shows holds only when any second product is bought with it: it is in coupon_price, and coupon says the offer. For a general word or a brand (tent, patagonia), the shop opens a category or brand page instead of results: its products are then returned, and url is that page. When the shop corrects a spelling, searched_for gives the words it used. No match gives an empty list. Set include_filters to get the filters the shop offers for this search. Cards show no stock line, delivery or place: Get A.S.Adventure product gives the stock line and the delivery.

### How do I automatically search A.S.Adventure products on asadventure.com?

Ask an AI agent connected to Reduck to run reduck/asadventure.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asadventure.com/search-products

### Is there a asadventure.com API to search A.S.Adventure products?

You do not need one. "Search A.S.Adventure products" drives the real asadventure.com pages in a browser, so it works whether or not asadventure.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters, language, price_max, price_min, include_filters.

### What does it return?

It returns url, page, items, query, title, filters, currency, searched_for, has_next_page, total_results.

### Do I need to be logged in to asadventure.com?

No. It only uses pages of asadventure.com that are reachable without signing in.

### Does it change anything on asadventure.com, or only read data?

It only reads. It looks things up on asadventure.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/asadventure.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asadventure.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/asadventure.com/search-products
