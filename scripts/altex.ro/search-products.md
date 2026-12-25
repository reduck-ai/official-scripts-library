# Search Altex Romania products

Automatically search Altex Romania products on altex.ro. Search altex.ro, the Romanian electronics and appliances shop and marketplace, by free text, with its sort orders, a price range in lei and the filters of its left column (category, brand, stock, promotions, rating, seller, store). Returns one page of 48 results: the count the shop states (it lists 720 at most), has_next_page, and each product's code, link, name, brand, price, price before the discount with its badge, the producer's recommended price (PRP) when the card shows it, picture, stock line, rating, review count, seller and labels. filters gives the values the shop offers for this search. When only open-box units are left, or with the open-box filter, the card shows the lowest open-box price: condition is then "resigilat" and new_price is the price of the new product. The cards show no delivery line, so shipping_price, delivery and ships_to are null: Get Altex Romania product gives them. A search with no match returns an empty list; a word for which the shop opens an information page fails with that page's address.

- Site: altex.ro
- Address: `reduck/altex.ro/search-products`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/altex.ro/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/altex.ro/search-products
```

## Input

- `query` (string, required): The words to search, best in Romanian (for example "televizor samsung"), or a product code.
- `page` (integer, optional): Result page, 48 products a page. has_next_page says when to stop.
- `sort` (string, optional): The shop's sort orders: relevance, name, price up, price down, best sellers (best_buy_desc), biggest discount (best_deal_desc), number of reviews.
- `filters` (array, optional): Filters of the left column, each as group:value, taken from filters in the output of the same search (for example brand-3334:samsung, or in-stoc-5182:in-stoc for products in stock). Values of one group are alternatives; different groups all apply. One the shop does not offer is refused.
- `price_max` (number, optional): Maximum price, in lei.
- `price_min` (number, optional): Minimum price, in lei.

## Output

- `url` (string, required): The search page on altex.ro.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required): The filters the shop offers for this search.
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required): The count the shop states; it stops at 720.

## FAQ

### What does "Search Altex Romania products" do?

Search altex.ro, the Romanian electronics and appliances shop and marketplace, by free text, with its sort orders, a price range in lei and the filters of its left column (category, brand, stock, promotions, rating, seller, store). Returns one page of 48 results: the count the shop states (it lists 720 at most), has_next_page, and each product's code, link, name, brand, price, price before the discount with its badge, the producer's recommended price (PRP) when the card shows it, picture, stock line, rating, review count, seller and labels. filters gives the values the shop offers for this search. When only open-box units are left, or with the open-box filter, the card shows the lowest open-box price: condition is then "resigilat" and new_price is the price of the new product. The cards show no delivery line, so shipping_price, delivery and ships_to are null: Get Altex Romania product gives them. A search with no match returns an empty list; a word for which the shop opens an information page fails with that page's address.

### How do I automatically search Altex Romania products on altex.ro?

Ask an AI agent connected to Reduck to run reduck/altex.ro/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/altex.ro/search-products

### Is there a altex.ro API to search Altex Romania products?

You do not need one. "Search Altex Romania products" drives the real altex.ro pages in a browser, so it works whether or not altex.ro offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, price_max, price_min.

### What does it return?

It returns url, page, items, query, filters, currency, has_next_page, total_results.

### Do I need to be logged in to altex.ro?

No. It only uses pages of altex.ro that are reachable without signing in.

### Does it change anything on altex.ro, or only read data?

It only reads. It looks things up on altex.ro and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/altex.ro/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/altex.ro/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/altex.ro/search-products
