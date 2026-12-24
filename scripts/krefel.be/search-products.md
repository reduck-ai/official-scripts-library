# Search Krefel products

Automatically search Krefel products on krefel.be. Search the products of Krefel (krefel.be), in Dutch or French: the first page of results (24) with each product's code, link, name, price in euros, price before the discount, discount, picture, stock or delivery line, rating, review count and badges, plus the total count of results. An empty list means Krefel found no product.

- Site: krefel.be
- Address: `reduck/krefel.be/search-products`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/krefel.be/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/krefel.be/search-products
```

## Input

- `query` (string, required): The words to search for, or a product code.
- `lang` (string, optional): Language of the site: nl (Dutch) or fr (French).

## Output

- `url` (string, required)
- `items` (array, required)
- `total_results` (integer, required)
- `currency` (string, optional)

## FAQ

### What does "Search Krefel products" do?

Search the products of Krefel (krefel.be), in Dutch or French: the first page of results (24) with each product's code, link, name, price in euros, price before the discount, discount, picture, stock or delivery line, rating, review count and badges, plus the total count of results. An empty list means Krefel found no product.

### How do I automatically search Krefel products on krefel.be?

Ask an AI agent connected to Reduck to run reduck/krefel.be/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/krefel.be/search-products

### Is there a krefel.be API to search Krefel products?

You do not need one. "Search Krefel products" drives the real krefel.be pages in a browser, so it works whether or not krefel.be offers an API for this.

### What information do I need to provide?

Required: query. Optional: lang.

### What does it return?

It returns url, items, currency, total_results.

### Do I need to be logged in to krefel.be?

No. It only uses pages of krefel.be that are reachable without signing in.

### Does it change anything on krefel.be, or only read data?

It only reads. It looks things up on krefel.be and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/krefel.be/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/krefel.be/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/krefel.be/search-products
