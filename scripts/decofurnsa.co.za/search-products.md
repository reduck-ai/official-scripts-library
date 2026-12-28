# Search Decofurn furniture

Automatically search Decofurn furniture on decofurnsa.co.za. Search Decofurn (decofurnsa.co.za), the South African furniture and decor store, by free text, with the site's own sort orders, price range and filters. Returns one page of results: total_results, has_next_page, the filters the search offers, and items with id, url (for get-product), name, price in rand, list_price before the reduction, discount label, pictures, rating, review count, options such as colour, and whether the product is in stock online. When the options of a product have different prices, price is the lowest one, which the site writes "from", and price_is_from is true. The result cards show no stock or delivery line, so availability and delivery are null: get-product gives them. The site delivers in South Africa only and lets a visitor choose no delivery place, so the script takes no postcode or country. The site shows close matches when nothing matches exactly; an empty list means it found nothing.

- Site: decofurnsa.co.za
- Address: `reduck/decofurnsa.co.za/search-products`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decofurnsa.co.za/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decofurnsa.co.za/search-products
```

## Input

- `query` (string, required)
- `page` (integer, optional)
- `sort` (string, optional): created-descending is newest first.
- `limit` (integer, optional): The site shows 30 a page. Keep the same limit from one page to the next.
- `filters` (array, optional): Ids of filter values, from the filters of an earlier call for the same search, such as pf_pt_product_type:Couches. Values of one filter are alternatives.
- `price_max` (number, optional): In rand.
- `price_min` (number, optional): In rand.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `url` (string, optional)
- `filters` (array, optional)
- `currency` (string, optional)
- `has_next_page` (boolean, optional)
- `total_results` (integer, optional)

## FAQ

### What does "Search Decofurn furniture" do?

Search Decofurn (decofurnsa.co.za), the South African furniture and decor store, by free text, with the site's own sort orders, price range and filters. Returns one page of results: total_results, has_next_page, the filters the search offers, and items with id, url (for get-product), name, price in rand, list_price before the reduction, discount label, pictures, rating, review count, options such as colour, and whether the product is in stock online. When the options of a product have different prices, price is the lowest one, which the site writes "from", and price_is_from is true. The result cards show no stock or delivery line, so availability and delivery are null: get-product gives them. The site delivers in South Africa only and lets a visitor choose no delivery place, so the script takes no postcode or country. The site shows close matches when nothing matches exactly; an empty list means it found nothing.

### How do I automatically search Decofurn furniture on decofurnsa.co.za?

Ask an AI agent connected to Reduck to run reduck/decofurnsa.co.za/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decofurnsa.co.za/search-products

### Is there a decofurnsa.co.za API to search Decofurn furniture?

You do not need one. "Search Decofurn furniture" drives the real decofurnsa.co.za pages in a browser, so it works whether or not decofurnsa.co.za offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters, price_max, price_min.

### What does it return?

It returns url, page, items, query, filters, currency, has_next_page, total_results.

### Do I need to be logged in to decofurnsa.co.za?

No. It only uses pages of decofurnsa.co.za that are reachable without signing in.

### Does it change anything on decofurnsa.co.za, or only read data?

It only reads. It looks things up on decofurnsa.co.za and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decofurnsa.co.za/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decofurnsa.co.za/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decofurnsa.co.za/search-products
