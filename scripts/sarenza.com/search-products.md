# Search Sarenza products

Automatically search Sarenza products on sarenza.com. Search the products of Sarenza France (www.sarenza.com, EUR) by free text, with the site's sort and filters, 96 products a page. Each item has its id, name, brand, colour, link, picture, price and price before the discount, the discount label (for example -30%), the lowest price of the last 30 days, the sizes in stock and the sellers (Sarenza or partner shops). filters gives every filter the site offers for this search (brand, colour, gender, size, category, promotion, seller, price range...), each value with its count and the refinement string to pass back in refinements. Values of one filter are alternatives; different filters all apply. Pass next_cursor back as cursor for the next page; it is null on the last page. A search with no match returns an empty items list.

- Site: sarenza.com
- Address: `reduck/sarenza.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sarenza.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sarenza.com/search-products
```

## Input

- `query` (string, required): Free-text search, for example basket blanche or bottines cuir.
- `sort` (string, optional): popularity (the site's default), price-low-to-high, price-high-to-low or novelty.
- `limit` (integer, optional): Maximum number of products to return from the page (the site shows 96 a page).
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.
- `price_max` (number, optional): Highest price, in EUR.
- `price_min` (number, optional): Lowest price, in EUR.
- `refinements` (array, optional): Filters, each as key=value, copied from the refinement of a value in filters, for example SARENZA_colour=Blanc, brand=Veja or SARENZA_gender=Homme.

## Output

- `url` (string, required): The search page read.
- `items` (array, required): The products of the page, in the order of the site.
- `query` (string, required)
- `total` (integer, required): Products that match, all pages together.
- `filters` (array, required): The filters the site offers for this search.
- `next_cursor` (integer | null, required): Pass it as cursor for the next page. Null on the last page.
- `sort` (string, optional)
- `currency` (string, optional): EUR.
- `page_count` (integer, optional)

## FAQ

### What does "Search Sarenza products" do?

Search the products of Sarenza France (www.sarenza.com, EUR) by free text, with the site's sort and filters, 96 products a page. Each item has its id, name, brand, colour, link, picture, price and price before the discount, the discount label (for example -30%), the lowest price of the last 30 days, the sizes in stock and the sellers (Sarenza or partner shops). filters gives every filter the site offers for this search (brand, colour, gender, size, category, promotion, seller, price range...), each value with its count and the refinement string to pass back in refinements. Values of one filter are alternatives; different filters all apply. Pass next_cursor back as cursor for the next page; it is null on the last page. A search with no match returns an empty items list.

### How do I automatically search Sarenza products on sarenza.com?

Ask an AI agent connected to Reduck to run reduck/sarenza.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sarenza.com/search-products

### Is there a sarenza.com API to search Sarenza products?

You do not need one. "Search Sarenza products" drives the real sarenza.com pages in a browser, so it works whether or not sarenza.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: sort, limit, cursor, price_max, price_min, refinements.

### What does it return?

It returns url, sort, items, query, total, filters, currency, page_count, next_cursor.

### Do I need to be logged in to sarenza.com?

No. It only uses pages of sarenza.com that are reachable without signing in.

### Does it change anything on sarenza.com, or only read data?

It only reads. It looks things up on sarenza.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sarenza.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sarenza.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sarenza.com/search-products
