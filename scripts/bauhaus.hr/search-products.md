# Search BAUHAUS Hrvatska products

Automatically search BAUHAUS Hrvatska products on bauhaus.hr. Search the products of bauhaus.hr (BAUHAUS Croatia) and return the first page of results as the site shows them, up to 36: each product's id, URL, name, brand, attributes line, price in EUR, the crossed-out price and its label when the product is reduced, the reference price and 30-day best price lines, picture and online availability line. Returns an empty list only when the site says it found nothing. The site has no postcode picker: prices are the shop's prices for Croatia.

- Site: bauhaus.hr
- Address: `reduck/bauhaus.hr/search-products`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bauhaus.hr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bauhaus.hr/search-products
```

## Input

- `query` (string, required): What to search for, in Croatian or a product number.

## Output

- `url` (string, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string | null, optional)

## FAQ

### What does "Search BAUHAUS Hrvatska products" do?

Search the products of bauhaus.hr (BAUHAUS Croatia) and return the first page of results as the site shows them, up to 36: each product's id, URL, name, brand, attributes line, price in EUR, the crossed-out price and its label when the product is reduced, the reference price and 30-day best price lines, picture and online availability line. Returns an empty list only when the site says it found nothing. The site has no postcode picker: prices are the shop's prices for Croatia.

### How do I automatically search BAUHAUS Hrvatska products on bauhaus.hr?

Ask an AI agent connected to Reduck to run reduck/bauhaus.hr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bauhaus.hr/search-products

### Is there a bauhaus.hr API to search BAUHAUS Hrvatska products?

You do not need one. "Search BAUHAUS Hrvatska products" drives the real bauhaus.hr pages in a browser, so it works whether or not bauhaus.hr offers an API for this.

### What information do I need to provide?

Required: query.

### What does it return?

It returns url, items, query, currency.

### Do I need to be logged in to bauhaus.hr?

No. It only uses pages of bauhaus.hr that are reachable without signing in.

### Does it change anything on bauhaus.hr, or only read data?

It only reads. It looks things up on bauhaus.hr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bauhaus.hr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bauhaus.hr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bauhaus.hr/search-products
