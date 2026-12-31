# Search Abt products

Automatically search Abt products on abt.com. Search Abt (abt.com) by free-text query, with the site's sort orders and the filters of its left column (availability, brand, category, color, customer rating, price range and the other groups a search offers), 20 results per page, for a US ZIP code if given. Returns the query, page, url, total_results, has_next_page, the filters the search offers with their counts and which are selected, and items: product id, URL, name, brand, Abt model, pictures, price and the price before a deal with its label (for example "Comp. Value"), deal labels, availability, condition, delivery line, delivery price and place, rating, review count and category path. A search with no match returns an empty list; a page past the last one returns an empty list with has_next_page false. When Abt opens a product page directly (a search by exact model number), items holds that product and product_page its id and URL. When Abt answers with one of its category pages ("tv" opens All TVs), items holds the products of that category and category_page names it; such a search takes no sort and no filter, and is refused with them. A filter the search does not offer is refused, not ignored, and so is an unknown ZIP code.

- Site: abt.com
- Address: `reduck/abt.com/search-products`
- Updated: 2026-12-30 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/abt.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/abt.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 20 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: best-match (the default), best-selling, price (low to high), -price (high to low), customer-rating, new-arrivals, brand (A-Z), -brand (Z-A).
- `filters` (array, optional): Filters as key:value, taken from the filters of an earlier call for the same query, for example "Brand:LG", "Price:$500 - $750", "Customer Rating:4", "Availability:In Stock". Values of one key are alternatives; different keys all apply.
- `zipCode` (string, optional): US ZIP code to deliver to, for example 10001: the prices and the delivery are then for that place. Without it, Abt picks a place from the browser's address. ships_to says which one.

## Output

- `url` (string, required): The page read.
- `page` (integer, required)
- `items` (array, required): The results in page order.
- `query` (string, required)
- `filters` (array, required): The filters the search offers, by key, with each option's value (to pass back as key:value), label, count and whether it is selected.
- `currency` (string, required): USD: every price is in US dollars.
- `has_next_page` (boolean, required): True when the site offers a next page.
- `product_page` (object | null, optional): Set when Abt opened one product's page instead of a result list (a search by exact model number): items then holds that product.
- `category_page` (object | null, optional): Set when Abt answered the search with one of its category pages ("tv" opens All TVs): items are then the products of that category.
- `total_results` (integer | null, optional): The number of products the page says the search has.

## FAQ

### What does "Search Abt products" do?

Search Abt (abt.com) by free-text query, with the site's sort orders and the filters of its left column (availability, brand, category, color, customer rating, price range and the other groups a search offers), 20 results per page, for a US ZIP code if given. Returns the query, page, url, total_results, has_next_page, the filters the search offers with their counts and which are selected, and items: product id, URL, name, brand, Abt model, pictures, price and the price before a deal with its label (for example "Comp. Value"), deal labels, availability, condition, delivery line, delivery price and place, rating, review count and category path. A search with no match returns an empty list; a page past the last one returns an empty list with has_next_page false. When Abt opens a product page directly (a search by exact model number), items holds that product and product_page its id and URL. When Abt answers with one of its category pages ("tv" opens All TVs), items holds the products of that category and category_page names it; such a search takes no sort and no filter, and is refused with them. A filter the search does not offer is refused, not ignored, and so is an unknown ZIP code.

### How do I automatically search Abt products on abt.com?

Ask an AI agent connected to Reduck to run reduck/abt.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/abt.com/search-products

### Is there a abt.com API to search Abt products?

You do not need one. "Search Abt products" drives the real abt.com pages in a browser, so it works whether or not abt.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, zipCode.

### What does it return?

It returns url, page, items, query, filters, currency, product_page, category_page, has_next_page, total_results.

### Do I need to be logged in to abt.com?

No. It only uses pages of abt.com that are reachable without signing in.

### Does it change anything on abt.com, or only read data?

It only reads. It looks things up on abt.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/abt.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/abt.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/abt.com/search-products
