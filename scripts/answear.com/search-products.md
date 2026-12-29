# Search Answear.com products

Automatically search Answear.com products on answear.com. Search the products of Answear.com (Poland, prices in PLN) in one section of the shop (women, men, kids, home), up to 80 a page: each product's id, URL, name, brand, price, regular price and lowest price of the last 30 days when it is reduced, the extra discount given in the basket (coupon), badges, colour, sizes with their stock, and pictures. Optional: sort, page, only reduced or only regular-priced products, and colours by the names the colours filter returns. Returns the total count of results and the colours the search can be filtered by. An empty list means the shop found nothing.

- Site: answear.com
- Address: `reduck/answear.com/search-products`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/answear.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/answear.com/search-products
```

## Input

- `query` (string, required): The search terms, as typed in the shop's search box (Polish works best, e.g. sukienka).
- `page` (integer, optional): Page of 80 results.
- `sort` (string, optional): Sort order. Omit for the shop's default (popularity).
- `colors` (array, optional): Colour names as the colors list of an earlier search gives them (e.g. czarny).
- `section` (string, optional): The section searched: ona (women), on (men), dziecko (kids), home.
- `discounted` (boolean, optional): true: only reduced products; false: only products at their regular price. Omit for both.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `total` (integer | null, required)
- `colors` (array, optional)
- `currency` (string, optional)
- `next_page` (integer | null, optional)

## FAQ

### What does "Search Answear.com products" do?

Search the products of Answear.com (Poland, prices in PLN) in one section of the shop (women, men, kids, home), up to 80 a page: each product's id, URL, name, brand, price, regular price and lowest price of the last 30 days when it is reduced, the extra discount given in the basket (coupon), badges, colour, sizes with their stock, and pictures. Optional: sort, page, only reduced or only regular-priced products, and colours by the names the colours filter returns. Returns the total count of results and the colours the search can be filtered by. An empty list means the shop found nothing.

### How do I automatically search Answear.com products on answear.com?

Ask an AI agent connected to Reduck to run reduck/answear.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/answear.com/search-products

### Is there a answear.com API to search Answear.com products?

You do not need one. "Search Answear.com products" drives the real answear.com pages in a browser, so it works whether or not answear.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, colors, section, discounted.

### What does it return?

It returns url, page, items, total, colors, currency, next_page.

### Do I need to be logged in to answear.com?

No. It only uses pages of answear.com that are reachable without signing in.

### Does it change anything on answear.com, or only read data?

It only reads. It looks things up on answear.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/answear.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/answear.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/answear.com/search-products
