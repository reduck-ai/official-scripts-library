# Search AgriEuro Italy products

Automatically search AgriEuro Italy products on agrieuro.com. Search AgriEuro Italy (agrieuro.com), the garden, farm and workshop machinery shop, by free text, through the shop's own search box, with an optional price range. Returns one page of products (20 by default, up to 100): id and link (Get AgriEuro Italy product takes either), name, brand, price in euros, the crossed-out recommended price (Prezzo consigliato) when the shop strikes one, picture, whether it can be had now (Pronta Consegna or Esaurito) and the number in stock, rating, review count, EAN, manufacturer code, category path, the main technical data and, for an outlet product, the condition its name states. Also gives the total count and has_next_page. The search box offers no sort order. It shows no coupon and no delivery line, so coupon, delivery and shipping_price are null: Get AgriEuro Italy product gives them. Many products in stock have a coupon on their page. A product sold on quote has a null price. The shop has no choice of delivery place, so ships_to is null. A query with no match returns an empty list. Texts are in Italian: write the query in Italian.

- Site: agrieuro.com
- Address: `reduck/agrieuro.com/search-products`
- Updated: 2026-12-28 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/agrieuro.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/agrieuro.com/search-products
```

## Input

- `query` (string, required): Free-text query, in Italian, for example "motosega".
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `limit` (integer, optional): Products per page.
- `price_max` (number, optional): Maximum price, in euros.
- `price_min` (number, optional): Minimum price, in euros.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "Search AgriEuro Italy products" do?

Search AgriEuro Italy (agrieuro.com), the garden, farm and workshop machinery shop, by free text, through the shop's own search box, with an optional price range. Returns one page of products (20 by default, up to 100): id and link (Get AgriEuro Italy product takes either), name, brand, price in euros, the crossed-out recommended price (Prezzo consigliato) when the shop strikes one, picture, whether it can be had now (Pronta Consegna or Esaurito) and the number in stock, rating, review count, EAN, manufacturer code, category path, the main technical data and, for an outlet product, the condition its name states. Also gives the total count and has_next_page. The search box offers no sort order. It shows no coupon and no delivery line, so coupon, delivery and shipping_price are null: Get AgriEuro Italy product gives them. Many products in stock have a coupon on their page. A product sold on quote has a null price. The shop has no choice of delivery place, so ships_to is null. A query with no match returns an empty list. Texts are in Italian: write the query in Italian.

### How do I automatically search AgriEuro Italy products on agrieuro.com?

Ask an AI agent connected to Reduck to run reduck/agrieuro.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/agrieuro.com/search-products

### Is there a agrieuro.com API to search AgriEuro Italy products?

You do not need one. "Search AgriEuro Italy products" drives the real agrieuro.com pages in a browser, so it works whether or not agrieuro.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, limit, price_max, price_min.

### What does it return?

It returns page, items, query, has_next_page, total_results.

### Do I need to be logged in to agrieuro.com?

No. It only uses pages of agrieuro.com that are reachable without signing in.

### Does it change anything on agrieuro.com, or only read data?

It only reads. It looks things up on agrieuro.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/agrieuro.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/agrieuro.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/agrieuro.com/search-products
