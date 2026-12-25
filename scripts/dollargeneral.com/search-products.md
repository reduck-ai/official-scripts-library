# Search Dollar General products

Automatically search Dollar General products on dollargeneral.com. Search Dollar General (dollargeneral.com) and get the first page of results (24) as the site shows them for its store, with the site's default filters (sold at my store, in stock): each product's URL, UPC, name, price, price before a discount, picture, rating, review count, the deals (offers and digital coupons) the card names, and the store the prices are for. An empty list when the site finds nothing.

- Site: dollargeneral.com
- Address: `reduck/dollargeneral.com/search-products`
- Updated: 2026-12-24 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dollargeneral.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dollargeneral.com/search-products
```

## Input

- `query` (string, required): What to search for, e.g. paper towels.

## Output

- `items` (array, required)
- `total_results` (integer | null, required)
- `query` (string, optional)
- `store` (string | null, optional)
- `currency` (string, optional)

## FAQ

### What does "Search Dollar General products" do?

Search Dollar General (dollargeneral.com) and get the first page of results (24) as the site shows them for its store, with the site's default filters (sold at my store, in stock): each product's URL, UPC, name, price, price before a discount, picture, rating, review count, the deals (offers and digital coupons) the card names, and the store the prices are for. An empty list when the site finds nothing.

### How do I automatically search Dollar General products on dollargeneral.com?

Ask an AI agent connected to Reduck to run reduck/dollargeneral.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dollargeneral.com/search-products

### Is there a dollargeneral.com API to search Dollar General products?

You do not need one. "Search Dollar General products" drives the real dollargeneral.com pages in a browser, so it works whether or not dollargeneral.com offers an API for this.

### What information do I need to provide?

Required: query.

### What does it return?

It returns items, query, store, currency, total_results.

### Do I need to be logged in to dollargeneral.com?

No. It only uses pages of dollargeneral.com that are reachable without signing in.

### Does it change anything on dollargeneral.com, or only read data?

It only reads. It looks things up on dollargeneral.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dollargeneral.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dollargeneral.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dollargeneral.com/search-products
