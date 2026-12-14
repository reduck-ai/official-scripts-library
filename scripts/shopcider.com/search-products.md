# Search Cider products

Automatically search Cider products on shopcider.com. Search the Cider store (shopcider.com) by words, in the site's sort order (recommended, newest, price up or down), in the language and currency the site gives this browser. For each product: product id, name, link, colour, price now and price before the reduction, reduction label, the price with the first-order offer, tags, image, number of colours, rating, review count and sold-out state. The page shows about 30 products first and more as it scrolls: count sets how many to read, and complete says when the list reached its end. Also gives the total number of results and the filters the site offers for the search, with their values.

- Site: shopcider.com
- Address: `reduck/shopcider.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/shopcider.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/shopcider.com/search-products
```

## Input

- `query` (string, required): Words to search for, as typed in the search box of the site.
- `sort` (string, optional): Sort order of the site.
- `count` (integer, optional): How many products to read, from the top of the results.

## Output

- `sort` (string, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required): Filters the site offers for this search, with their values, as the site names them.
- `complete` (boolean, required): True when the list holds every result; false when count stopped it first.
- `currency` (string | null, required): Currency of the prices, as an ISO code.
- `totalResults` (integer | null, required): Number of results the site gives.

## FAQ

### What does "Search Cider products" do?

Search the Cider store (shopcider.com) by words, in the site's sort order (recommended, newest, price up or down), in the language and currency the site gives this browser. For each product: product id, name, link, colour, price now and price before the reduction, reduction label, the price with the first-order offer, tags, image, number of colours, rating, review count and sold-out state. The page shows about 30 products first and more as it scrolls: count sets how many to read, and complete says when the list reached its end. Also gives the total number of results and the filters the site offers for the search, with their values.

### How do I automatically search Cider products on shopcider.com?

Ask an AI agent connected to Reduck to run reduck/shopcider.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shopcider.com/search-products

### Is there a shopcider.com API to search Cider products?

You do not need one. "Search Cider products" drives the real shopcider.com pages in a browser, so it works whether or not shopcider.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: sort, count.

### What does it return?

It returns sort, items, query, filters, complete, currency, totalResults.

### Do I need to be logged in to shopcider.com?

No. It only uses pages of shopcider.com that are reachable without signing in.

### Does it change anything on shopcider.com, or only read data?

It only reads. It looks things up on shopcider.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/shopcider.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shopcider.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/shopcider.com/search-products
