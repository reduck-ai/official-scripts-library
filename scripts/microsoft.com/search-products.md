# Search Microsoft Store US products

Automatically search Microsoft Store US products on microsoft.com. Search the Microsoft Store US in one department (hardware and accessories by default, or apps, games, software) and return one page of up to 90 products with product id, name, link, price and price before discount in USD as the card shows them, a From flag, the card's badge (a savings label or a stock status), a short description and the picture. Optional filters (category, price range, manufacturer, storage, processor, features, colour) taken from the filters of an earlier call, a sort from sorts, and a page number. Returns the total result count and whether a next page exists; a search with no result returns an empty list.

- Site: microsoft.com
- Address: `reduck/microsoft.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/microsoft.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/microsoft.com/search-products
```

## Input

- `query` (string, required): Words to search for, e.g. "surface laptop".
- `page` (integer, optional): Results page, 1 for the first; a page holds up to 90 products.
- `sort` (string, optional): An id from sorts: relevance, price asc, price desc or releasedate desc. Omit for the store's default (relevance).
- `filters` (array, optional): Filters as param=value, each taken from the filter field of an option in filters of an earlier call (for example category=Laptops, color=Platinum, price=100To).
- `department` (string, optional): The department of the store to search: devices (hardware and accessories), apps, games or software.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `sorts` (array, required)
- `filters` (array, required)
- `currency` (string, required): The currency of prices, as a code: USD.
- `department` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search Microsoft Store US products" do?

Search the Microsoft Store US in one department (hardware and accessories by default, or apps, games, software) and return one page of up to 90 products with product id, name, link, price and price before discount in USD as the card shows them, a From flag, the card's badge (a savings label or a stock status), a short description and the picture. Optional filters (category, price range, manufacturer, storage, processor, features, colour) taken from the filters of an earlier call, a sort from sorts, and a page number. Returns the total result count and whether a next page exists; a search with no result returns an empty list.

### How do I automatically search Microsoft Store US products on microsoft.com?

Ask an AI agent connected to Reduck to run reduck/microsoft.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/microsoft.com/search-products

### Is there a microsoft.com API to search Microsoft Store US products?

You do not need one. "Search Microsoft Store US products" drives the real microsoft.com pages in a browser, so it works whether or not microsoft.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, department.

### What does it return?

It returns url, page, items, query, sorts, filters, currency, department, has_next_page, total_results.

### Do I need to be logged in to microsoft.com?

No. It only uses pages of microsoft.com that are reachable without signing in.

### Does it change anything on microsoft.com, or only read data?

It only reads. It looks things up on microsoft.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/microsoft.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/microsoft.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/microsoft.com/search-products
