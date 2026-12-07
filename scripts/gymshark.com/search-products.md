# Search Gymshark products

Automatically search Gymshark products on gymshark.com. Search the Gymshark US store by keyword and get one page of products with their colour, price, stock and sizes.

- Site: gymshark.com
- Address: `reduck/gymshark.com/search-products`
- Updated: 2026-12-05 (v3)
- Author: Reduck AI (reduck)

## About

Use it to find products and compare their prices in US dollars. Each result has its name, colour, link, price, sale price, image and sizes, and you also get the total number of results and pages. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/gymshark.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/gymshark.com/search-products
```

## Input

- `query` (string, required): Words to search for, e.g. "leggings".
- `page` (integer, optional): Result page, 1-based.
- `page_size` (integer, optional): Products per page.

## Output

- `page` (integer, required)
- `items` (array, required)
- `pages` (integer, required)
- `query` (string, required)
- `total` (integer, required)

## FAQ

### What does "Search Gymshark products" do?

Search the Gymshark US store (www.gymshark.com) for products by keyword and return one page of results in the store's order, with name, colour, link, price in USD, list price when on sale, stock, image and each size's variant_id, plus the total result count and page count.

### How do I automatically search Gymshark products on gymshark.com?

Ask an AI agent connected to Reduck to run reduck/gymshark.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gymshark.com/search-products

### Is there a gymshark.com API to search Gymshark products?

You do not need one. "Search Gymshark products" drives the real gymshark.com pages in a browser, so it works whether or not gymshark.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, page_size.

### What does it return?

It returns page, items, pages, query, total.

### Do I need to be logged in to gymshark.com?

No. It only uses pages of gymshark.com that are reachable without signing in.

### Does it change anything on gymshark.com, or only read data?

It only reads. It looks things up on gymshark.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/gymshark.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gymshark.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/gymshark.com/search-products
