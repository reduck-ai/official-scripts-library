# Search Breville products

Automatically search Breville products on breville.com. Search breville.com by free text, in its Australian store or, with country, in its New Zealand, US or Canadian one. Returns one page of results with the store's own sort orders (relevance, price) and filters (product category, products, accessories or parts, colour), the total and the filter values with their counts. Each colour of a product is its own result. Each result has its name, link, model (sku), price and the struck-through price before a discount, discount, pictures, colour, category, materials, star rating and review count. A result card shows no stock: availability is null, and Get Breville product gives it. delivery is the store's delivery line, with its minimum order. A search with no match returns an empty list. There is no price range: sort by price instead. The site asks for no postcode before the checkout.

- Site: breville.com
- Address: `reduck/breville.com/search-products`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/breville.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/breville.com/search-products
```

## Input

- `query` (string, required): Free-text search, for example "coffee grinder", or a model number.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance, price from low to high, or price from high to low.
- `color` (array, optional): Colours to keep, as filters.colors gives them, for example "Black Truffle".
- `limit` (integer, optional): Results per page. The site shows 12.
- `country` (string, optional): The country to deliver to, which chooses the store and its currency: AU (default), NZ, US or CA.
- `category` (array, optional): Product categories to keep, as filters.categories gives them, for example "Coffee & Espresso".
- `product_type` (string, optional): Only appliances (products), accessories or spare parts. Omit for all.

## Output

- `url` (string, required): The search page of the store. Its address holds the query only, not the filters or the sort.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (object, required): The filter values the store offers for this search, with the number of results of each.
- `currency` (string, required): The store's currency.
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "Search Breville products" do?

Search breville.com by free text, in its Australian store or, with country, in its New Zealand, US or Canadian one. Returns one page of results with the store's own sort orders (relevance, price) and filters (product category, products, accessories or parts, colour), the total and the filter values with their counts. Each colour of a product is its own result. Each result has its name, link, model (sku), price and the struck-through price before a discount, discount, pictures, colour, category, materials, star rating and review count. A result card shows no stock: availability is null, and Get Breville product gives it. delivery is the store's delivery line, with its minimum order. A search with no match returns an empty list. There is no price range: sort by price instead. The site asks for no postcode before the checkout.

### How do I automatically search Breville products on breville.com?

Ask an AI agent connected to Reduck to run reduck/breville.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/breville.com/search-products

### Is there a breville.com API to search Breville products?

You do not need one. "Search Breville products" drives the real breville.com pages in a browser, so it works whether or not breville.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, color, limit, country, category, product_type.

### What does it return?

It returns url, page, items, query, filters, currency, has_next_page, total_results.

### Do I need to be logged in to breville.com?

No. It only uses pages of breville.com that are reachable without signing in.

### Does it change anything on breville.com, or only read data?

It only reads. It looks things up on breville.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/breville.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/breville.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/breville.com/search-products
