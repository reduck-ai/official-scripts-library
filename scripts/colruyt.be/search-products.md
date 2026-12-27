# Search Colruyt Belgium products

Automatically search Colruyt Belgium products on colruyt.be. Search the Belgian supermarket Colruyt (colruyt.be) by free text, in Dutch or French, one page of 22 products at a time, with the site's sort orders and filters (category, brand, promotions, new, own brands, Nutri-Score, Green-score, allergens and diets). Each product has its id and link (Get Colruyt Belgium product takes both), name, brand, size, price in euros with its unit, the price per kilo, litre or piece, the lower price from a quantity, its promotions, picture and Nutri-Score. Promotions need Colruyt's free Xtra card. Prices are those of the store Colruyt shows to a visitor who is not signed in, which ships_to names: the site lets only a signed-in customer choose another. The site shows no delivery, no stock line and no customer rating on its results; rating is the score of a newspaper's review for the few products that have one. Also returns the total count, has_next_page, and the categories and brands of the results to filter by. A search with no match, or a page past the last one, returns an empty list.

- Site: colruyt.be
- Address: `reduck/colruyt.be/search-products`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/colruyt.be/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/colruyt.be/search-products
```

## Input

- `query` (string, required): What to search for.
- `page` (integer, optional): Result page, 22 products each.
- `sort` (string, optional): Order of the results: relevance, lowest price per item, lowest price per kilo, or best Nutri-Score first.
- `diets` (array, optional): Allergens to avoid and diets to follow: only products that meet all of them.
- `brands` (array, optional): Brands to keep, as brands of an earlier search names them.
- `category` (string, optional): Id of a category, from categories of an earlier search.
- `language` (string, optional): Language of the site: Dutch or French. Each has its own default store.
- `new_only` (boolean, optional): Only new products.
- `green_scores` (array, optional): Green-scores to keep.
- `nutri_scores` (array, optional): Nutri-Scores to keep.
- `own_brands_only` (boolean, optional): Only Colruyt's own brands.
- `promotions_only` (boolean, optional): Only products in promotion, or cheaper from a quantity (the site's Acties filter).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `brands` (array, required)
- `currency` (string, required)
- `categories` (array, required): Categories of the results, each before its own subcategories.
- `total_count` (integer, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "Search Colruyt Belgium products" do?

Search the Belgian supermarket Colruyt (colruyt.be) by free text, in Dutch or French, one page of 22 products at a time, with the site's sort orders and filters (category, brand, promotions, new, own brands, Nutri-Score, Green-score, allergens and diets). Each product has its id and link (Get Colruyt Belgium product takes both), name, brand, size, price in euros with its unit, the price per kilo, litre or piece, the lower price from a quantity, its promotions, picture and Nutri-Score. Promotions need Colruyt's free Xtra card. Prices are those of the store Colruyt shows to a visitor who is not signed in, which ships_to names: the site lets only a signed-in customer choose another. The site shows no delivery, no stock line and no customer rating on its results; rating is the score of a newspaper's review for the few products that have one. Also returns the total count, has_next_page, and the categories and brands of the results to filter by. A search with no match, or a page past the last one, returns an empty list.

### How do I automatically search Colruyt Belgium products on colruyt.be?

Ask an AI agent connected to Reduck to run reduck/colruyt.be/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/colruyt.be/search-products

### Is there a colruyt.be API to search Colruyt Belgium products?

You do not need one. "Search Colruyt Belgium products" drives the real colruyt.be pages in a browser, so it works whether or not colruyt.be offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, diets, brands, category, language, new_only, green_scores, nutri_scores, own_brands_only, promotions_only.

### What does it return?

It returns url, page, items, query, brands, currency, categories, total_count, has_next_page.

### Do I need to be logged in to colruyt.be?

No. It only uses pages of colruyt.be that are reachable without signing in.

### Does it change anything on colruyt.be, or only read data?

It only reads. It looks things up on colruyt.be and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/colruyt.be/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/colruyt.be/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/colruyt.be/search-products
