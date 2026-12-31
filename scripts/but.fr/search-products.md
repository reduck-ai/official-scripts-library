# Search BUT.fr products

Automatically search BUT.fr products on but.fr. Search BUT.fr for furniture, mattresses, appliances and more, and get 40 products per page with prices in euros.

- Site: but.fr
- Address: `reduck/but.fr/search-products`
- Updated: 2026-12-28 (v12)
- Author: Reduck AI (reduck)

## About

Use it to compare prices and discounts on BUT.fr. For each product you get the title, brand, price, old price, discount, rating, seller and link. A very generic query that BUT.fr treats as a category is refused, so use a more specific query. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/but.fr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/but.fr/search-products
```

## Input

- `query` (string, required): Free-text search, for example table basse noire.
- `page` (integer, optional): Page of results, starting at 1. Stop when has_next_page is false.
- `country` (string, optional): Code of the country to deliver to: FR (default), BE, CH, DE, ES, IT, LI, LU or NL. Another country than FR needs zipCode too, as on the site.
- `zipCode` (string, optional): Postcode to deliver to: a French one (69003), or one of the country given in country. When several towns share it, the first one BUT.fr lists is used.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `page_count` (integer | null, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)

## FAQ

### What does "Search BUT.fr products" do?

Search BUT.fr (furniture, mattresses, home appliances, TV and hi-fi) by free-text query and return one page of 40 results, in euros: the total result and page counts, has_next_page, and for each product its id, name, link, brand, price, coupon (a code, a refund to claim, a private sale for signed-in shoppers: what to do to pay less than the price), promotion badges, struck-through list price, discount, rating, review count, image, seller and the place it ships to. Pass zipCode to set the delivery place, with country for one of the eight other countries BUT.fr lists. Pass page to read further. A very generic query that BUT.fr treats as a product category (for example a plain product type) is refused with an error that asks for a more specific query. Pass the id or link to Get BUT product, which gives stock and delivery.

### How do I automatically search BUT.fr products on but.fr?

Ask an AI agent connected to Reduck to run reduck/but.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/but.fr/search-products

### Is there a but.fr API to search BUT.fr products?

You do not need one. "Search BUT.fr products" drives the real but.fr pages in a browser, so it works whether or not but.fr offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, country, zipCode.

### What does it return?

It returns page, items, query, page_count, has_next_page, total_results.

### Do I need to be logged in to but.fr?

No. It only uses pages of but.fr that are reachable without signing in.

### Does it change anything on but.fr, or only read data?

It only reads. It looks things up on but.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/but.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/but.fr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/but.fr/search-products
