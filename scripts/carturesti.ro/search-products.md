# Search Cărturești products

Automatically search Cărturești products on carturesti.ro. Search Cărturești (Romanian bookshop: books, music, games, toys, tea, stationery, gifts) by free text, with the site's own sort, product type and filters. Returns one page of results: query, url, page, total, has_next_page, items, and the product_types and filters that the site offers for this search, with their values. Each item has its id and url (both work in Get Cărturești product), name, by (author or brand), price in lei (RON), discount as the card shows it (for example "30%"), availability in the site's words, delivery_24h, badges and images. A result card shows no price before the discount, no rating and no delivery line, so list_price, rating, review_count, delivery and shipping_price are null here: Get Cărturești product gives them. items is empty when nothing matches. Past the last page, the site gives its last page again: page says which one was read.

- Site: carturesti.ro
- Address: `reduck/carturesti.ro/search-products`
- Updated: 2026-12-29 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/carturesti.ro/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/carturesti.ro/search-products
```

## Input

- `query` (string, required): Free text: a title, an author, a brand, an ISBN.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order. smart is the site's own mix ("Smart").
- `filters` (array, optional): Filters as name:value, from filters of an earlier search: "price_diff:1" (reduced products only), "stock_label:in-stoc", "price:[50 TO 100]", "brand:Funko". Values of one name are alternatives; different names all apply.
- `per_page` (integer, optional): Results on a page.
- `product_type` (string, optional): Keep one type of product, by its value in product_types of an earlier search ("26" is books).

## Output

- `url` (string, required)
- `page` (integer, required): The page that was read.
- `items` (array, required)
- `query` (string, required)
- `total` (integer, required)
- `filters` (array, required)
- `has_next_page` (boolean, required)
- `product_types` (array, required)

## FAQ

### What does "Search Cărturești products" do?

Search Cărturești (Romanian bookshop: books, music, games, toys, tea, stationery, gifts) by free text, with the site's own sort, product type and filters. Returns one page of results: query, url, page, total, has_next_page, items, and the product_types and filters that the site offers for this search, with their values. Each item has its id and url (both work in Get Cărturești product), name, by (author or brand), price in lei (RON), discount as the card shows it (for example "30%"), availability in the site's words, delivery_24h, badges and images. A result card shows no price before the discount, no rating and no delivery line, so list_price, rating, review_count, delivery and shipping_price are null here: Get Cărturești product gives them. items is empty when nothing matches. Past the last page, the site gives its last page again: page says which one was read.

### How do I automatically search Cărturești products on carturesti.ro?

Ask an AI agent connected to Reduck to run reduck/carturesti.ro/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carturesti.ro/search-products

### Is there a carturesti.ro API to search Cărturești products?

You do not need one. "Search Cărturești products" drives the real carturesti.ro pages in a browser, so it works whether or not carturesti.ro offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, per_page, product_type.

### What does it return?

It returns url, page, items, query, total, filters, has_next_page, product_types.

### Do I need to be logged in to carturesti.ro?

No. It only uses pages of carturesti.ro that are reachable without signing in.

### Does it change anything on carturesti.ro, or only read data?

It only reads. It looks things up on carturesti.ro and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/carturesti.ro/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carturesti.ro/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/carturesti.ro/search-products
