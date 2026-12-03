# Search Bombas products

Automatically search Bombas products on bombas.com. Search the Bombas US store by keyword and get one page of products with their price and stock.

- Site: bombas.com
- Address: `reduck/bombas.com/search-products`
- Updated: 2026-12-02 (v2)
- Author: Reduck AI (reduck)

## About

Use it to find products and compare their prices in US dollars. Each result has its name, link, price, sale price, type and image, and you also get the total number of results. The store matches loosely, so a word it does not know can still return products. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bombas.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bombas.com/search-products
```

## Input

- `query` (string, required): Words to search for, e.g. "ankle socks".
- `page` (integer, optional): Result page, 1-based.
- `page_size` (integer, optional): Products per page.

## Output

- `page` (integer, required)
- `query` (string, required)
- `total` (integer, required)
- `products` (array, required)

## FAQ

### What does "Search Bombas products" do?

Search the Bombas US store (bombas.com) for products by keyword and return one page of results in the store's order, with name, link, price in USD, list price when on sale, stock, type and image, plus the total result count. The store matches loosely, so an unknown word can still return products; results go 250 products deep.

### How do I automatically search Bombas products on bombas.com?

Ask an AI agent connected to Reduck to run reduck/bombas.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bombas.com/search-products

### Is there a bombas.com API to search Bombas products?

You do not need one. "Search Bombas products" drives the real bombas.com pages in a browser, so it works whether or not bombas.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, page_size.

### What does it return?

It returns page, query, total, products.

### Do I need to be logged in to bombas.com?

No. It only uses pages of bombas.com that are reachable without signing in.

### Does it change anything on bombas.com, or only read data?

It only reads. It looks things up on bombas.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bombas.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bombas.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bombas.com/search-products
