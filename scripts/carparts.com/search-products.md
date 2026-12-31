# Search CarParts.com products

Automatically search CarParts.com products on carparts.com. Search CarParts.com by free text, brand or part number, and get one page of products: name, link, price, price before a discount, refundable core charge, picture, stock, delivery line and dates, free shipping, rating. zipCode is a US ZIP code that delivery is read for; without it, the store places the shopper from their address. The store counts at most 10,000 results, and often answers a word it does not know with loosely related parts. Pass the values listed in filters back in filters to narrow the results. When nothing matches, or past the last page, items is empty. The store delivers in the US only.

- Site: carparts.com
- Address: `reduck/carparts.com/search-products`
- Updated: 2026-12-29 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/carparts.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/carparts.com/search-products
```

## Input

- `query` (string, required): Free text, a brand or a part number, for example brake pads or APBPD172.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Order of the results: best-match, price-low (price low to high) or price-high (price high to low).
- `limit` (integer, optional): Products per page, as the store offers them.
- `filters` (array, optional): Filters as id:value, taken from filters of an earlier call for the same query, for example part:Brake_Pad_Set or specialOffers:Free_Shipping. One value per id.
- `zipCode` (string, optional): A five-digit US ZIP code: delivery is read for that place.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required): The filters the store offers for this search.
- `has_next_page` (boolean, required)
- `total_results` (integer, required): The number the store gives, 10,000 at most.

## FAQ

### What does "Search CarParts.com products" do?

Search CarParts.com by free text, brand or part number, and get one page of products: name, link, price, price before a discount, refundable core charge, picture, stock, delivery line and dates, free shipping, rating. zipCode is a US ZIP code that delivery is read for; without it, the store places the shopper from their address. The store counts at most 10,000 results, and often answers a word it does not know with loosely related parts. Pass the values listed in filters back in filters to narrow the results. When nothing matches, or past the last page, items is empty. The store delivers in the US only.

### How do I automatically search CarParts.com products on carparts.com?

Ask an AI agent connected to Reduck to run reduck/carparts.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carparts.com/search-products

### Is there a carparts.com API to search CarParts.com products?

You do not need one. "Search CarParts.com products" drives the real carparts.com pages in a browser, so it works whether or not carparts.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters, zipCode.

### What does it return?

It returns url, page, items, query, filters, has_next_page, total_results.

### Do I need to be logged in to carparts.com?

No. It only uses pages of carparts.com that are reachable without signing in.

### Does it change anything on carparts.com, or only read data?

It only reads. It looks things up on carparts.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/carparts.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carparts.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/carparts.com/search-products
