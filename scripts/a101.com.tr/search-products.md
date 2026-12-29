# Search A101 products

Automatically search A101 products on a101.com.tr. Search A101 (a101.com.tr), the Turkish discount supermarket, by free text, in its three online storefronts: Kapıda (groceries delivered from a store), Ekstra (electronics, home, clothing, shipped) and Pati (pets). Returns one page of results, storefront by storefront: each product's id, storefront, link, name, brand, category, price and price before the discount in Turkish lira, coupon, discount label, pictures, badges, sizes and whether delivery is free. coupon is a lower price that Kapıda gives on a condition, in its words: a minimum basket ("₺149,50 10 TL Sepette") or a quantity ("₺108,00 20 tanesi"); price is the one without it. storefront keeps one storefront only. sort, minPrice and maxPrice apply to Ekstra and Pati: Kapıda offers none of them, so its products are left out then. Set include_filters to get the values that filters takes for this search. limit is the number of products per storefront. total_results is the shop's own count: it can list fewer products than it counts. A search with no match returns an empty list. Kapıda prices are those of the store the site shows a visitor with no address, as choosing an address needs an account; ships_to is null. Pass url or id to Get A101 product for the stock and delivery lines.

- Site: a101.com.tr
- Address: `reduck/a101.com.tr/search-products`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/a101.com.tr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/a101.com.tr/search-products
```

## Input

- `query` (string, required): The words to search for, as typed in A101's search box.
- `page` (integer, optional)
- `sort` (string, optional): The site's sorts: onerilenler (recommended), fiyat_artan (price, low to high), fiyat_azalan (price, high to low), en_yeni_gelenler (newest), indirimli_urunler (largest discount first), cok_satanlar (best sellers). Ekstra and Pati only.
- `limit` (integer, optional)
- `filters` (array, optional): Filters as key=value, taken from filters of an earlier call with include_filters, e.g. b=Philips (brand), c1=Elektronik (main category). Several values of one key widen the search, several keys narrow it.
- `maxPrice` (number, optional): Ekstra and Pati only.
- `minPrice` (number, optional): Ekstra and Pati only.
- `storefront` (string, optional): Search one storefront only: kapida (groceries), ekstra (electronics, home, clothing) or pati (pets). Omit for all three.
- `include_filters` (boolean, optional): Also return the filters the site offers for this search.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `storefronts` (array, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `filters` (array | null, optional)

## FAQ

### What does "Search A101 products" do?

Search A101 (a101.com.tr), the Turkish discount supermarket, by free text, in its three online storefronts: Kapıda (groceries delivered from a store), Ekstra (electronics, home, clothing, shipped) and Pati (pets). Returns one page of results, storefront by storefront: each product's id, storefront, link, name, brand, category, price and price before the discount in Turkish lira, coupon, discount label, pictures, badges, sizes and whether delivery is free. coupon is a lower price that Kapıda gives on a condition, in its words: a minimum basket ("₺149,50 10 TL Sepette") or a quantity ("₺108,00 20 tanesi"); price is the one without it. storefront keeps one storefront only. sort, minPrice and maxPrice apply to Ekstra and Pati: Kapıda offers none of them, so its products are left out then. Set include_filters to get the values that filters takes for this search. limit is the number of products per storefront. total_results is the shop's own count: it can list fewer products than it counts. A search with no match returns an empty list. Kapıda prices are those of the store the site shows a visitor with no address, as choosing an address needs an account; ships_to is null. Pass url or id to Get A101 product for the stock and delivery lines.

### How do I automatically search A101 products on a101.com.tr?

Ask an AI agent connected to Reduck to run reduck/a101.com.tr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/a101.com.tr/search-products

### Is there a a101.com.tr API to search A101 products?

You do not need one. "Search A101 products" drives the real a101.com.tr pages in a browser, so it works whether or not a101.com.tr offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters, maxPrice, minPrice, storefront, include_filters.

### What does it return?

It returns url, page, items, query, filters, storefronts, has_next_page, total_results.

### Do I need to be logged in to a101.com.tr?

No. It only uses pages of a101.com.tr that are reachable without signing in.

### Does it change anything on a101.com.tr, or only read data?

It only reads. It looks things up on a101.com.tr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/a101.com.tr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/a101.com.tr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/a101.com.tr/search-products
