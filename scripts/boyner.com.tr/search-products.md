# Search Boyner products

Automatically search Boyner products on boyner.com.tr. Search products on boyner.com.tr (Turkey), 24 per page: each product's id, link, name, brand, price to pay and price before the discount in Turkish lira, the discount and campaign labels, badges, pictures, rating, review count, free delivery and seller. Optional: a sort the site offers, a price range, filters as key=value taken from the filters of an earlier call (gender, product type, size, colour, rating), and a page number. Returns the total count, the page count, and the filters and sorts the site offers for this search. A search with no match returns an empty list.

- Site: boyner.com.tr
- Address: `reduck/boyner.com.tr/search-products`
- Updated: 2026-12-25 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/boyner.com.tr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/boyner.com.tr/search-products
```

## Input

- `query` (string, required): The words to search for, as typed in Boyner's search box.
- `page` (integer, optional)
- `sort` (string, optional): A sort by its name from sort_options: onerilen (recommended, the default), fiyatArtan, fiyatAzalan, indirimEndusuk, cokSatanlar, favoriSayisi, enYeniler, puan, yorumSayisi.
- `filters` (array, optional): Filters as key=value, by their id from filters of an earlier call, e.g. cinsiyet=erkek, renk=siyah, beden=42, urunPuani=4.
- `maxPrice` (number, optional)
- `minPrice` (number, optional)

## Output

- `page` (integer, required)
- `items` (array, required)
- `total_pages` (integer, required)
- `total_results` (integer, required)
- `url` (string, optional)
- `query` (string, optional)
- `filters` (array, optional)
- `currency` (string, optional)
- `search_type` (string | null, optional): Zero when the site found no match.
- `sort_options` (array, optional)

## FAQ

### What does "Search Boyner products" do?

Search products on boyner.com.tr (Turkey), 24 per page: each product's id, link, name, brand, price to pay and price before the discount in Turkish lira, the discount and campaign labels, badges, pictures, rating, review count, free delivery and seller. Optional: a sort the site offers, a price range, filters as key=value taken from the filters of an earlier call (gender, product type, size, colour, rating), and a page number. Returns the total count, the page count, and the filters and sorts the site offers for this search. A search with no match returns an empty list.

### How do I automatically search Boyner products on boyner.com.tr?

Ask an AI agent connected to Reduck to run reduck/boyner.com.tr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boyner.com.tr/search-products

### Is there a boyner.com.tr API to search Boyner products?

You do not need one. "Search Boyner products" drives the real boyner.com.tr pages in a browser, so it works whether or not boyner.com.tr offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, maxPrice, minPrice.

### What does it return?

It returns url, page, items, query, filters, currency, search_type, total_pages, sort_options, total_results.

### Do I need to be logged in to boyner.com.tr?

No. It only uses pages of boyner.com.tr that are reachable without signing in.

### Does it change anything on boyner.com.tr, or only read data?

It only reads. It looks things up on boyner.com.tr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/boyner.com.tr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boyner.com.tr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/boyner.com.tr/search-products
