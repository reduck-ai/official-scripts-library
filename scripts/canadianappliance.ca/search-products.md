# Search Canadian Appliance Source products

Automatically search Canadian Appliance Source products on canadianappliance.ca. Searches canadianappliance.ca (Canadian Appliance Source) and returns one page of products with their online price in CAD, the price before a discount when shown, stock, rating, review count, picture and features. Prices are for the region the site picks (Ontario by default), named in ships_to. Use page for the next pages. An empty list means the site found no match.

- Site: canadianappliance.ca
- Address: `reduck/canadianappliance.ca/search-products`
- Updated: 2026-12-26 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/canadianappliance.ca/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/canadianappliance.ca/search-products
```

## Input

- `query` (string, required)
- `page` (integer, optional)

## Output

- `items` (array, required)
- `page` (integer, optional)
- `query` (string, optional)
- `currency` (string, optional)
- `ships_to` (string | null, optional)
- `has_next_page` (boolean, optional)

## FAQ

### What does "Search Canadian Appliance Source products" do?

Searches canadianappliance.ca (Canadian Appliance Source) and returns one page of products with their online price in CAD, the price before a discount when shown, stock, rating, review count, picture and features. Prices are for the region the site picks (Ontario by default), named in ships_to. Use page for the next pages. An empty list means the site found no match.

### How do I automatically search Canadian Appliance Source products on canadianappliance.ca?

Ask an AI agent connected to Reduck to run reduck/canadianappliance.ca/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/canadianappliance.ca/search-products

### Is there a canadianappliance.ca API to search Canadian Appliance Source products?

You do not need one. "Search Canadian Appliance Source products" drives the real canadianappliance.ca pages in a browser, so it works whether or not canadianappliance.ca offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns page, items, query, currency, ships_to, has_next_page.

### Do I need to be logged in to canadianappliance.ca?

No. It only uses pages of canadianappliance.ca that are reachable without signing in.

### Does it change anything on canadianappliance.ca, or only read data?

It only reads. It looks things up on canadianappliance.ca and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/canadianappliance.ca/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/canadianappliance.ca/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/canadianappliance.ca/search-products
