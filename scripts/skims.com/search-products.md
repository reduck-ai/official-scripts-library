# Search SKIMS products

Automatically search SKIMS products on skims.com. Search the SKIMS US store by keyword and get one page of products with their price and stock.

- Site: skims.com
- Address: `reduck/skims.com/search-products`
- Updated: 2026-12-05 (v3)
- Author: Reduck AI (reduck)

## About

Use it to find products and compare their prices in US dollars. Each result has its name, link, price, sale price, type and image, and you also get the total number of results. Each colour is a separate product. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/skims.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/skims.com/search-products
```

## Input

- `query` (string, required): Words to search for, e.g. "t-shirt bra".
- `page` (integer, optional): Result page, 1-based.
- `page_size` (integer, optional): Products per page.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer, required)

## FAQ

### What does "Search SKIMS products" do?

Search the SKIMS US store (skims.com) for products by keyword and return one page of results in the store's order, with name, link, price in USD, list price when on sale, stock, type and image, plus the total result count. Each colour is its own product. Results go 250 products deep.

### How do I automatically search SKIMS products on skims.com?

Ask an AI agent connected to Reduck to run reduck/skims.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/skims.com/search-products

### Is there a skims.com API to search SKIMS products?

You do not need one. "Search SKIMS products" drives the real skims.com pages in a browser, so it works whether or not skims.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, page_size.

### What does it return?

It returns page, items, query, total.

### Do I need to be logged in to skims.com?

No. It only uses pages of skims.com that are reachable without signing in.

### Does it change anything on skims.com, or only read data?

It only reads. It looks things up on skims.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/skims.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/skims.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/skims.com/search-products
