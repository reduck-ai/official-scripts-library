# Search Mango products

Automatically search Mango products on mango.com. Search a Mango shop (country and language, United States in English by default) by free text in one section of the search (women, men, kids/girls, teen/teena and the other tabs the shop shows, returned in sections), and return one page of products in the site's recommended order: product id, color id, name, link, price with its currency and price type as the shop gives them, the color shown and the other colors, the sizes of that color, the product family and the image. Also returns the number of results the search holds. Page through with page until has_next_page is false. A query the site does not match returns the site's nearest matches. The color, size and price filters and the price order of the filter panel are not offered. A country, language or section that the shop does not have fails with an error that says so.

- Site: mango.com
- Address: `reduck/mango.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/mango.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/mango.com/search-products
```

## Input

- `query` (string, required): Free-text search in the language of the shop, for example dress.
- `page` (integer, optional): Result page, 1-based. Stop when has_next_page is false.
- `country` (string, optional): Country code of the Mango shop, for example us, gb, fr, es.
- `section` (string, optional): Section of the search, as the shop's search tabs name it in their links (women, men, kids/girls, kids/baby-boys, teen/teena…; returned in sections).
- `language` (string, optional): Language of the shop, for example en, fr, es.
- `page_size` (integer, optional): Products per page.

## Output

- `page` (integer, required): Page read.
- `items` (array, required): The products of the page, in the site's order.
- `query` (string, required): The search.
- `country` (string, required): Country of the shop.
- `section` (string, required): The section searched.
- `language` (string, required): Language of the shop.
- `has_next_page` (boolean, required): True when a next page exists.
- `sections` (array, optional): The sections of this search that the shop shows as tabs, to pass as section.
- `total_results` (integer | null, optional): Number of products the search holds, as the results page lists them.

## FAQ

### What does "Search Mango products" do?

Search a Mango shop (country and language, United States in English by default) by free text in one section of the search (women, men, kids/girls, teen/teena and the other tabs the shop shows, returned in sections), and return one page of products in the site's recommended order: product id, color id, name, link, price with its currency and price type as the shop gives them, the color shown and the other colors, the sizes of that color, the product family and the image. Also returns the number of results the search holds. Page through with page until has_next_page is false. A query the site does not match returns the site's nearest matches. The color, size and price filters and the price order of the filter panel are not offered. A country, language or section that the shop does not have fails with an error that says so.

### How do I automatically search Mango products on mango.com?

Ask an AI agent connected to Reduck to run reduck/mango.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mango.com/search-products

### Is there a mango.com API to search Mango products?

You do not need one. "Search Mango products" drives the real mango.com pages in a browser, so it works whether or not mango.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, country, section, language, page_size.

### What does it return?

It returns page, items, query, country, section, language, sections, has_next_page, total_results.

### Do I need to be logged in to mango.com?

No. It only uses pages of mango.com that are reachable without signing in.

### Does it change anything on mango.com, or only read data?

It only reads. It looks things up on mango.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/mango.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mango.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/mango.com/search-products
