# List Chemist Warehouse NZ deals

Automatically list Chemist Warehouse NZ deals on chemistwarehouse.co.nz. List the products on the Clearance page of Chemist Warehouse New Zealand, one page at a time: each product's id, name, URL, price in New Zealand dollars, the "Why Pay" price it is compared with, picture, rating, review count, badges (for example "Better than 1/2 price off RRP" or "In Store only") and the delivery line of the page. tabs lists the sections of Clearance (Clearance Cosmetics, Clearance Fragrances…) with their number of products: pass an id as tab to read that section only. A clearance product with a small saving shows no "Why Pay" price, so its list_price is null. deals is empty when a section has no product today.

- Site: chemistwarehouse.co.nz
- Address: `reduck/chemistwarehouse.co.nz/list_deals`
- Updated: 2026-12-28 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/chemistwarehouse.co.nz/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/chemistwarehouse.co.nz/list_deals
```

## Input

- `tab` (string, optional): A section, by its id from tabs. Omit for all of Clearance.
- `page` (integer, optional): Page of deals, from 1.
- `sort` (string, optional): Sort order: most_popular (the shop's default), price_low (lowest first) or price_high (highest first).
- `limit` (integer, optional): Products per page. The shop shows 48.

## Output

- `tab` (string, required): The id of the section read.
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required): Clearance, then its sections.
- `deals` (array, required): The products in page order. Empty when the section has none, or past the last page.
- `currency` (string, required): The currency of every price.
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "List Chemist Warehouse NZ deals" do?

List the products on the Clearance page of Chemist Warehouse New Zealand, one page at a time: each product's id, name, URL, price in New Zealand dollars, the "Why Pay" price it is compared with, picture, rating, review count, badges (for example "Better than 1/2 price off RRP" or "In Store only") and the delivery line of the page. tabs lists the sections of Clearance (Clearance Cosmetics, Clearance Fragrances…) with their number of products: pass an id as tab to read that section only. A clearance product with a small saving shows no "Why Pay" price, so its list_price is null. deals is empty when a section has no product today.

### How do I automatically list Chemist Warehouse NZ deals on chemistwarehouse.co.nz?

Ask an AI agent connected to Reduck to run reduck/chemistwarehouse.co.nz/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chemistwarehouse.co.nz/list_deals

### Is there a chemistwarehouse.co.nz API to list Chemist Warehouse NZ deals?

You do not need one. "List Chemist Warehouse NZ deals" drives the real chemistwarehouse.co.nz pages in a browser, so it works whether or not chemistwarehouse.co.nz offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, limit.

### What does it return?

It returns tab, url, page, tabs, deals, currency, has_next_page, total_results.

### Do I need to be logged in to chemistwarehouse.co.nz?

No. It only uses pages of chemistwarehouse.co.nz that are reachable without signing in.

### Does it change anything on chemistwarehouse.co.nz, or only read data?

It only reads. It looks things up on chemistwarehouse.co.nz and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/chemistwarehouse.co.nz/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chemistwarehouse.co.nz/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/chemistwarehouse.co.nz/list_deals
