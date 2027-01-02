# Search Bixoto products

Automatically search Bixoto products on bixoto.com. Searches the Spanish store of Bixoto (bixoto.com/es) and returns the products of the results, in the site's order, with their price, the recommended price struck through beside it, picture, rating and badges. Bixoto's search is fuzzy: a query with no close match still returns the nearest products. Prices are in euros, VAT included.

- Site: bixoto.com
- Address: `reduck/bixoto.com/search-products`
- Updated: 2027-01-01 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bixoto.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bixoto.com/search-products
```

## Input

- `query` (string, required): Words to search for: a product name, a brand or a category.
- `limit` (integer, optional): The most products to return, from the first result.

## Output

- `items` (array, required)
- `query` (string, optional)
- `currency` (string, optional)
- `total_shown` (integer, optional)

## FAQ

### What does "Search Bixoto products" do?

Searches the Spanish store of Bixoto (bixoto.com/es) and returns the products of the results, in the site's order, with their price, the recommended price struck through beside it, picture, rating and badges. Bixoto's search is fuzzy: a query with no close match still returns the nearest products. Prices are in euros, VAT included.

### How do I automatically search Bixoto products on bixoto.com?

Ask an AI agent connected to Reduck to run reduck/bixoto.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bixoto.com/search-products

### Is there a bixoto.com API to search Bixoto products?

You do not need one. "Search Bixoto products" drives the real bixoto.com pages in a browser, so it works whether or not bixoto.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: limit.

### What does it return?

It returns items, query, currency, total_shown.

### Do I need to be logged in to bixoto.com?

No. It only uses pages of bixoto.com that are reachable without signing in.

### Does it change anything on bixoto.com, or only read data?

It only reads. It looks things up on bixoto.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bixoto.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bixoto.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bixoto.com/search-products
