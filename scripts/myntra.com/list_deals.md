# List Myntra deals

Automatically list Myntra deals on myntra.com. List the products of a myntra.com department (Men, Women, Kids, Home, Beauty) sorted by Myntra's "Better Discount", one page of up to 50 at a time: each product's id, link, name, brand, price and MRP in rupees, discount label, rating and review count, sizes, category and image. Returns the departments as tabs; pass a tab's id to read that department, else the first one. Myntra answers datacenter browsers differently: run it from an Indian address.

- Site: myntra.com
- Address: `reduck/myntra.com/list_deals`
- Updated: 2026-12-14 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/myntra.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/myntra.com/list_deals
```

## Input

- `tab` (string, optional): A department by its id from tabs (for example "women"). Omit for the first one.
- `page` (integer, optional): Results page, from 1.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, optional)

## FAQ

### What does "List Myntra deals" do?

List the products of a myntra.com department (Men, Women, Kids, Home, Beauty) sorted by Myntra's "Better Discount", one page of up to 50 at a time: each product's id, link, name, brand, price and MRP in rupees, discount label, rating and review count, sizes, category and image. Returns the departments as tabs; pass a tab's id to read that department, else the first one. Myntra answers datacenter browsers differently: run it from an Indian address.

### How do I automatically list Myntra deals on myntra.com?

Ask an AI agent connected to Reduck to run reduck/myntra.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/myntra.com/list_deals

### Is there a myntra.com API to list Myntra deals?

You do not need one. "List Myntra deals" drives the real myntra.com pages in a browser, so it works whether or not myntra.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, has_next_page, total_results.

### Do I need to be logged in to myntra.com?

No. It only uses pages of myntra.com that are reachable without signing in.

### Does it change anything on myntra.com, or only read data?

It only reads. It looks things up on myntra.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/myntra.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/myntra.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/myntra.com/list_deals
