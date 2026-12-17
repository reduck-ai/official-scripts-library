# Search Stradivarius products

Automatically search Stradivarius products on stradivarius.com. Search the Stradivarius France store by words and get products with colours, sizes, prices and stock.

- Site: stradivarius.com
- Address: `reduck/stradivarius.com/search-products`
- Updated: 2026-12-05 (v7)
- Author: Reduck AI (reduck)

## About

Use it to find a piece in your size and colour. For each product you get its id, name and link, and for each size its price, old price in euros and stock state. It returns one page at a time, in the site's order. When no product matches, the list is empty. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/stradivarius.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/stradivarius.com/search-products
```

## Input

- `query` (string, required): Words to search for, in French or English, for example robe.
- `limit` (integer, optional): Number of products to return, 1 to 40.
- `offset` (integer, optional): Number of products to skip. Use nextOffset from the previous answer.

## Output

- `items` (array, required)
- `total` (integer | null, required): Number of products that match, as the site gives it.
- `section` (string, required)
- `nextOffset` (integer | null, required): Offset of the next page, or null after the last page.

## FAQ

### What does "Search Stradivarius products" do?

Search the Stradivarius France store (stradivarius.com/fr) by words. Gives the products in the order of the site, one page at a time: the product id, name, link, and every colour with its image and every size with its id, price and old price in euros and stock state. Use nextOffset to get the next page; the last page gives nextOffset null. When no product matches, the list is empty.

### How do I automatically search Stradivarius products on stradivarius.com?

Ask an AI agent connected to Reduck to run reduck/stradivarius.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/stradivarius.com/search-products

### Is there a stradivarius.com API to search Stradivarius products?

You do not need one. "Search Stradivarius products" drives the real stradivarius.com pages in a browser, so it works whether or not stradivarius.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: limit, offset.

### What does it return?

It returns items, total, section, nextOffset.

### Do I need to be logged in to stradivarius.com?

No. It only uses pages of stradivarius.com that are reachable without signing in.

### Does it change anything on stradivarius.com, or only read data?

It only reads. It looks things up on stradivarius.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/stradivarius.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/stradivarius.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/stradivarius.com/search-products
