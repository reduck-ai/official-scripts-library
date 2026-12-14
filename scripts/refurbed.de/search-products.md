# Search refurbed.de products

Automatically search refurbed.de products on refurbed.de. Search refurbed.de, the German shop of refurbished tech, by free-text query, with the site's sort (popularity, price ascending or descending), a price range in euros and the filters the site offers for the search (brand, storage, screen size, colour…), whose keys and values each answer lists in filters. Returns one page of results (16 a page) in the site's order: each product's name, URL, product and offer ids, brand, category, image, price in euros and the struck-through price the tile shows with its text (for refurbished items, the price of the item new, for example "805,68 € (Neu)"), the tile's badges (for example "Bestseller") and rating. Also returns the total count the site states, has_next_page, the filters and the price range of the search. The site answers a query with no exact match with the products closest to it, so a search rarely returns nothing. A filter key the search does not offer is refused. Texts are in German.

- Site: refurbed.de
- Address: `reduck/refurbed.de/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/refurbed.de/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/refurbed.de/search-products
```

## Input

- `query` (string, required): Free-text search query, for example "iphone 13".
- `page` (integer, optional): Result page, 16 products a page. has_next_page says when to stop.
- `sort` (string, optional): The site's sort: popular (popularity, the default), price_asc, price_desc.
- `filters` (array, optional): Filters as key:value, with a key and a value from filters of an earlier answer for the same query: e96:Apple (a brand, by its name), n2:256-1000 (a range, here storage in GB). Values of one key are alternatives; different keys all apply.
- `price_max` (number, optional): Maximum price in euros.
- `price_min` (number, optional): Minimum price in euros.

## Output

- `url` (string, required): The search page read.
- `page` (integer, required)
- `items` (array, required): The products of the page, in the site's order.
- `query` (string, required)
- `total` (integer, required): The number of products the site states for this search.
- `filters` (array, required): The filters the site offers for this search. Pass key:value in filters.
- `has_next_page` (boolean, required)
- `sort` (string, optional)
- `currency` (string | null, optional): Currency code of the prices, for example EUR. Null when nothing is shown.
- `price_range` (object | null, optional): The lowest and highest price of the search, in euros, as the site's price filter gives them.

## FAQ

### What does "Search refurbed.de products" do?

Search refurbed.de, the German shop of refurbished tech, by free-text query, with the site's sort (popularity, price ascending or descending), a price range in euros and the filters the site offers for the search (brand, storage, screen size, colour…), whose keys and values each answer lists in filters. Returns one page of results (16 a page) in the site's order: each product's name, URL, product and offer ids, brand, category, image, price in euros and the struck-through price the tile shows with its text (for refurbished items, the price of the item new, for example "805,68 € (Neu)"), the tile's badges (for example "Bestseller") and rating. Also returns the total count the site states, has_next_page, the filters and the price range of the search. The site answers a query with no exact match with the products closest to it, so a search rarely returns nothing. A filter key the search does not offer is refused. Texts are in German.

### How do I automatically search refurbed.de products on refurbed.de?

Ask an AI agent connected to Reduck to run reduck/refurbed.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/refurbed.de/search-products

### Is there a refurbed.de API to search refurbed.de products?

You do not need one. "Search refurbed.de products" drives the real refurbed.de pages in a browser, so it works whether or not refurbed.de offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, price_max, price_min.

### What does it return?

It returns url, page, sort, items, query, total, filters, currency, price_range, has_next_page.

### Do I need to be logged in to refurbed.de?

No. It only uses pages of refurbed.de that are reachable without signing in.

### Does it change anything on refurbed.de, or only read data?

It only reads. It looks things up on refurbed.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/refurbed.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/refurbed.de/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/refurbed.de/search-products
