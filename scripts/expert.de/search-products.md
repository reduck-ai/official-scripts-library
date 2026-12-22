# Search expert.de products

Automatically search expert.de products on expert.de. Search the products of expert.de, the German electronics shop, by words, one page of 50 at a time. expert.de sends a category word or a brand to its category or brand page: the script lists the page the site opens. Returns each product's name, article id, webcode, brand, category, URL, pictures, online price in EUR, shipping price, stock line and delivery line as the card shows them, its stars and rating count, and Aussteller for a display item; the number of results and pages; and the filters the site offers for the search with the number of products for each value. It does not apply filters or a sort.

- Site: expert.de
- Address: `reduck/expert.de/search-products`
- Updated: 2026-12-19 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/expert.de/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/expert.de/search-products
```

## Input

- `query` (string, required): The search words. expert.de sends a category word (Waschmaschine) or a brand to its category or brand page, and lists that page.
- `page` (integer, optional): The page of results, 50 per page.

## Output

- `page` (integer, required): The page of results returned.
- `items` (array, required): The products of the page, in the order of the site.
- `query` (string, required): The search words asked.
- `filters` (array, required): The filters the site offers for this search (its facets), with the number of products for each value.
- `url` (string, optional): The page of expert.de the search opened (a search, category or brand page).
- `currency` (string, optional): The currency of the prices (EUR).
- `total_pages` (integer | null, optional): The number of pages of 50.
- `has_next_page` (boolean, optional)
- `total_results` (integer | null, optional): The number of products the site found.

## FAQ

### What does "Search expert.de products" do?

Search the products of expert.de, the German electronics shop, by words, one page of 50 at a time. expert.de sends a category word or a brand to its category or brand page: the script lists the page the site opens. Returns each product's name, article id, webcode, brand, category, URL, pictures, online price in EUR, shipping price, stock line and delivery line as the card shows them, its stars and rating count, and Aussteller for a display item; the number of results and pages; and the filters the site offers for the search with the number of products for each value. It does not apply filters or a sort.

### How do I automatically search expert.de products on expert.de?

Ask an AI agent connected to Reduck to run reduck/expert.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/expert.de/search-products

### Is there a expert.de API to search expert.de products?

You do not need one. "Search expert.de products" drives the real expert.de pages in a browser, so it works whether or not expert.de offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns url, page, items, query, filters, currency, total_pages, has_next_page, total_results.

### Do I need to be logged in to expert.de?

No. It only uses pages of expert.de that are reachable without signing in.

### Does it change anything on expert.de, or only read data?

It only reads. It looks things up on expert.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/expert.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/expert.de/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/expert.de/search-products
