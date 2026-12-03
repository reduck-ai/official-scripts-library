# Search Allbirds products

Automatically search Allbirds products on allbirds.com. Search the Allbirds store by keyword and get one page of products with their price and stock.

- Site: allbirds.com
- Address: `reduck/allbirds.com/search-products`
- Updated: 2026-12-02 (v2)
- Author: Reduck AI (reduck)

## About

Use it to find products and compare their prices. Each result has its name, link, price, sale price and image, and you also get the total number of results. The store matches loosely, so a word it does not know can still return products. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/allbirds.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/allbirds.com/search-products
```

## Input

- `query` (string, required): Words to search for, e.g. "tree runner".
- `page` (integer, optional): Result page, 1-based.

## Output

- `page` (integer, required)
- `query` (string, required)
- `total` (integer, required)
- `products` (array, required)

## FAQ

### What does "Search Allbirds products" do?

Search the Allbirds store (allbirds.com) for products by keyword and return one page of results in the store's order, with name, link, price, list price when on sale, stock and image, plus the total result count. Prices are in the currency the store shows this browser (USD in the US). The store matches loosely, so an unknown word can still return products.

### How do I automatically search Allbirds products on allbirds.com?

Ask an AI agent connected to Reduck to run reduck/allbirds.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/allbirds.com/search-products

### Is there a allbirds.com API to search Allbirds products?

You do not need one. "Search Allbirds products" drives the real allbirds.com pages in a browser, so it works whether or not allbirds.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns page, query, total, products.

### Do I need to be logged in to allbirds.com?

No. It only uses pages of allbirds.com that are reachable without signing in.

### Does it change anything on allbirds.com, or only read data?

It only reads. It looks things up on allbirds.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/allbirds.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/allbirds.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/allbirds.com/search-products
