# Search American Eagle products

Automatically search American Eagle products on ae.com. Search American Eagle and Aerie (ae.com) by free text or product id, one page of results at a time (60 a page), with the site's sort orders and its filters (brand, gender, fit, size, color, price). Returns the total, has_next_page, the filters and sorts the search offers (pass a filter's value back in filters), and for each product its id (Get American Eagle product takes it), link, name, brand, color, price with the struck-through price, images and badges. The result cards show no rating, stock or delivery line, so these fields are null: Get American Eagle product gives them. The site answers most unknown words with close matches rather than an empty list. country sets the ship-to country as the site's own picker does, with the price in the currency of that store: US by default, Canada, Mexico, or a country of the international store. A country that American Eagle serves from another site is refused with that site's link. A search that the site answers with a page that lists no product (gift card) is refused with that page's link.

- Site: ae.com
- Address: `reduck/ae.com/search-products`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ae.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ae.com/search-products
```

## Input

- `query` (string, required): What to search for, e.g. "baggy jeans".
- `page` (integer, optional): Page of results, from 1.
- `sort` (string, optional): Sort order. Omit for the site's default, featured.
- `country` (string, optional): Ship-to country code, e.g. CA. Default US.
- `filters` (array, optional): Filter values as filters of a search returns them, e.g. "brand:Aerie", "gender:Men", "color_family_name:blue". Values of one filter are alternatives; different filters all apply.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `ships_to` (string | null, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `sorts` (array, optional)
- `filters` (array, optional)
- `currency` (string, optional)

## FAQ

### What does "Search American Eagle products" do?

Search American Eagle and Aerie (ae.com) by free text or product id, one page of results at a time (60 a page), with the site's sort orders and its filters (brand, gender, fit, size, color, price). Returns the total, has_next_page, the filters and sorts the search offers (pass a filter's value back in filters), and for each product its id (Get American Eagle product takes it), link, name, brand, color, price with the struck-through price, images and badges. The result cards show no rating, stock or delivery line, so these fields are null: Get American Eagle product gives them. The site answers most unknown words with close matches rather than an empty list. country sets the ship-to country as the site's own picker does, with the price in the currency of that store: US by default, Canada, Mexico, or a country of the international store. A country that American Eagle serves from another site is refused with that site's link. A search that the site answers with a page that lists no product (gift card) is refused with that page's link.

### How do I automatically search American Eagle products on ae.com?

Ask an AI agent connected to Reduck to run reduck/ae.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ae.com/search-products

### Is there a ae.com API to search American Eagle products?

You do not need one. "Search American Eagle products" drives the real ae.com pages in a browser, so it works whether or not ae.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, country, filters.

### What does it return?

It returns url, page, items, query, sorts, filters, currency, ships_to, has_next_page, total_results.

### Do I need to be logged in to ae.com?

No. It only uses pages of ae.com that are reachable without signing in.

### Does it change anything on ae.com, or only read data?

It only reads. It looks things up on ae.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ae.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ae.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ae.com/search-products
