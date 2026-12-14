# Search Sennheiser US products

Automatically search Sennheiser US products on sennheiser.com. Search the products of Sennheiser's US store (www.sennheiser.com, the pro audio store) by free text, as its search page does, in its Products or Accessories section. Returns the number of results the site counts and the first ones in the site's order, up to limit (the page shows 60 at a time), each with name, article number, product page URL, picture, and the price and price before a discount in US dollars, stock and whether it can be bought online, from the store's own price answer. complete says whether every result was returned. Nothing found: items empty and total 0. The site's search offers no sort and no other filter.

- Site: sennheiser.com
- Address: `reduck/sennheiser.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sennheiser.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sennheiser.com/search-products
```

## Input

- `query` (string, required): The words to search for, e.g. "wireless microphone".
- `limit` (integer, optional): The most results to return, in the site's order.
- `category` (string, optional): The section of the search page: Products or Accessories.

## Output

- `items` (array, required)
- `query` (string, required)
- `total` (integer, required): The number of results the site counts in this section.
- `complete` (boolean, required): True when items holds every result.
- `url` (string, optional)
- `category` (string, optional)

## FAQ

### What does "Search Sennheiser US products" do?

Search the products of Sennheiser's US store (www.sennheiser.com, the pro audio store) by free text, as its search page does, in its Products or Accessories section. Returns the number of results the site counts and the first ones in the site's order, up to limit (the page shows 60 at a time), each with name, article number, product page URL, picture, and the price and price before a discount in US dollars, stock and whether it can be bought online, from the store's own price answer. complete says whether every result was returned. Nothing found: items empty and total 0. The site's search offers no sort and no other filter.

### How do I automatically search Sennheiser US products on sennheiser.com?

Ask an AI agent connected to Reduck to run reduck/sennheiser.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sennheiser.com/search-products

### Is there a sennheiser.com API to search Sennheiser US products?

You do not need one. "Search Sennheiser US products" drives the real sennheiser.com pages in a browser, so it works whether or not sennheiser.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: limit, category.

### What does it return?

It returns url, items, query, total, category, complete.

### Do I need to be logged in to sennheiser.com?

No. It only uses pages of sennheiser.com that are reachable without signing in.

### Does it change anything on sennheiser.com, or only read data?

It only reads. It looks things up on sennheiser.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sennheiser.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sennheiser.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sennheiser.com/search-products
