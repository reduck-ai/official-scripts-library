# Search GNC products

Automatically search GNC products on gnc.com. Search GNC (gnc.com, United States) by free-text query, with the site's own sort orders and filters: category, price range, products available at the nearest store, and the filters of its panel (brand, customer ratings, product type, flavor, goal, on sale and more). Returns one page of products in items, in the order of the site, each with its name, brand, price, price before a discount, picture, rating, review count, promotions and badges, plus total_results, has_next_page and the filters the site offers for this search with the values to pass back. A product id or url goes to Get GNC product. Prices are in US dollars. zipCode sets the GNC store nearest to a US ZIP code as "My Store", which ships_to names; it changes which products in_store_pickup keeps, not the prices. When no store is near, GNC keeps the store it chose. GNC's cards show no stock or delivery line, so availability, delivery and shipping_price are null. GNC often answers a query it does not know with loosely related products; items is empty only when GNC says it found none. Some queries open another GNC page, such as its deals page: items then holds the products of that page, and url says which one it is. A query that leads out of the store, such as gift cards, fails with an error that says where.

- Site: gnc.com
- Address: `reduck/gnc.com/search-products`
- Updated: 2026-12-25 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/gnc.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/gnc.com/search-products
```

## Input

- `query` (string, required): What to search for, for example "creatine" or "vitamin d".
- `page` (integer, optional): Result page, from 1. has_next_page says when to stop.
- `sort` (string, optional): Sort order. Default: relevance.
- `limit` (integer, optional): Products per page (GNC shows 30). Keep the same limit when you ask for the next page.
- `zipCode` (string, optional): US ZIP code: sets the nearest GNC store. Default: the store GNC chooses for the browser.
- `category` (string, optional): Keep one category, by a value of the category filter in filters, for example "creatine-shopall".
- `price_max` (number, optional): Maximum price, in US dollars.
- `price_min` (number, optional): Minimum price, in US dollars.
- `refinements` (array, optional): Filters of the site, each as id:value taken from filters of an earlier search, for example "brand:Optimum Nutrition" or "productMoreWaysToShop:On Sale". Values of one filter are alternatives; different filters all apply.
- `in_store_pickup` (boolean, optional): Keep only the products that can be picked up at the store named in ships_to.

## Output

- `url` (string, required): The page GNC answered with.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required): The filters GNC offers for this search. Pass a category value as category, any other as id:value in refinements.
- `ships_to` (string | null, required): The place the page names, in its words, for example "My Store: New York".
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): The number of products GNC counts. Null on a page that gives no count.

## FAQ

### What does "Search GNC products" do?

Search GNC (gnc.com, United States) by free-text query, with the site's own sort orders and filters: category, price range, products available at the nearest store, and the filters of its panel (brand, customer ratings, product type, flavor, goal, on sale and more). Returns one page of products in items, in the order of the site, each with its name, brand, price, price before a discount, picture, rating, review count, promotions and badges, plus total_results, has_next_page and the filters the site offers for this search with the values to pass back. A product id or url goes to Get GNC product. Prices are in US dollars. zipCode sets the GNC store nearest to a US ZIP code as "My Store", which ships_to names; it changes which products in_store_pickup keeps, not the prices. When no store is near, GNC keeps the store it chose. GNC's cards show no stock or delivery line, so availability, delivery and shipping_price are null. GNC often answers a query it does not know with loosely related products; items is empty only when GNC says it found none. Some queries open another GNC page, such as its deals page: items then holds the products of that page, and url says which one it is. A query that leads out of the store, such as gift cards, fails with an error that says where.

### How do I automatically search GNC products on gnc.com?

Ask an AI agent connected to Reduck to run reduck/gnc.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gnc.com/search-products

### Is there a gnc.com API to search GNC products?

You do not need one. "Search GNC products" drives the real gnc.com pages in a browser, so it works whether or not gnc.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, zipCode, category, price_max, price_min, refinements, in_store_pickup.

### What does it return?

It returns url, page, items, query, filters, ships_to, has_next_page, total_results.

### Do I need to be logged in to gnc.com?

No. It only uses pages of gnc.com that are reachable without signing in.

### Does it change anything on gnc.com, or only read data?

It only reads. It looks things up on gnc.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/gnc.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gnc.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/gnc.com/search-products
