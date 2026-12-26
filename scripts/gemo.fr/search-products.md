# Search GEMO products

Automatically search GEMO products on gemo.fr. Search the products of GEMO (gemo.fr, French shoe and clothing store) by free text or by product reference, 30 a page. Each result has its GEMO reference, link (the url that Get GEMO product takes), name, brand when the card names one, price in euros, struck-through price and discount badge when it is reduced, other badges, rating, review count and picture. The result cards show no stock, delivery or condition, so availability, condition, shipping_price, delivery and ships_to are null: Get GEMO product gives them. filters lists the filters of the site for this search (product type, size, colour, brand), with the number of products of each value: pass a value back in filters to narrow the search. By default the site lists only the products it can deliver; set deliverable_only to false to also list those sold out online. The site offers no sort. A search that matches nothing, and a page past the last one, return an empty list. Prices and stock are for France. Texts are in French.

- Site: gemo.fr
- Address: `reduck/gemo.fr/search-products`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/gemo.fr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/gemo.fr/search-products
```

## Input

- `query` (string, required): Free-text search, best in French (for example bottines), or a product reference (for example 50187712).
- `page` (integer, optional): The page of results, 30 products a page. has_next_page says when to stop.
- `limit` (integer, optional): The most products to return from the page.
- `filters` (array, optional): Filters of the site, each the filter of a value in filters of an earlier result, for example axis_size=38. Values of one group are alternatives; different groups all apply.
- `deliverable_only` (boolean, optional): The site's filter "Disponible en livraison", on by default as on the site.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer, required): The number of products the site states for the search.
- `filters` (array, required): The filters the site offers for this search.
- `currency` (string, required): EUR, the currency of every price.
- `has_next_page` (boolean, required)

## FAQ

### What does "Search GEMO products" do?

Search the products of GEMO (gemo.fr, French shoe and clothing store) by free text or by product reference, 30 a page. Each result has its GEMO reference, link (the url that Get GEMO product takes), name, brand when the card names one, price in euros, struck-through price and discount badge when it is reduced, other badges, rating, review count and picture. The result cards show no stock, delivery or condition, so availability, condition, shipping_price, delivery and ships_to are null: Get GEMO product gives them. filters lists the filters of the site for this search (product type, size, colour, brand), with the number of products of each value: pass a value back in filters to narrow the search. By default the site lists only the products it can deliver; set deliverable_only to false to also list those sold out online. The site offers no sort. A search that matches nothing, and a page past the last one, return an empty list. Prices and stock are for France. Texts are in French.

### How do I automatically search GEMO products on gemo.fr?

Ask an AI agent connected to Reduck to run reduck/gemo.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gemo.fr/search-products

### Is there a gemo.fr API to search GEMO products?

You do not need one. "Search GEMO products" drives the real gemo.fr pages in a browser, so it works whether or not gemo.fr offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, limit, filters, deliverable_only.

### What does it return?

It returns url, page, items, query, total, filters, currency, has_next_page.

### Do I need to be logged in to gemo.fr?

No. It only uses pages of gemo.fr that are reachable without signing in.

### Does it change anything on gemo.fr, or only read data?

It only reads. It looks things up on gemo.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/gemo.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gemo.fr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/gemo.fr/search-products
