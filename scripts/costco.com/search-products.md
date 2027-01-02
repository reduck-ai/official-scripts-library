# Search Costco products

Automatically search Costco products on costco.com. Search Costco.com by free-text query, with the sort orders of its Sort By list, one page of 24 results at a time, for an optional US ZIP code (zipCode), set as the page's Delivery Location form does. Returns query, page, sort, url, currency, total_results, has_next_page, delivery_zip and items. Each item gives what its card shows: product id, name, link, price in US dollars with the text of the price (a range for a product with options), the saving line (for example "After $5.60 OFF"), list_price (the price before that saving), coupon (a further saving that asks something of the shopper, for example "Buy 2+ Costco Direct items; Instantly save an additional $100 - $400" or "Spend & Save"), picture, rating, review count, the Delivery line and the Buy in Warehouse line, the delivery badge (for example "2-Day Delivery"), the other badges, whether the card is sponsored, and ships_to, the ZIP code the page delivers to. Without zipCode, prices and stock are for the ZIP code Costco gives the browser. A card that asks to sign in or to add to cart for its price has no price. Costco's cards show no item condition and no delivery price, so condition, shipping_price and delivery are null. For some searches (for example a brand and a product type), Costco opens a category page: its products are returned, and url is that page. An item number opens its product page: that product is the one item, with its delivery line and shipping price. When nothing matches, items is empty. A ZIP code Costco refuses fails with its message. When Costco refuses the browser, the run fails with cause "blocked".

- Site: costco.com
- Address: `reduck/costco.com/search-products`
- Updated: 2026-12-28 (v6)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/costco.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/costco.com/search-products
```

## Input

- `query` (string, required): Free-text search query, as typed in Costco's search box.
- `page` (integer, optional): Result page, 24 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order, as a value of the page's Sort By list: score+desc (Best Match, the default), item_location_pricing_salePrice+desc (Price High to Low), item_location_pricing_salePrice+asc (Price Low to High), item_ratings+desc (Ratings High to Low), item_startDate+desc (Newest).
- `zipCode` (string, optional): A US ZIP code to deliver to (e.g. 10001), set as the page's Delivery Location form does: prices and stock are then for it. Without it, the ZIP code Costco gives the browser; ships_to and delivery_zip say which.

## Output

- `url` (string, required): The page the results are read from: the search page, or the category page Costco opens in place of some searches.
- `page` (integer, required)
- `sort` (string, required)
- `items` (array, required): The cards of the page, in page order, with the sponsored cards the page has drawn when the results are read.
- `query` (string, required)
- `currency` (string, required): The currency of every price in this result: USD.
- `has_next_page` (boolean, required)
- `delivery_zip` (string | null, optional): The ZIP code Costco used for prices and stock: zipCode when given, else the one Costco sets from where the browser is.
- `total_results` (integer | null, optional): The number of results Costco counts for this search and sort.

## FAQ

### What does "Search Costco products" do?

Search Costco.com by free-text query, with the sort orders of its Sort By list, one page of 24 results at a time, for an optional US ZIP code (zipCode), set as the page's Delivery Location form does. Returns query, page, sort, url, currency, total_results, has_next_page, delivery_zip and items. Each item gives what its card shows: product id, name, link, price in US dollars with the text of the price (a range for a product with options), the saving line (for example "After $5.60 OFF"), list_price (the price before that saving), coupon (a further saving that asks something of the shopper, for example "Buy 2+ Costco Direct items; Instantly save an additional $100 - $400" or "Spend & Save"), picture, rating, review count, the Delivery line and the Buy in Warehouse line, the delivery badge (for example "2-Day Delivery"), the other badges, whether the card is sponsored, and ships_to, the ZIP code the page delivers to. Without zipCode, prices and stock are for the ZIP code Costco gives the browser. A card that asks to sign in or to add to cart for its price has no price. Costco's cards show no item condition and no delivery price, so condition, shipping_price and delivery are null. For some searches (for example a brand and a product type), Costco opens a category page: its products are returned, and url is that page. An item number opens its product page: that product is the one item, with its delivery line and shipping price. When nothing matches, items is empty. A ZIP code Costco refuses fails with its message. When Costco refuses the browser, the run fails with cause "blocked".

### How do I automatically search Costco products on costco.com?

Ask an AI agent connected to Reduck to run reduck/costco.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/costco.com/search-products

### Is there a costco.com API to search Costco products?

You do not need one. "Search Costco products" drives the real costco.com pages in a browser, so it works whether or not costco.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, zipCode.

### What does it return?

It returns url, page, sort, items, query, currency, delivery_zip, has_next_page, total_results.

### Do I need to be logged in to costco.com?

No. It only uses pages of costco.com that are reachable without signing in.

### Does it change anything on costco.com, or only read data?

It only reads. It looks things up on costco.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/costco.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/costco.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/costco.com/search-products
