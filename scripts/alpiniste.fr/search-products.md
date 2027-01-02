# Search alpiniste.fr products

Automatically search alpiniste.fr products on alpiniste.fr. Search the outdoor shop alpiniste.fr by free text, with its sort orders and paging (72 results a page). Returns the query, page, url, currency and items: each with its url, id (article number), brand, name, category, price, the price as the card writes it (a starting price reads "à partir de"), list_price (struck-through price), discount badge, colors, rating, review_count and images. An empty list when the shop finds nothing.

- Site: alpiniste.fr
- Address: `reduck/alpiniste.fr/search-products`
- Updated: 2027-01-02 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/alpiniste.fr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/alpiniste.fr/search-products
```

## Input

- `query` (string, required): Free-text search, as typed in the shop's search box.
- `page` (integer, optional): Result page, 72 results a page.
- `sort` (string, optional): Sort order: popular (Les plus populaires, the default), price_asc (Prix le plus bas), price_desc (Prix le plus élevé), discount_desc (Remise la plus forte), rating_desc (Meilleures évaluations), newest (Le plus récent d'abord).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, optional): True when the page is full (72 results), so a next page may exist.

## FAQ

### What does "Search alpiniste.fr products" do?

Search the outdoor shop alpiniste.fr by free text, with its sort orders and paging (72 results a page). Returns the query, page, url, currency and items: each with its url, id (article number), brand, name, category, price, the price as the card writes it (a starting price reads "à partir de"), list_price (struck-through price), discount badge, colors, rating, review_count and images. An empty list when the shop finds nothing.

### How do I automatically search alpiniste.fr products on alpiniste.fr?

Ask an AI agent connected to Reduck to run reduck/alpiniste.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alpiniste.fr/search-products

### Is there a alpiniste.fr API to search alpiniste.fr products?

You do not need one. "Search alpiniste.fr products" drives the real alpiniste.fr pages in a browser, so it works whether or not alpiniste.fr offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, items, query, currency, has_next_page.

### Do I need to be logged in to alpiniste.fr?

No. It only uses pages of alpiniste.fr that are reachable without signing in.

### Does it change anything on alpiniste.fr, or only read data?

It only reads. It looks things up on alpiniste.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/alpiniste.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alpiniste.fr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/alpiniste.fr/search-products
