# Search bücher.de products

Automatically search bücher.de products on buecher.de. Search the German store bücher.de (books, eBooks, toys, calendars, stationery, films) by words, title, author or ISBN, one page of up to 24 products at a time, with the site's sort orders, filters and a price range in euros. For each product: id, link, name, authors, format, price, struck-through earlier price, availability, badges, rating, review count and picture. Also gives the result count, the page count, and the filters, product groups and sort orders the site offers for this search. A search with no result returns an empty list. For some words (lego, tolino) the site opens one of its own pages in place of results: redirected_to then gives that page and items the products it lists. Give a sort, a filter, a price range or a later page to get search results for these words too.

- Site: buecher.de
- Address: `reduck/buecher.de/search-products`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/buecher.de/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/buecher.de/search-products
```

## Input

- `query` (string, required): Words, a title, an author or an ISBN, as typed in the search box.
- `page` (integer, optional): Result page, from 1. Each page holds up to 24 products.
- `sort` (string, optional): Sort order: a value from sort_options of an earlier search (for example sfpa for the lowest price first). Leave it out for the best matches first.
- `filters` (array, optional): Filters to apply: name and value of entries from facets or categories of an earlier search.
- `max_price` (number, optional): Highest price in euros.
- `min_price` (number, optional): Lowest price in euros.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `facets` (array, required): The filters the site offers for this search.
- `categories` (array, required): The product groups the site offers for this search, each a filter to pass back.
- `page_count` (integer | null, required)
- `total_text` (string | null, required): The result count as the site writes it.
- `sort_options` (array, required)
- `has_next_page` (boolean, required)
- `redirected_to` (string | null, required): The page the site opened in place of results. Null for a normal search.
- `total_results` (integer | null, required): Number of results. Null when the site gives only a floor, such as more than 1,000.

## FAQ

### What does "Search bücher.de products" do?

Search the German store bücher.de (books, eBooks, toys, calendars, stationery, films) by words, title, author or ISBN, one page of up to 24 products at a time, with the site's sort orders, filters and a price range in euros. For each product: id, link, name, authors, format, price, struck-through earlier price, availability, badges, rating, review count and picture. Also gives the result count, the page count, and the filters, product groups and sort orders the site offers for this search. A search with no result returns an empty list. For some words (lego, tolino) the site opens one of its own pages in place of results: redirected_to then gives that page and items the products it lists. Give a sort, a filter, a price range or a later page to get search results for these words too.

### How do I automatically search bücher.de products on buecher.de?

Ask an AI agent connected to Reduck to run reduck/buecher.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/buecher.de/search-products

### Is there a buecher.de API to search bücher.de products?

You do not need one. "Search bücher.de products" drives the real buecher.de pages in a browser, so it works whether or not buecher.de offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, max_price, min_price.

### What does it return?

It returns url, page, items, query, facets, categories, page_count, total_text, sort_options, has_next_page, redirected_to, total_results.

### Do I need to be logged in to buecher.de?

No. It only uses pages of buecher.de that are reachable without signing in.

### Does it change anything on buecher.de, or only read data?

It only reads. It looks things up on buecher.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/buecher.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/buecher.de/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/buecher.de/search-products
