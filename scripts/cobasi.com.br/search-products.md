# Search Cobasi products

Automatically search Cobasi products on cobasi.com.br. Search Cobasi (cobasi.com.br, the Brazilian pet, home and garden shop) by free text, with the site's sort orders, its price range and the filters of its left column (department, category, brand, age, weight and others). Returns one page of up to 20 results in the site's order, the total count and whether a next page exists. Each product has its id, sku and URL (Get Cobasi product takes the URL or the id), name, brand, the size the card shows first, its price in Brazilian reais, the struck-through price and discount when reduced, the price for Compra Programada subscribers, badges, picture, stock and its other sizes with their prices. Pass zipCode (a Brazilian CEP) to add the delivery and pickup lines that each product's own page gives for that place; when the site gives no answer for a product, these fields are null. The cards show no stock line, rating or review count. Ask for include_refinements to get the filters this search offers, then pass their values back in refinements. A search with no match, or a page after the last one, returns an empty list.

- Site: cobasi.com.br
- Address: `reduck/cobasi.com.br/search-products`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cobasi.com.br/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cobasi.com.br/search-products
```

## Input

- `query` (string, required): Free-text search, for example "ração golden", or a product's sku.
- `page` (integer, optional): Result page, 20 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: biggest discount, lowest price, highest price, newest. Omit for relevance, the site's default.
- `limit` (integer, optional): Keep only the first results of the page.
- `zipCode` (string, optional): A Brazilian CEP, for example 01310-100, to get each product's delivery to it. Omit for no place, the site's default.
- `max_price` (number, optional): Highest price, in reais.
- `min_price` (number, optional): Lowest price, in reais.
- `refinements` (array, optional): Filters to apply, by the value of an option in refinements, for example ["brand/golden", "category-1/gatos"].
- `include_refinements` (boolean, optional): Also return the filters the site offers for this search.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `refinements` (array | null, optional): Null unless include_refinements is true.
- `total_results` (integer | null, optional): Null on a page after the last one.

## FAQ

### What does "Search Cobasi products" do?

Search Cobasi (cobasi.com.br, the Brazilian pet, home and garden shop) by free text, with the site's sort orders, its price range and the filters of its left column (department, category, brand, age, weight and others). Returns one page of up to 20 results in the site's order, the total count and whether a next page exists. Each product has its id, sku and URL (Get Cobasi product takes the URL or the id), name, brand, the size the card shows first, its price in Brazilian reais, the struck-through price and discount when reduced, the price for Compra Programada subscribers, badges, picture, stock and its other sizes with their prices. Pass zipCode (a Brazilian CEP) to add the delivery and pickup lines that each product's own page gives for that place; when the site gives no answer for a product, these fields are null. The cards show no stock line, rating or review count. Ask for include_refinements to get the filters this search offers, then pass their values back in refinements. A search with no match, or a page after the last one, returns an empty list.

### How do I automatically search Cobasi products on cobasi.com.br?

Ask an AI agent connected to Reduck to run reduck/cobasi.com.br/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cobasi.com.br/search-products

### Is there a cobasi.com.br API to search Cobasi products?

You do not need one. "Search Cobasi products" drives the real cobasi.com.br pages in a browser, so it works whether or not cobasi.com.br offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, zipCode, max_price, min_price, refinements, include_refinements.

### What does it return?

It returns url, page, items, query, currency, refinements, has_next_page, total_results.

### Do I need to be logged in to cobasi.com.br?

No. It only uses pages of cobasi.com.br that are reachable without signing in.

### Does it change anything on cobasi.com.br, or only read data?

It only reads. It looks things up on cobasi.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cobasi.com.br/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cobasi.com.br/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cobasi.com.br/search-products
