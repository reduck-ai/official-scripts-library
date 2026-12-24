# Search El Palacio de Hierro products

Automatically search El Palacio de Hierro products on elpalaciodehierro.com. Search elpalaciodehierro.com (Mexico) by free text, one page of results (about 52 products) at a time, with the site's sort by price and its filters (category, brand, gender, price range, discount range, product type and the others the page lists). Each result has its id, name, brand, URL, price and price before a discount in Mexican pesos, the promotion label of its card and its picture. Returns the total count of results, the number of pages, and every filter the page offers for this search with the value to pass back in refinements. The site answers every query with its closest products: a query that matches nothing still returns products. A search that the site answers with a single product page returns that product.

- Site: elpalaciodehierro.com
- Address: `reduck/elpalaciodehierro.com/search-products`
- Updated: 2026-12-23 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/elpalaciodehierro.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/elpalaciodehierro.com/search-products
```

## Input

- `query` (string, required): Free-text search query, in Spanish as shoppers type it ("perfume", "tenis nike").
- `page` (integer, optional): Result page. pages says how many there are.
- `sort` (string, optional): Sort by price, highest or lowest first. Omit for the site's relevance order.
- `refinements` (array, optional): Filters as name:value, taken from filters of an earlier call for the same query, e.g. "brandName:Dior", "gender:Mujer", "price:\"1000\"-\"2000\"", "discountPercentage:\"20\"-\"30\"" or "group_id:104003" (a category). One value per filter name: a value that holds several options joins them with |, as the page gives it.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `pages` (integer | null, required): The last page the pager offers. Null when the results fit on one page.
- `query` (string, required)
- `total` (integer | null, required): The count of results the page shows. Null when it shows none.
- `filters` (array, required): Every option of the page's filter column for this search.
- `currency` (string, required): MXN: the store shows its prices in Mexican pesos.
- `has_next_page` (boolean, required)

## FAQ

### What does "Search El Palacio de Hierro products" do?

Search elpalaciodehierro.com (Mexico) by free text, one page of results (about 52 products) at a time, with the site's sort by price and its filters (category, brand, gender, price range, discount range, product type and the others the page lists). Each result has its id, name, brand, URL, price and price before a discount in Mexican pesos, the promotion label of its card and its picture. Returns the total count of results, the number of pages, and every filter the page offers for this search with the value to pass back in refinements. The site answers every query with its closest products: a query that matches nothing still returns products. A search that the site answers with a single product page returns that product.

### How do I automatically search El Palacio de Hierro products on elpalaciodehierro.com?

Ask an AI agent connected to Reduck to run reduck/elpalaciodehierro.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/elpalaciodehierro.com/search-products

### Is there a elpalaciodehierro.com API to search El Palacio de Hierro products?

You do not need one. "Search El Palacio de Hierro products" drives the real elpalaciodehierro.com pages in a browser, so it works whether or not elpalaciodehierro.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, refinements.

### What does it return?

It returns url, page, items, pages, query, total, filters, currency, has_next_page.

### Do I need to be logged in to elpalaciodehierro.com?

No. It only uses pages of elpalaciodehierro.com that are reachable without signing in.

### Does it change anything on elpalaciodehierro.com, or only read data?

It only reads. It looks things up on elpalaciodehierro.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/elpalaciodehierro.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/elpalaciodehierro.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/elpalaciodehierro.com/search-products
