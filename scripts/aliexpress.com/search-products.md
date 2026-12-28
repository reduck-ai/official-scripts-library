# Search AliExpress products

Automatically search AliExpress products on aliexpress.com. Search AliExpress products and get prices, discounts, ratings and sales counts.

- Site: aliexpress.com
- Address: `reduck/aliexpress.com/search-products`
- Updated: 2026-12-27 (v12)
- Author: Reduck AI (reduck)

## About

Use it to find and compare products on AliExpress. You get one page of about 60 products, with price, original price, discount, rating, sales text, image and a sponsored flag. When nothing matches, AliExpress shows unrelated top sellers, and the answer tells you so. Prices are in the currency AliExpress picks for the browser. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aliexpress.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aliexpress.com/search-products
```

## Input

- `query` (string, required): Free-text search, e.g. "usb cable". For a category page, the name of the category, e.g. "Electronics" with category_tab "electronics".
- `page` (integer, optional): Results page, from 1. AliExpress shows at most 60 pages.
- `brand` (string, optional): AliExpress's "Brand" filter: the id of a brand option, as brand_options gives it, e.g. "2250-4203173" (ONEPLUS). AliExpress passes it as attr in the URL. The brands the filter offers depend on the query and the category: read brand_options of a search without brand first. A brand the filter does not offer for this search is refused, with the list of the brands it offers.
- `country` (string, optional): AliExpress's "Ship to" choice: the two-letter code of the shopper's country, e.g. "FR". The results are then those of that country's store, with its language, currency, prices and delivery. Without it, AliExpress picks the store of the browser's IP address. For a country that AliExpress has no store for, it shows its global store, in English.
- `ships_from` (string, optional): AliExpress's "Ships from" filter: the code of the country or region the products ship from, as the filter gives it in ships_from_options, e.g. "DE" (Germany), "EU" (European Union), "PL", "ES", "FR", "CN". AliExpress passes it as shpf_co in the URL. A code the filter does not offer for this search is refused, with the list of the codes it offers.
- `category_tab` (string, optional): A top category of AliExpress's category bar. The results are then only products of that category, ranked as on AliExpress's category page (https://www.aliexpress.com/w/wholesale-Electronics.html?categoryTab=electronics&isFromCategory=y is query "Electronics" with category_tab "electronics"). It combines with any query, e.g. "headphones" in electronics. Omit it for a search of the whole site.

## Output

- `url` (string, required)
- `page` (integer, required)
- `brand` (string | null, required): The brand option id of the results, as passed. Null when no brand was passed.
- `items` (array, required)
- `query` (string, required)
- `ships_from` (string | null, required): The Ships from code of the results, as passed. Null when none was passed.
- `result_type` (string | null, required): AliExpress's own result type: normal_result, few_result (few or no matches: AliExpress fills the page with other top-selling products) or zero_result.
- `category_tab` (string | null, required): The category tab of the results, as passed. Null for a search of the whole site.
- `brand_options` (array, required): The options of AliExpress's "Brand" filter for this search, in page order: the values brand takes. They depend on the query and the category. When a brand is passed, the page lists only that brand. Empty when the page shows no brand filter.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)
- `ships_from_options` (array, required): The options of AliExpress's "Ships from" filter for this search, in page order: the values ships_from takes. Empty when the page shows no such filter.
- `country` (string | null, optional): The Ship to country that AliExpress holds for these results, as a two-letter code: the one passed, else the one AliExpress picked for the browser. Null when the page gives none.
- `currency` (string | null, optional)

## FAQ

### What does "Search AliExpress products" do?

Search AliExpress by free-text query, one page of about 60 results at a time, on the whole site or in one top category (category_tab: the products of AliExpress's category page, e.g. Electronics). Two of AliExpress's own filters narrow the results: ships_from (the "Ships from" filter, e.g. DE for products that ship from a German warehouse) and brand (the "Brand" filter, an option id such as 2250-4203173 for ONEPLUS). Each search returns the options of both filters that the page offers, with the value to pass: ships_from_options (code and label) and brand_options (id, name and logo). The brand options depend on the query and the category, so read them from a search without brand first. A value the page does not offer is refused, with the list of the values it offers. Returns the total result count, the result type AliExpress gives (normal_result, few_result or zero_result), has_next_page, then for each product its id, name, link, price with currency, coupon (what the card says to do to pay less: pay with coins, buy several, take a coupon), the struck-through original price, the 30-day lowest price line that EU pages show, discount, rating and its review count, sold-count text, image, the badges of the card (Choice, SuperDeals, Brand+, Sale, Fast & Free, with their picture), its other selling points, its delivery date and free-delivery lines and whether it is sponsored. In the EU a card shows no struck-through price: original_price is then null and lowest_price_30d is filled. Search cards show no condition: this field is always null. When nothing matches, AliExpress shows unrelated top-selling products with result_type few_result; a page past the last one gives an empty list. Pass country (the shopper's two-letter code, for example FR) to read that country's store, in its language and currency. Without it, AliExpress picks the store of the browser's IP address (German and EUR from Germany). Pass an id or link to Get AliExpress product or Add AliExpress product to cart.

### How do I automatically search AliExpress products on aliexpress.com?

Ask an AI agent connected to Reduck to run reduck/aliexpress.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aliexpress.com/search-products

### Is there a aliexpress.com API to search AliExpress products?

You do not need one. "Search AliExpress products" drives the real aliexpress.com pages in a browser, so it works whether or not aliexpress.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, brand, country, ships_from, category_tab.

### What does it return?

It returns url, page, brand, items, query, country, currency, ships_from, result_type, category_tab, brand_options, has_next_page, total_results, ships_from_options.

### Do I need to be logged in to aliexpress.com?

No. It only uses pages of aliexpress.com that are reachable without signing in.

### Does it change anything on aliexpress.com, or only read data?

It only reads. It looks things up on aliexpress.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aliexpress.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aliexpress.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aliexpress.com/search-products
