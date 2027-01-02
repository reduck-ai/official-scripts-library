# Search BSTN products

Automatically search BSTN products on bstn.com. Searches the BSTN sneaker and streetwear shop (German EU store, prices in EUR) and returns the products it lists for the query, with price, struck-through price, discount badge, pictures and the sizes in stock. Returns an empty list when the shop finds nothing.

- Site: bstn.com
- Address: `reduck/bstn.com/search-products`
- Updated: 2027-01-01 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bstn.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bstn.com/search-products
```

## Input

- `query` (string, required)
- `limit` (integer, optional)

## Output

- `items` (array, required)
- `query` (string, optional)
- `complete` (boolean, optional)
- `currency` (string, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search BSTN products" do?

Searches the BSTN sneaker and streetwear shop (German EU store, prices in EUR) and returns the products it lists for the query, with price, struck-through price, discount badge, pictures and the sizes in stock. Returns an empty list when the shop finds nothing.

### How do I automatically search BSTN products on bstn.com?

Ask an AI agent connected to Reduck to run reduck/bstn.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bstn.com/search-products

### Is there a bstn.com API to search BSTN products?

You do not need one. "Search BSTN products" drives the real bstn.com pages in a browser, so it works whether or not bstn.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: limit.

### What does it return?

It returns items, query, complete, currency, total_results.

### Do I need to be logged in to bstn.com?

No. It only uses pages of bstn.com that are reachable without signing in.

### Does it change anything on bstn.com, or only read data?

It only reads. It looks things up on bstn.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bstn.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bstn.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bstn.com/search-products
