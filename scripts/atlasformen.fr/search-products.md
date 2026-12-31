# Search Atlas for Men products

Automatically search Atlas for Men products on atlasformen.fr. Search Atlas for Men France (atlasformen.fr: outdoor clothing, shoes and accessories, with partner sellers) by free text, 24 products a page, with the site's sort orders, a price range and the filters it offers for the search. The site answers a query with the category that fits it best, sometimes with a filter it sets by itself: title and category_url say which. For each product: its reference, link (Get Atlas for Men product takes either), name, brand, price in euros (price_from when it starts there), the struck-through price, discount, coupon (the offer to activate in the basket, with its condition and the price it gives), badges, seller, colours, sizes with their stock, pictures and rating. Cards show no number of reviews and no delivery date, so review_count is null, and delivery only says when it is free: Get Atlas for Men product gives the rest. The exact reference of a product returns that product alone, with product_url. The site has no postcode or country picker, so ships_to is null. A search with no match, or a page past the last one, gives an empty list. A filter the site does not offer is refused with an error that lists the filters. Texts are in French.

- Site: atlasformen.fr
- Address: `reduck/atlasformen.fr/search-products`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/atlasformen.fr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/atlasformen.fr/search-products
```

## Input

- `query` (string, required): Free text, or the reference of a product (Q5104).
- `page` (integer, optional): Result page, 24 products each. has_next_page says when to stop.
- `sort` (string, optional): price_min (cheapest first), price_max (most expensive first) or promotion. Omit for the site's own order.
- `price_max` (integer, optional): Maximum price in euros.
- `price_min` (integer, optional): Minimum price in euros.
- `refinements` (array, optional): Filters as group:value, for example taille:L or vendeur:Atlas For Men, taken from refinements of the same search. Values of one group are alternatives; different groups all apply.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `title` (string | null, required): The title of the list the site answers with, for example Polaires Homme.
- `currency` (string, required)
- `product_url` (string | null, required): The product the site opens when the query is its reference. Null for a list.
- `refinements` (array, required): The filters the site offers for this list.
- `category_url` (string | null, required): The page of that list on the site, with the filters applied.
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "Search Atlas for Men products" do?

Search Atlas for Men France (atlasformen.fr: outdoor clothing, shoes and accessories, with partner sellers) by free text, 24 products a page, with the site's sort orders, a price range and the filters it offers for the search. The site answers a query with the category that fits it best, sometimes with a filter it sets by itself: title and category_url say which. For each product: its reference, link (Get Atlas for Men product takes either), name, brand, price in euros (price_from when it starts there), the struck-through price, discount, coupon (the offer to activate in the basket, with its condition and the price it gives), badges, seller, colours, sizes with their stock, pictures and rating. Cards show no number of reviews and no delivery date, so review_count is null, and delivery only says when it is free: Get Atlas for Men product gives the rest. The exact reference of a product returns that product alone, with product_url. The site has no postcode or country picker, so ships_to is null. A search with no match, or a page past the last one, gives an empty list. A filter the site does not offer is refused with an error that lists the filters. Texts are in French.

### How do I automatically search Atlas for Men products on atlasformen.fr?

Ask an AI agent connected to Reduck to run reduck/atlasformen.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/atlasformen.fr/search-products

### Is there a atlasformen.fr API to search Atlas for Men products?

You do not need one. "Search Atlas for Men products" drives the real atlasformen.fr pages in a browser, so it works whether or not atlasformen.fr offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, price_max, price_min, refinements.

### What does it return?

It returns page, items, query, title, currency, product_url, refinements, category_url, has_next_page, total_results.

### Do I need to be logged in to atlasformen.fr?

No. It only uses pages of atlasformen.fr that are reachable without signing in.

### Does it change anything on atlasformen.fr, or only read data?

It only reads. It looks things up on atlasformen.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/atlasformen.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/atlasformen.fr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/atlasformen.fr/search-products
