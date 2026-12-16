# Search notino.be products

Automatically search notino.be products on notino.be. Search Notino Belgium (notino.be, French) by free text, one page of about 24 results at a time. Returns query, page, url, total_count (the "Nombre de produits" the page shows), has_next_page, currency (EUR) and items: url and id (what Get notino.be product takes), product_code, brand, name, variant_name, price, price_prefix ("de" when the price is the lowest of several sizes), labels (Promo, Cadeaux, Nouveauté...), sizes the card lists, rating out of 5, review_count, images, and availability when the card shows a stock warning ("Actuellement indisponible"). A card shows no delivery or condition: those fields are null, Get notino.be product gives them. A search with no match returns an empty items list.

- Site: notino.be
- Address: `reduck/notino.be/search-products`
- Updated: 2026-12-14 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/notino.be/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/notino.be/search-products
```

## Input

- `query` (string, required): Free-text search, e.g. "dior sauvage".
- `page` (integer, optional): Result page; has_next_page says when to stop.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_count` (integer | null, optional)

## FAQ

### What does "Search notino.be products" do?

Search Notino Belgium (notino.be, French) by free text, one page of about 24 results at a time. Returns query, page, url, total_count (the "Nombre de produits" the page shows), has_next_page, currency (EUR) and items: url and id (what Get notino.be product takes), product_code, brand, name, variant_name, price, price_prefix ("de" when the price is the lowest of several sizes), labels (Promo, Cadeaux, Nouveauté...), sizes the card lists, rating out of 5, review_count, images, and availability when the card shows a stock warning ("Actuellement indisponible"). A card shows no delivery or condition: those fields are null, Get notino.be product gives them. A search with no match returns an empty items list.

### How do I automatically search notino.be products on notino.be?

Ask an AI agent connected to Reduck to run reduck/notino.be/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/notino.be/search-products

### Is there a notino.be API to search notino.be products?

You do not need one. "Search notino.be products" drives the real notino.be pages in a browser, so it works whether or not notino.be offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns url, page, items, query, currency, total_count, has_next_page.

### Do I need to be logged in to notino.be?

No. It only uses pages of notino.be that are reachable without signing in.

### Does it change anything on notino.be, or only read data?

It only reads. It looks things up on notino.be and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/notino.be/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/notino.be/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/notino.be/search-products
