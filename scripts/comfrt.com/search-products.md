# Search Comfrt products

Automatically search Comfrt products on comfrt.com. Search Comfrt (comfrt.com), the shop for hoodies, blankets and loungewear, by free text, with the shop's filters (type, color, size, fit, fabric) and sort orders. Returns one page of up to 36 products: name, link (which Get Comfrt product takes), price, the struck-through "Comp. Value" price, picture, color shown, colors, badges, rating and review count, with the number of matches, the filters the page offers with their values, and whether a next page exists. A product sold at several prices has the lowest one in price, as its card shows it ("From $39"). country shows the prices for another country, as the shop's Region picker does. A search with no match returns an empty list.

- Site: comfrt.com
- Address: `reduck/comfrt.com/search-products`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/comfrt.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/comfrt.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `fit` (array, optional): Fits to keep, as filters gives them.
- `page` (integer, optional): Result page, 36 products a page. has_next_page says when to stop.
- `size` (array, optional): Sizes to keep, as filters gives them (for example XS).
- `sort` (string, optional): Sort order: featured, price_asc, price_desc, newest or best_selling.
- `type` (array, optional): Product types to keep, as filters gives them (for example Hoodie).
- `color` (array, optional): Base colors to keep, as filters gives them (for example Pink).
- `limit` (integer, optional): The most products to return from the page.
- `fabric` (array, optional): Fabrics to keep, as filters gives them.
- `country` (string, optional): The country code (CA, GB, NL) of the shopper, from the shop's Region picker: prices are those of that country, in its currency.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required): The filters of the page for this search.
- `currency` (string, required): ISO 4217 code of every price.
- `has_next_page` (boolean, required)
- `total_results` (integer, required): The number of products the page says it found.
- `country` (string, optional)
- `announcements` (array, optional): The lines of the bar at the top of the page.

## FAQ

### What does "Search Comfrt products" do?

Search Comfrt (comfrt.com), the shop for hoodies, blankets and loungewear, by free text, with the shop's filters (type, color, size, fit, fabric) and sort orders. Returns one page of up to 36 products: name, link (which Get Comfrt product takes), price, the struck-through "Comp. Value" price, picture, color shown, colors, badges, rating and review count, with the number of matches, the filters the page offers with their values, and whether a next page exists. A product sold at several prices has the lowest one in price, as its card shows it ("From $39"). country shows the prices for another country, as the shop's Region picker does. A search with no match returns an empty list.

### How do I automatically search Comfrt products on comfrt.com?

Ask an AI agent connected to Reduck to run reduck/comfrt.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/comfrt.com/search-products

### Is there a comfrt.com API to search Comfrt products?

You do not need one. "Search Comfrt products" drives the real comfrt.com pages in a browser, so it works whether or not comfrt.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: fit, page, size, sort, type, color, limit, fabric, country.

### What does it return?

It returns url, page, items, query, country, filters, currency, announcements, has_next_page, total_results.

### Do I need to be logged in to comfrt.com?

No. It only uses pages of comfrt.com that are reachable without signing in.

### Does it change anything on comfrt.com, or only read data?

It only reads. It looks things up on comfrt.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/comfrt.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/comfrt.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/comfrt.com/search-products
