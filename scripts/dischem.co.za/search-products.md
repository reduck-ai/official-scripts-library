# Search Dis-Chem products

Automatically search Dis-Chem products on dischem.co.za. Search Dis-Chem (dischem.co.za), the South African pharmacy, health and beauty retailer, by free-text query, with the site's own sort orders and filters (price range, brand, size). Returns one page of up to 40 results: total_results, has_next_page, the filters the site offers for this search, and items (id, sku, url, name, price in rand, list_price, price_note, images, availability). price is the price the result shows. On a reduced product it is often the price for members of the site's Better Rewards programme, and a visitor who is not a member then pays list_price in the cart: price_note gives the words the result shows about it. availability is filled only when the result shows a line such as "This product is currently unavailable" or "In store only"; delivery is null because a result shows it as a picture only, and Get Dis-Chem product gives it. When has_options is true, price is the lowest one of its options. A search with no match returns an empty list, and so does a page past the last one. The site stops counting at 2000 results, and shows no ratings.

- Site: dischem.co.za
- Address: `reduck/dischem.co.za/search-products`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dischem.co.za/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dischem.co.za/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the site. It sorts a reduced product by its list_price.
- `limit` (integer, optional): Results per page, as the site offers them. Keep the same one from page to page.
- `filters` (array, optional): Filters as name:value, from filters of an earlier search, for example product_brand:2736. price takes any range in rand, for example price:50-200, and the site compares it with the list_price of a reduced product. Two values of one name widen the search, two names narrow it.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "Search Dis-Chem products" do?

Search Dis-Chem (dischem.co.za), the South African pharmacy, health and beauty retailer, by free-text query, with the site's own sort orders and filters (price range, brand, size). Returns one page of up to 40 results: total_results, has_next_page, the filters the site offers for this search, and items (id, sku, url, name, price in rand, list_price, price_note, images, availability). price is the price the result shows. On a reduced product it is often the price for members of the site's Better Rewards programme, and a visitor who is not a member then pays list_price in the cart: price_note gives the words the result shows about it. availability is filled only when the result shows a line such as "This product is currently unavailable" or "In store only"; delivery is null because a result shows it as a picture only, and Get Dis-Chem product gives it. When has_options is true, price is the lowest one of its options. A search with no match returns an empty list, and so does a page past the last one. The site stops counting at 2000 results, and shows no ratings.

### How do I automatically search Dis-Chem products on dischem.co.za?

Ask an AI agent connected to Reduck to run reduck/dischem.co.za/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dischem.co.za/search-products

### Is there a dischem.co.za API to search Dis-Chem products?

You do not need one. "Search Dis-Chem products" drives the real dischem.co.za pages in a browser, so it works whether or not dischem.co.za offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters.

### What does it return?

It returns url, page, items, query, filters, currency, has_next_page, total_results.

### Do I need to be logged in to dischem.co.za?

No. It only uses pages of dischem.co.za that are reachable without signing in.

### Does it change anything on dischem.co.za, or only read data?

It only reads. It looks things up on dischem.co.za and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dischem.co.za/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dischem.co.za/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dischem.co.za/search-products
