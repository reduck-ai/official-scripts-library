# Search Buscalibre Argentina books

Automatically search Buscalibre Argentina books on buscalibre.com.ar. Search the books of buscalibre.com.ar (Argentina) by title, author or ISBN, with the site's own filters: condition, category and fast shipping, and its sort orders. Returns one page of up to 50 results: total_results, has_next_page and items (id, url, name, author, details, price in Argentine pesos, list_price, coupon, discount, used_offer, images, rating, review_count, condition, badges, isbn, ships_to). coupon is a promotion the shopper must act on, such as "Promoción 3x2"; used_offer is the card's line that sells a used copy at another price. When the search matches one single book, as an ISBN does, the site opens its page: that book is then the only item, with its availability and delivery line. Result cards show no stock or delivery line, so availability, delivery and shipping_price are null on them; Get Buscalibre Argentina book gives availability and delivery. A search with no match, or a page past the last one, returns an empty list with the site's message.

- Site: buscalibre.com.ar
- Address: `reduck/buscalibre.com.ar/search-products`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/buscalibre.com.ar/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/buscalibre.com.ar/search-products
```

## Input

- `query` (string, required): Title, author or ISBN.
- `page` (integer, optional): Result page, 50 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance (the site's default), price-asc (lowest price first) or best-sellers.
- `limit` (integer, optional): The most items to return from the page, in page order.
- `category` (string, optional): Keep one category: A arts, D biography and literary studies, U computing, G reference, L law, K economics and business, W lifestyle and hobbies, F fiction, Q philosophy and religion, N history, Y children and teenagers, C language, P mathematics and science, M medicine, X graphic novels and comics, V health and personal development, J society and social sciences, T technology and engineering.
- `condition` (string, optional): Keep only new, used or antiquarian books. Omit for all.
- `fast_shipping` (boolean, optional): Keep only the books the site marks "Rápido" (express shipping).

## Output

- `url` (string, required): The page the site answered with.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `has_next_page` (boolean, required)
- `message` (string | null, optional): What the site says when nothing matches. Null when there are results.
- `total_results` (integer | null, optional): The count the page shows. Null when the site opened the page of a single book.

## FAQ

### What does "Search Buscalibre Argentina books" do?

Search the books of buscalibre.com.ar (Argentina) by title, author or ISBN, with the site's own filters: condition, category and fast shipping, and its sort orders. Returns one page of up to 50 results: total_results, has_next_page and items (id, url, name, author, details, price in Argentine pesos, list_price, coupon, discount, used_offer, images, rating, review_count, condition, badges, isbn, ships_to). coupon is a promotion the shopper must act on, such as "Promoción 3x2"; used_offer is the card's line that sells a used copy at another price. When the search matches one single book, as an ISBN does, the site opens its page: that book is then the only item, with its availability and delivery line. Result cards show no stock or delivery line, so availability, delivery and shipping_price are null on them; Get Buscalibre Argentina book gives availability and delivery. A search with no match, or a page past the last one, returns an empty list with the site's message.

### How do I automatically search Buscalibre Argentina books on buscalibre.com.ar?

Ask an AI agent connected to Reduck to run reduck/buscalibre.com.ar/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/buscalibre.com.ar/search-products

### Is there a buscalibre.com.ar API to search Buscalibre Argentina books?

You do not need one. "Search Buscalibre Argentina books" drives the real buscalibre.com.ar pages in a browser, so it works whether or not buscalibre.com.ar offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, category, condition, fast_shipping.

### What does it return?

It returns url, page, items, query, message, has_next_page, total_results.

### Do I need to be logged in to buscalibre.com.ar?

No. It only uses pages of buscalibre.com.ar that are reachable without signing in.

### Does it change anything on buscalibre.com.ar, or only read data?

It only reads. It looks things up on buscalibre.com.ar and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/buscalibre.com.ar/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/buscalibre.com.ar/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/buscalibre.com.ar/search-products
