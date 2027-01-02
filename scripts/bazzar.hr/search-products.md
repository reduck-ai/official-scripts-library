# Search Bazzar.hr products

Automatically search Bazzar.hr products on bazzar.hr. Search the Croatian marketplace Bazzar.hr by free text, with its sort order and its category filter. Returns one page of 48 results: query, page, url, currency (EUR), total_results, has_next_page, the categories the site offers for this search (each with the id the category arg takes and its count), and items (id, name, url, brand, price, list_price with their text, coupon, discount label, other badges, sizes shown on the card, rating, review_count, images). price is the price without a coupon; coupon gives the promo code and the lower price it brings. A search card shows no stock or delivery line: availability, delivery, shipping_price and condition are null there, and Get Bazzar.hr product gives what the product's page shows. The site names no delivery place: ships_to is null. A query that is a product code opens that product: items then holds that one product, with its availability and delivery. When nothing matches, items is empty.

- Site: bazzar.hr
- Address: `reduck/bazzar.hr/search-products`
- Updated: 2027-01-02 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bazzar.hr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bazzar.hr/search-products
```

## Input

- `query` (string, required): Free-text search query, as typed in the site's search box (Croatian works best, e.g. "usisavač").
- `page` (integer, optional): Result page, 48 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the site: recommended (Preporučeno, the default), price-asc (Najniža cijena), price-desc (Najviša cijena), newest (Najnovije).
- `category` (string, optional): Keep only results of one category, by the id from categories of a search with the same query (e.g. "usisavaci").

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): ISO 4217 code of every price: EUR.
- `categories` (array, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): The count of products the page states for this search. Null when it states none.

## FAQ

### What does "Search Bazzar.hr products" do?

Search the Croatian marketplace Bazzar.hr by free text, with its sort order and its category filter. Returns one page of 48 results: query, page, url, currency (EUR), total_results, has_next_page, the categories the site offers for this search (each with the id the category arg takes and its count), and items (id, name, url, brand, price, list_price with their text, coupon, discount label, other badges, sizes shown on the card, rating, review_count, images). price is the price without a coupon; coupon gives the promo code and the lower price it brings. A search card shows no stock or delivery line: availability, delivery, shipping_price and condition are null there, and Get Bazzar.hr product gives what the product's page shows. The site names no delivery place: ships_to is null. A query that is a product code opens that product: items then holds that one product, with its availability and delivery. When nothing matches, items is empty.

### How do I automatically search Bazzar.hr products on bazzar.hr?

Ask an AI agent connected to Reduck to run reduck/bazzar.hr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bazzar.hr/search-products

### Is there a bazzar.hr API to search Bazzar.hr products?

You do not need one. "Search Bazzar.hr products" drives the real bazzar.hr pages in a browser, so it works whether or not bazzar.hr offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, category.

### What does it return?

It returns url, page, items, query, currency, categories, has_next_page, total_results.

### Do I need to be logged in to bazzar.hr?

No. It only uses pages of bazzar.hr that are reachable without signing in.

### Does it change anything on bazzar.hr, or only read data?

It only reads. It looks things up on bazzar.hr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bazzar.hr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bazzar.hr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bazzar.hr/search-products
