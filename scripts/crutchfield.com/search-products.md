# Search Crutchfield products

Automatically search Crutchfield products on crutchfield.com. Search Crutchfield.com by free-text query, one page of 20 results at a time, in one of the orders Crutchfield offers (most relevant, top sellers, new, specials, price, customer ratings), optionally narrowed by filters Crutchfield offers for the search (category, brand, rating, deals, availability, color and the product's features), whose values this script returns in filters. Pass zipCode to see delivery for a place in the United States, Puerto Rico or another US territory. For each result: Crutchfield item number, name, subtitle, variation, link, pictures, brand, price and price before a reduction (numbers and as the page writes them), savings label and the line under it, rating, review count, availability, condition (open box, scratch and dent), delivery line, shipping price and the place it ships to. Also gives the total number of results and has_next_page; pass page for the next page. Crutchfield sends some queries elsewhere instead of showing results: to a product, category or brand page (then redirect_url gives that page and items holds what it sells, empty when it lists no product), or to the results of another query (then results_for and replaced_query say so). A zip code Crutchfield does not know fails with an error that says so.

- Site: crutchfield.com
- Address: `reduck/crutchfield.com/search-products`
- Updated: 2026-12-25 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/crutchfield.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/crutchfield.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 20 results a page. has_next_page says when to stop.
- `sort` (string, optional): Order of the results, as Crutchfield's sort menu offers it.
- `filters` (array, optional): Filters to apply together, each by its value from filters of an earlier call for the same query, e.g. FFBrand|Sonos or AG_Deals|FFSavings.
- `zipCode` (string, optional): Zip code to deliver to, in the United States, Puerto Rico or another US territory, e.g. 98101 or 00907. Without it, Crutchfield picks the place from the browser's address.

## Output

- `url` (string, required): The search page read.
- `page` (integer, required): The page returned.
- `items` (array, required): The results of this page, in page order.
- `query` (string, required): The query searched.
- `filters` (array, required): The filters Crutchfield offers for this search, with their values.
- `has_next_page` (boolean, required): True when more results come after this page.
- `sort` (string, optional): The order asked.
- `total` (integer | null, optional): Number of results Crutchfield states for the search and filters. It counts each variant (color, finish), so it can be larger than the number of results listed, where one result can group several variants.
- `currency` (string, optional): USD.
- `results_for` (string | null, optional): The query Crutchfield shows results for, from its results page; differs from query when Crutchfield replaced it.
- `redirect_url` (string | null, optional): When Crutchfield sent the search to another page than its results (a product page, a category page, a brand page), that page; items then holds what that page sells, and is empty when it lists no product. Else null.
- `replaced_query` (string | null, optional): When Crutchfield showed results for another query than the one asked (a suggestion, or no result for it), the query it replaced; else null.

## FAQ

### What does "Search Crutchfield products" do?

Search Crutchfield.com by free-text query, one page of 20 results at a time, in one of the orders Crutchfield offers (most relevant, top sellers, new, specials, price, customer ratings), optionally narrowed by filters Crutchfield offers for the search (category, brand, rating, deals, availability, color and the product's features), whose values this script returns in filters. Pass zipCode to see delivery for a place in the United States, Puerto Rico or another US territory. For each result: Crutchfield item number, name, subtitle, variation, link, pictures, brand, price and price before a reduction (numbers and as the page writes them), savings label and the line under it, rating, review count, availability, condition (open box, scratch and dent), delivery line, shipping price and the place it ships to. Also gives the total number of results and has_next_page; pass page for the next page. Crutchfield sends some queries elsewhere instead of showing results: to a product, category or brand page (then redirect_url gives that page and items holds what it sells, empty when it lists no product), or to the results of another query (then results_for and replaced_query say so). A zip code Crutchfield does not know fails with an error that says so.

### How do I automatically search Crutchfield products on crutchfield.com?

Ask an AI agent connected to Reduck to run reduck/crutchfield.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/crutchfield.com/search-products

### Is there a crutchfield.com API to search Crutchfield products?

You do not need one. "Search Crutchfield products" drives the real crutchfield.com pages in a browser, so it works whether or not crutchfield.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, zipCode.

### What does it return?

It returns url, page, sort, items, query, total, filters, currency, results_for, redirect_url, has_next_page, replaced_query.

### Do I need to be logged in to crutchfield.com?

No. It only uses pages of crutchfield.com that are reachable without signing in.

### Does it change anything on crutchfield.com, or only read data?

It only reads. It looks things up on crutchfield.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/crutchfield.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/crutchfield.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/crutchfield.com/search-products
