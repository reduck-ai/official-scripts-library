# Search boohoo products

Automatically search boohoo products on boohoo.com. Search boohoo.com by free text, one page of up to 80 products at a time, in the site's sort order (relevance, best sellers, newest, price up or down), with the site's filters (category, style, size, colour, body fit, brand and more, from facets of an earlier search) and a price range. For each product: id, name, brand, link, price, price before a reduction, discount, promo code offer, picture, colours, sizes in stock and badges. Also gives the number of results and the filters the site offers for the search. A search card shows no rating, stock line or delivery: Get boohoo product gives the delivery. Some words (sale) open a category page of the site, whose products are returned; others (gift card) open a page with no product list, and give no item: redirected_to says which page. No match gives an empty list. country picks the store of that country, with its own prices and currency.

- Site: boohoo.com
- Address: `reduck/boohoo.com/search-products`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/boohoo.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/boohoo.com/search-products
```

## Input

- `query` (string, required): Words to search for, as typed in the boohoo search box.
- `page` (integer, optional): Result page, from 1. Each page holds up to 80 products.
- `sort` (string, optional): Sort order of the site.
- `country` (string, optional): Country to shop in and ship to, as a two-letter code (US, IE, FR, DE), as the site's country picker sets it: the store, prices and currency of that country. Countries with no store of their own get the Rest of World store, in euros. Without it, the UK store.
- `filters` (array, optional): Filters to apply, each the filter value of a facet of an earlier search (for example colourFacets:Black or sizes:10). Values of one facet match any of them.
- `maxPrice` (number, optional): Highest price, in the currency of the store.
- `minPrice` (number, optional): Lowest price, in the currency of the store.

## Output

- `url` (string, required): The page that was read.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `facets` (array, required): The filters the site offers for this search.
- `currency` (string | null, required)
- `has_next_page` (boolean, required)
- `redirected_to` (string | null, required): The page the site opened in place of results, for a query that names one of its pages.
- `total_results` (integer | null, required): Null past the last page, where the site gives no count, and on a page with no product list.
- `title` (string | null, optional): The heading of the page.
- `ships_to` (string | null, optional)

## FAQ

### What does "Search boohoo products" do?

Search boohoo.com by free text, one page of up to 80 products at a time, in the site's sort order (relevance, best sellers, newest, price up or down), with the site's filters (category, style, size, colour, body fit, brand and more, from facets of an earlier search) and a price range. For each product: id, name, brand, link, price, price before a reduction, discount, promo code offer, picture, colours, sizes in stock and badges. Also gives the number of results and the filters the site offers for the search. A search card shows no rating, stock line or delivery: Get boohoo product gives the delivery. Some words (sale) open a category page of the site, whose products are returned; others (gift card) open a page with no product list, and give no item: redirected_to says which page. No match gives an empty list. country picks the store of that country, with its own prices and currency.

### How do I automatically search boohoo products on boohoo.com?

Ask an AI agent connected to Reduck to run reduck/boohoo.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boohoo.com/search-products

### Is there a boohoo.com API to search boohoo products?

You do not need one. "Search boohoo products" drives the real boohoo.com pages in a browser, so it works whether or not boohoo.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, country, filters, maxPrice, minPrice.

### What does it return?

It returns url, page, items, query, title, facets, currency, ships_to, has_next_page, redirected_to, total_results.

### Do I need to be logged in to boohoo.com?

No. It only uses pages of boohoo.com that are reachable without signing in.

### Does it change anything on boohoo.com, or only read data?

It only reads. It looks things up on boohoo.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/boohoo.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boohoo.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/boohoo.com/search-products
