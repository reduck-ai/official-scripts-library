# Search Blancheporte products

Automatically search Blancheporte products on blancheporte.fr. Search Blancheporte (blancheporte.fr), the French shop of clothes, lingerie, shoes and home linen, by free text or product reference, with the site's own filters (size, colour, material, pattern, price) and sort orders. Returns one page of results: each product's id, URL, name, price in euros, badge, current offer, pictures, colours, sizes with those sold out, and rating, with the total and the filters the page offers for this search. A price is often the lowest of the sizes (price_from). items is empty when Blancheporte says it has no match. A few words, such as "noel", open a themed page with no product: the run then fails with an error that gives its URL. Stock and delivery are on the product's page, which Get Blancheporte product reads.

- Site: blancheporte.fr
- Address: `reduck/blancheporte.fr/search-products`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/blancheporte.fr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/blancheporte.fr/search-products
```

## Input

- `query` (string, required): Free-text search, in French, or a product reference such as 703413.
- `page` (integer, optional): Result page, of limit products each.
- `sort` (string, optional): Sort order. Omit for the order the site chooses for the search.
- `limit` (integer, optional): Products a page.
- `price_max` (number, optional): Maximum price, in euros.
- `price_min` (number, optional): Minimum price, in euros.
- `refinements` (array, optional): Filters as group:value, taken from filters of an earlier call, for example bp_tailleFemme:48 (size) or bp_colorRefinement:bleu (colour). Values of one group are alternatives; different groups all apply.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer | null, required): The number of products the page counts. Null past the last page.
- `filters` (array, required): The filters the page offers, each option with the value that refinements takes.
- `has_next_page` (boolean, required)

## FAQ

### What does "Search Blancheporte products" do?

Search Blancheporte (blancheporte.fr), the French shop of clothes, lingerie, shoes and home linen, by free text or product reference, with the site's own filters (size, colour, material, pattern, price) and sort orders. Returns one page of results: each product's id, URL, name, price in euros, badge, current offer, pictures, colours, sizes with those sold out, and rating, with the total and the filters the page offers for this search. A price is often the lowest of the sizes (price_from). items is empty when Blancheporte says it has no match. A few words, such as "noel", open a themed page with no product: the run then fails with an error that gives its URL. Stock and delivery are on the product's page, which Get Blancheporte product reads.

### How do I automatically search Blancheporte products on blancheporte.fr?

Ask an AI agent connected to Reduck to run reduck/blancheporte.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/blancheporte.fr/search-products

### Is there a blancheporte.fr API to search Blancheporte products?

You do not need one. "Search Blancheporte products" drives the real blancheporte.fr pages in a browser, so it works whether or not blancheporte.fr offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, price_max, price_min, refinements.

### What does it return?

It returns url, page, items, query, total, filters, has_next_page.

### Do I need to be logged in to blancheporte.fr?

No. It only uses pages of blancheporte.fr that are reachable without signing in.

### Does it change anything on blancheporte.fr, or only read data?

It only reads. It looks things up on blancheporte.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/blancheporte.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/blancheporte.fr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/blancheporte.fr/search-products
