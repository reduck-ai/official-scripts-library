# Search Decathlon India products

Automatically search Decathlon India products on decathlon.in. Search Decathlon India (decathlon.in, prices in Indian rupees) by free-text query, with the site's own sort orders and filters, 20 results a page. Returns the total number of results, the page count and has_next_page, then for each product card its id and link (Get Decathlon India product takes either), name, brand, price, MRP and discount in INR, the offer the card shows under its price (such as "Buy 2 @ ₹2199 & Save ₹399") in coupon, badges such as clearance, rating, review count, picture, whether it is in stock and the other colours of the same model. Pass zipCode (an Indian pincode) to set the delivery place as the site's pincode picker does: ships_to names the place, Bangalore 560001 without it. A pincode the site does not know fails with an error that says so. Also returns the filters the page offers (price, gender, category, size, sport, brand and more), each value with its count, and the sort options: pass their ids back in filters and sort. The site lists only products in stock unless the inStock filter is given. A query the site sends to a category page returns that category's products, with its link in category_url. A query with no match gives an empty list.

- Site: decathlon.in
- Address: `reduck/decathlon.in/search-products`
- Updated: 2026-12-27 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decathlon.in/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decathlon.in/search-products
```

## Input

- `query` (string, required)
- `page` (integer, optional): Page of 20 results, from 1.
- `sort` (string, optional): A sort id from sort_options, such as dsi_pim_migration_price_asc.
- `filters` (object, optional): Filter id to the value ids to keep, from filters (for example {"gender_id_en": ["MEN"], "indian_size": ["8"]}). The site keeps only products in stock (inStock 1) unless inStock is given.
- `zipCode` (string, optional): An Indian pincode of 6 digits (110001), the place to deliver to. Without it, the site's default: Bangalore 560001.

## Output

- `items` (array, required)
- `page` (integer, optional)
- `query` (string, optional)
- `filters` (array, optional)
- `currency` (string, optional)
- `page_count` (integer | null, optional)
- `category_url` (string | null, optional)
- `sort_options` (array, optional)
- `has_next_page` (boolean, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search Decathlon India products" do?

Search Decathlon India (decathlon.in, prices in Indian rupees) by free-text query, with the site's own sort orders and filters, 20 results a page. Returns the total number of results, the page count and has_next_page, then for each product card its id and link (Get Decathlon India product takes either), name, brand, price, MRP and discount in INR, the offer the card shows under its price (such as "Buy 2 @ ₹2199 & Save ₹399") in coupon, badges such as clearance, rating, review count, picture, whether it is in stock and the other colours of the same model. Pass zipCode (an Indian pincode) to set the delivery place as the site's pincode picker does: ships_to names the place, Bangalore 560001 without it. A pincode the site does not know fails with an error that says so. Also returns the filters the page offers (price, gender, category, size, sport, brand and more), each value with its count, and the sort options: pass their ids back in filters and sort. The site lists only products in stock unless the inStock filter is given. A query the site sends to a category page returns that category's products, with its link in category_url. A query with no match gives an empty list.

### How do I automatically search Decathlon India products on decathlon.in?

Ask an AI agent connected to Reduck to run reduck/decathlon.in/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.in/search-products

### Is there a decathlon.in API to search Decathlon India products?

You do not need one. "Search Decathlon India products" drives the real decathlon.in pages in a browser, so it works whether or not decathlon.in offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, zipCode.

### What does it return?

It returns page, items, query, filters, currency, page_count, category_url, sort_options, has_next_page, total_results.

### Do I need to be logged in to decathlon.in?

No. It only uses pages of decathlon.in that are reachable without signing in.

### Does it change anything on decathlon.in, or only read data?

It only reads. It looks things up on decathlon.in and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decathlon.in/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.in/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decathlon.in/search-products
