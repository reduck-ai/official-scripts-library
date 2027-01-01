# Search Better World Books

Automatically search Better World Books on betterworldbooks.com. Search Better World Books (new and used books, US store) by title, author or ISBN. Returns one page of results (24 a page): query, page, total_results, has_next_page, currency and items. Each item has its url, isbn13, name, author, format (Paperback, Hardcover…), the price of the copy the card shows with its condition ("Used Very Good", "New"), its cover picture and badges such as "Shelf Steals®". Cards show no rating, delivery or struck price: those fields are null. An empty items list means the site found no match.

- Site: betterworldbooks.com
- Address: `reduck/betterworldbooks.com/search-products`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/betterworldbooks.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/betterworldbooks.com/search-products
```

## Input

- `query` (string, required): Title, author or ISBN to search for.
- `page` (integer, optional): Result page, 24 results a page.
- `zipCode` (string, optional): Not used: Better World Books asks for no postcode before checkout; its prices are the same across the US.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): USD.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): The count of results the page gives.

## FAQ

### What does "Search Better World Books" do?

Search Better World Books (new and used books, US store) by title, author or ISBN. Returns one page of results (24 a page): query, page, total_results, has_next_page, currency and items. Each item has its url, isbn13, name, author, format (Paperback, Hardcover…), the price of the copy the card shows with its condition ("Used Very Good", "New"), its cover picture and badges such as "Shelf Steals®". Cards show no rating, delivery or struck price: those fields are null. An empty items list means the site found no match.

### How do I automatically search Better World Books on betterworldbooks.com?

Ask an AI agent connected to Reduck to run reduck/betterworldbooks.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/betterworldbooks.com/search-products

### Is there a betterworldbooks.com API to search Better World Books?

You do not need one. "Search Better World Books" drives the real betterworldbooks.com pages in a browser, so it works whether or not betterworldbooks.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, zipCode.

### What does it return?

It returns url, page, items, query, currency, has_next_page, total_results.

### Do I need to be logged in to betterworldbooks.com?

No. It only uses pages of betterworldbooks.com that are reachable without signing in.

### Does it change anything on betterworldbooks.com, or only read data?

It only reads. It looks things up on betterworldbooks.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/betterworldbooks.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/betterworldbooks.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/betterworldbooks.com/search-products
