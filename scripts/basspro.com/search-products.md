# Search Bass Pro Shops products

Automatically search Bass Pro Shops products on basspro.com. Search basspro.com by free-text query, with the site's sort orders, its filters (brand, category, subcategory, availability and the other facets of the results page) and a price range, one page of 36, 72 or 108 results at a time. Returns the total count, whether there is a next page, and each product's URL, id, name, brand, price (the lowest price of its variants, with the highest when the card shows a range), the price before a discount when the card shows one, the offer to pay less that its card shows (CLUB card member savings, a multi-buy offer, a rebate), currency (US dollars), picture, rating and review count, category, number of colours and its flags (in store only, new). The cards name no delivery place, so ships_to is null. When the query matches a category, the site answers with that category's products, named in listing_page. An empty list means the site found no product.

- Site: basspro.com
- Address: `reduck/basspro.com/search-products`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/basspro.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/basspro.com/search-products
```

## Input

- `query` (string, required): What to search for, as typed in the site's search box.
- `page` (integer, optional)
- `sort` (string, optional): relevancy (default), @brand ascending, @title ascending, @startdate descending (new arrivals), @offerprice ascending, @offerprice descending, @bvavgrating descending (top rated), @bvreviews descending (most reviewed).
- `filters` (object, optional): Facets of the results page by field and the values to keep, as the page names them, e.g. {"brand": ["YETI"], "category": ["Hydration"], "currentoffers": ["Sale"]}. Fields: brand, category, subcategory, condition, currentoffers, classification, retailstoreinventory, and the product attributes of the search (length, power, color...).
- `per_page` (integer, optional)
- `max_price` (number | null, optional)
- `min_price` (number | null, optional)

## Output

- `items` (array, required)
- `url` (string, optional)
- `page` (integer, optional)
- `query` (string, optional)
- `currency` (string, optional)
- `listing_page` (string | null, optional)
- `has_next_page` (boolean, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search Bass Pro Shops products" do?

Search basspro.com by free-text query, with the site's sort orders, its filters (brand, category, subcategory, availability and the other facets of the results page) and a price range, one page of 36, 72 or 108 results at a time. Returns the total count, whether there is a next page, and each product's URL, id, name, brand, price (the lowest price of its variants, with the highest when the card shows a range), the price before a discount when the card shows one, the offer to pay less that its card shows (CLUB card member savings, a multi-buy offer, a rebate), currency (US dollars), picture, rating and review count, category, number of colours and its flags (in store only, new). The cards name no delivery place, so ships_to is null. When the query matches a category, the site answers with that category's products, named in listing_page. An empty list means the site found no product.

### How do I automatically search Bass Pro Shops products on basspro.com?

Ask an AI agent connected to Reduck to run reduck/basspro.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/basspro.com/search-products

### Is there a basspro.com API to search Bass Pro Shops products?

You do not need one. "Search Bass Pro Shops products" drives the real basspro.com pages in a browser, so it works whether or not basspro.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, per_page, max_price, min_price.

### What does it return?

It returns url, page, items, query, currency, listing_page, has_next_page, total_results.

### Do I need to be logged in to basspro.com?

No. It only uses pages of basspro.com that are reachable without signing in.

### Does it change anything on basspro.com, or only read data?

It only reads. It looks things up on basspro.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/basspro.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/basspro.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/basspro.com/search-products
