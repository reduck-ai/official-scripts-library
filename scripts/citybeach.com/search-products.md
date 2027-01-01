# Search City Beach products

Automatically search City Beach products on citybeach.com. Search City Beach (citybeach.com, the Australian surf, skate and fashion shop) by free text, 48 results a page, with the shop's sort orders, a price range and its filters (size in stock, brand, colour, category, gender, product type and the others it offers for the search). Returns query, page, url, total_results, has_next_page, currency, the filters with their values, and items: id and url (Get City Beach product takes either), name, brand, price, the struck-through price as list_price, the coupon (a multi-buy offer such as "Any 2 Styles for $30"), every promotion label, badges (NEW, EXCLUSIVE, 50% OFF), picture, colours and the sizes in stock. Each colour of a style is its own product. Prices are in Australian dollars, unless country sets another of the shop's shipping countries: they are then those of that country's store, in its currency. ships_to is the place the site names. The cards show no delivery line, stock line or rating: Get City Beach product gives them. In its own order, the shop can put a few products first that do not pass the filters or the price range, and shows only these when nothing else passes: with a sort, every product passes them. For words it does not know, the shop still shows products that can be unrelated. A search with no match returns an empty list, with the words of the shop in notice. When the shop answers a search with a page that lists no product (gift cards), the run fails with cause no_product_page and the link of that page.

- Site: citybeach.com
- Address: `reduck/citybeach.com/search-products`
- Updated: 2027-01-01 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/citybeach.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/citybeach.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 48 products each. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the shop: price_asc (Price: Low to High), price_desc (Price: High to Low), on_sale (On Sale first). Omit for its own order.
- `country` (string, optional): The shipping country, as its code (NZ, US, GB, FR), from the shop's country picker: prices are then those for that country. Default AU.
- `zipCode` (string, optional): An Australian postcode, set as the shop's Delivery options panel does. It does not change the results. Not used when country is another country than AU.
- `price_max` (number, optional): Maximum price, in the currency of the store.
- `price_min` (number, optional): Minimum price, in the currency of the store.
- `refinements` (array, optional): Filters of the shop, each as group:value, from filters of an earlier call for the same query, for example "brand:Billabong" or "sizes_in_stock:M". Values of one group are alternatives; different groups all apply. A filter that the shop does not offer for the search is refused.

## Output

- `url` (string, required): The page that was read. It is a category or a product page when the shop answers the search with one.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `notice` (string | null, required): What the shop writes when it finds nothing. Null otherwise.
- `filters` (array, required): The filters the shop offers for this search.
- `currency` (string | null, required): ISO 4217 code of every price of this result. Null when there is no price.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)

## FAQ

### What does "Search City Beach products" do?

Search City Beach (citybeach.com, the Australian surf, skate and fashion shop) by free text, 48 results a page, with the shop's sort orders, a price range and its filters (size in stock, brand, colour, category, gender, product type and the others it offers for the search). Returns query, page, url, total_results, has_next_page, currency, the filters with their values, and items: id and url (Get City Beach product takes either), name, brand, price, the struck-through price as list_price, the coupon (a multi-buy offer such as "Any 2 Styles for $30"), every promotion label, badges (NEW, EXCLUSIVE, 50% OFF), picture, colours and the sizes in stock. Each colour of a style is its own product. Prices are in Australian dollars, unless country sets another of the shop's shipping countries: they are then those of that country's store, in its currency. ships_to is the place the site names. The cards show no delivery line, stock line or rating: Get City Beach product gives them. In its own order, the shop can put a few products first that do not pass the filters or the price range, and shows only these when nothing else passes: with a sort, every product passes them. For words it does not know, the shop still shows products that can be unrelated. A search with no match returns an empty list, with the words of the shop in notice. When the shop answers a search with a page that lists no product (gift cards), the run fails with cause no_product_page and the link of that page.

### How do I automatically search City Beach products on citybeach.com?

Ask an AI agent connected to Reduck to run reduck/citybeach.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/citybeach.com/search-products

### Is there a citybeach.com API to search City Beach products?

You do not need one. "Search City Beach products" drives the real citybeach.com pages in a browser, so it works whether or not citybeach.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, country, zipCode, price_max, price_min, refinements.

### What does it return?

It returns url, page, items, query, notice, filters, currency, has_next_page, total_results.

### Do I need to be logged in to citybeach.com?

No. It only uses pages of citybeach.com that are reachable without signing in.

### Does it change anything on citybeach.com, or only read data?

It only reads. It looks things up on citybeach.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/citybeach.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/citybeach.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/citybeach.com/search-products
