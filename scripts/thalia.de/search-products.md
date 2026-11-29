# Search Thalia products

Automatically search Thalia products on thalia.de. Search the Thalia Germany store (thalia.de) by words, title, author or ISBN, one page of up to 24 products at a time, with the site's sort orders, filters (language, author, series, delivery status, product group and more, from an earlier search) and a price range in euros. For each product: Thalia product id, name, authors, format, other formats flag, link, price and struck-through earlier price in euros, category, delivery status, badges, rating, review count and image. Also gives the result count (null when the site gives only a floor such as more than 1,000), the page count, and the filters, product groups and sort orders the site offers. A query with no result returns an empty list and a zero count. A query that opens another page of the site returns no products and that page.

- Site: thalia.de
- Address: `reduck/thalia.de/search-products`
- Updated: 2026-11-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/thalia.de/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/thalia.de/search-products
```

## Input

- `query` (string, required): Words, a title, an author or an ISBN, as typed in the Thalia search box.
- `page` (integer, optional): Result page, from 1. Each page holds up to 24 products.
- `sort` (string, optional): Sort order: a value from sortOptions of an earlier search (for example sfpa for price up, sfed for newest). Leave it out for the site's best matches first.
- `filters` (array, optional): Filters to apply: name and value of entries from facets or categories of an earlier search.
- `maxPrice` (number, optional): Highest price in euros.
- `minPrice` (number, optional): Lowest price in euros.

## Output

- `url` (string, required)
- `page` (integer, required)
- `query` (string, required)
- `facets` (array, required): Filters the site offers for this search.
- `products` (array, required)
- `pageCount` (integer | null, required)
- `totalText` (string | null, required): The result count as the site writes it.
- `categories` (array, required): Product groups the site offers for this search (books, used books, eBooks and more), each a filter to pass back.
- `hasNextPage` (boolean, required)
- `sortOptions` (array, required)
- `redirectedTo` (string | null, required): The page the site opened in place of results, for a query that names a page of the site. Products are then empty.
- `totalResults` (integer | null, required): Number of results. Null when the site gives only a floor, such as more than 1,000.

## FAQ

### What does "Search Thalia products" do?

Search the Thalia Germany store (thalia.de) by words, title, author or ISBN, one page of up to 24 products at a time, with the site's sort orders, filters (language, author, series, delivery status, product group and more, from an earlier search) and a price range in euros. For each product: Thalia product id, name, authors, format, other formats flag, link, price and struck-through earlier price in euros, category, delivery status, badges, rating, review count and image. Also gives the result count (null when the site gives only a floor such as more than 1,000), the page count, and the filters, product groups and sort orders the site offers. A query with no result returns an empty list and a zero count. A query that opens another page of the site returns no products and that page.

### How do I automatically search Thalia products on thalia.de?

Ask an AI agent connected to Reduck to run reduck/thalia.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/thalia.de/search-products

### Is there a thalia.de API to search Thalia products?

You do not need one. "Search Thalia products" drives the real thalia.de pages in a browser, so it works whether or not thalia.de offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, maxPrice, minPrice.

### What does it return?

It returns url, page, query, facets, products, pageCount, totalText, categories, hasNextPage, sortOptions, redirectedTo, totalResults.

### Do I need to be logged in to thalia.de?

No. It only uses pages of thalia.de that are reachable without signing in.

### Does it change anything on thalia.de, or only read data?

It only reads. It looks things up on thalia.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/thalia.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/thalia.de/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/thalia.de/search-products
