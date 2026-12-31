# Search Bing Lee products

Automatically search Bing Lee products on binglee.com.au. Search Bing Lee (binglee.com.au, Australian electronics and appliances) by free text, up to 24 results a page, with the shop's sort orders, filters (type, category, brand, clearance, in stock, on sale, promotion) and a price range. Each product has its id and link (Get Bing Lee product takes either), model number, name, brand, price in Australian dollars, the struck-through ticket price, when the reduced price ends, the coupon (a bundle to buy or a cashback to claim, in the shop's words), every promotion, labels, picture, rating, review count and whether it is sold out. The shop hides the price of a sold-out clearance product: price is then null. For some words ("stove") the shop opens a category, brand or product page: its products are returned and redirected_to names it. A search of three words or more is read as a sentence by the shop, and understood_as gives the filters it drew. The cards show no stock or delivery line: Get Bing Lee product gives them for a postcode. A search with no match returns an empty list.

- Site: binglee.com.au
- Address: `reduck/binglee.com.au/search-products`
- Updated: 2026-12-30 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/binglee.com.au/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/binglee.com.au/search-products
```

## Input

- `query` (string, required): The words to search, e.g. dyson vacuum.
- `page` (integer, optional)
- `sort` (string, optional): One of the shop's own orders.
- `limit` (integer, optional): Keep it the same from one page to the next.
- `filters` (array, optional): Filters as id:value, taken from filters of an earlier call, e.g. brandName:Dyson, isDiscounted:true, hasStockOnHand:true. Two values of one filter give the products that have either.
- `zipCode` (string, optional): An Australian postcode (2150), set as the shop's postcode box does, with the first suburb it suggests. Products and prices are the same everywhere: Get Bing Lee product gives the delivery.
- `maxPrice` (number, optional)
- `minPrice` (number, optional)

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer, required)
- `filters` (array, required): The filters the shop offers for these results, with their values.
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `redirected_to` (string | null, optional): The name of the category, brand or product page the shop opens for this search, whose products are then returned. Null for a list of results.
- `understood_as` (array, optional): The filters the shop itself drew from the words of a search of three words or more, e.g. brandName:Samsung. Empty when it drew none.

## FAQ

### What does "Search Bing Lee products" do?

Search Bing Lee (binglee.com.au, Australian electronics and appliances) by free text, up to 24 results a page, with the shop's sort orders, filters (type, category, brand, clearance, in stock, on sale, promotion) and a price range. Each product has its id and link (Get Bing Lee product takes either), model number, name, brand, price in Australian dollars, the struck-through ticket price, when the reduced price ends, the coupon (a bundle to buy or a cashback to claim, in the shop's words), every promotion, labels, picture, rating, review count and whether it is sold out. The shop hides the price of a sold-out clearance product: price is then null. For some words ("stove") the shop opens a category, brand or product page: its products are returned and redirected_to names it. A search of three words or more is read as a sentence by the shop, and understood_as gives the filters it drew. The cards show no stock or delivery line: Get Bing Lee product gives them for a postcode. A search with no match returns an empty list.

### How do I automatically search Bing Lee products on binglee.com.au?

Ask an AI agent connected to Reduck to run reduck/binglee.com.au/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/binglee.com.au/search-products

### Is there a binglee.com.au API to search Bing Lee products?

You do not need one. "Search Bing Lee products" drives the real binglee.com.au pages in a browser, so it works whether or not binglee.com.au offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters, zipCode, maxPrice, minPrice.

### What does it return?

It returns url, page, items, query, total, filters, currency, has_next_page, redirected_to, understood_as.

### Do I need to be logged in to binglee.com.au?

No. It only uses pages of binglee.com.au that are reachable without signing in.

### Does it change anything on binglee.com.au, or only read data?

It only reads. It looks things up on binglee.com.au and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/binglee.com.au/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/binglee.com.au/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/binglee.com.au/search-products
