# Search Guitar Center products

Automatically search Guitar Center products on guitarcenter.com. Search guitarcenter.com by free-text query and return one page of 24 results: query, page, url, title, total_results, total_pages, has_next_page, currency and items (id, url, name, price, price_text as the card writes it such as "From $599.99", list_price, images, rating, review_count, condition, badges such as "Price Drop" or "On Sale", part number, variant count). Guitar Center often answers a search with a category or brand page (for example "fender stratocaster" opens Fender Stratocasters): the results are then that page's products, and url and title name it. Pass page for the next pages while has_next_page is true. An empty items list means the site found nothing.

- Site: guitarcenter.com
- Address: `reduck/guitarcenter.com/search-products`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/guitarcenter.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/guitarcenter.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 24 results a page. has_next_page says when to stop.

## Output

- `url` (string, required): The page the search opened.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): ISO 4217 code of every price: USD.
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `title` (string | null, optional): The heading of that page, such as a category name.
- `total_pages` (integer, optional)

## FAQ

### What does "Search Guitar Center products" do?

Search guitarcenter.com by free-text query and return one page of 24 results: query, page, url, title, total_results, total_pages, has_next_page, currency and items (id, url, name, price, price_text as the card writes it such as "From $599.99", list_price, images, rating, review_count, condition, badges such as "Price Drop" or "On Sale", part number, variant count). Guitar Center often answers a search with a category or brand page (for example "fender stratocaster" opens Fender Stratocasters): the results are then that page's products, and url and title name it. Pass page for the next pages while has_next_page is true. An empty items list means the site found nothing.

### How do I automatically search Guitar Center products on guitarcenter.com?

Ask an AI agent connected to Reduck to run reduck/guitarcenter.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/guitarcenter.com/search-products

### Is there a guitarcenter.com API to search Guitar Center products?

You do not need one. "Search Guitar Center products" drives the real guitarcenter.com pages in a browser, so it works whether or not guitarcenter.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns url, page, items, query, title, currency, total_pages, has_next_page, total_results.

### Do I need to be logged in to guitarcenter.com?

No. It only uses pages of guitarcenter.com that are reachable without signing in.

### Does it change anything on guitarcenter.com, or only read data?

It only reads. It looks things up on guitarcenter.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/guitarcenter.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/guitarcenter.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/guitarcenter.com/search-products
