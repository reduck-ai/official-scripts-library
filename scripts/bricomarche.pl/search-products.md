# Search Bricomarche products

Automatically search Bricomarche products on bricomarche.pl. Search Bricomarché Poland (bricomarche.pl) by free-text query, one page of about 20 results at a time, in the site's order. Each product has its URL, id, name, price and struck-through price in PLN, the lower price for members of the shop's card programme (coupon) when the card shows one, pictures, availability lines (delivery, in store), the free delivery label, rating, review count, labels and brand. When the query matches a category, the site opens that category and its products are returned; url says which page. Returns total (the product count the page states), page and total_pages. An unknown query returns no items. Prices are the site's national online prices: the site sets no delivery place.

- Site: bricomarche.pl
- Address: `reduck/bricomarche.pl/search-products`
- Updated: 2026-12-27 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bricomarche.pl/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bricomarche.pl/search-products
```

## Input

- `query` (string, required): Free-text search query, in Polish ("wiertarka").
- `page` (integer, optional): Result page; total_pages says how many there are.

## Output

- `url` (string, required): The page the site answered with: the search, or the category it opened.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `title` (string | null, optional): The category's name when the site opened a category.
- `total` (integer | null, optional): The product count the page states.
- `total_pages` (integer | null, optional)

## FAQ

### What does "Search Bricomarche products" do?

Search Bricomarché Poland (bricomarche.pl) by free-text query, one page of about 20 results at a time, in the site's order. Each product has its URL, id, name, price and struck-through price in PLN, the lower price for members of the shop's card programme (coupon) when the card shows one, pictures, availability lines (delivery, in store), the free delivery label, rating, review count, labels and brand. When the query matches a category, the site opens that category and its products are returned; url says which page. Returns total (the product count the page states), page and total_pages. An unknown query returns no items. Prices are the site's national online prices: the site sets no delivery place.

### How do I automatically search Bricomarche products on bricomarche.pl?

Ask an AI agent connected to Reduck to run reduck/bricomarche.pl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bricomarche.pl/search-products

### Is there a bricomarche.pl API to search Bricomarche products?

You do not need one. "Search Bricomarche products" drives the real bricomarche.pl pages in a browser, so it works whether or not bricomarche.pl offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns url, page, items, query, title, total, currency, total_pages.

### Do I need to be logged in to bricomarche.pl?

No. It only uses pages of bricomarche.pl that are reachable without signing in.

### Does it change anything on bricomarche.pl, or only read data?

It only reads. It looks things up on bricomarche.pl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bricomarche.pl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bricomarche.pl/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bricomarche.pl/search-products
