# List Dillard's deals

Automatically list Dillard's deals on dillards.com. List the reduced products of Dillard's Sale and Clearance, one page of 96 at a time: each product's id and URL (which Get Dillard's product takes), name, brand, price in US dollars and the price before the reduction with their labels as Dillard's writes them (for example "Permanently Reduced" and "Orig."), images, rating, review count and badges. The sale has a section per department (Womens/Juniors, Men, Shoes, Kids, Accessories, Handbags, Home…), returned in tabs with their id and product count: pass an id as tab to read that section; without it, the first section is read. Takes Dillard's sort orders and a page number. Prices are those of the US store.

- Site: dillards.com
- Address: `reduck/dillards.com/list_deals`
- Updated: 2026-12-18 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dillards.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dillards.com/list_deals
```

## Input

- `tab` (string, optional): The id of a section of the sale, from tabs (for example women, men, shoes). Omit for the first section.
- `page` (integer, optional)
- `sort` (string, optional)

## Output

- `tab` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `url` (string, optional)
- `page` (integer, optional)
- `total` (integer | null, optional)
- `currency` (string, optional)
- `page_count` (integer | null, optional)
- `has_next_page` (boolean, optional)

## FAQ

### What does "List Dillard's deals" do?

List the reduced products of Dillard's Sale and Clearance, one page of 96 at a time: each product's id and URL (which Get Dillard's product takes), name, brand, price in US dollars and the price before the reduction with their labels as Dillard's writes them (for example "Permanently Reduced" and "Orig."), images, rating, review count and badges. The sale has a section per department (Womens/Juniors, Men, Shoes, Kids, Accessories, Handbags, Home…), returned in tabs with their id and product count: pass an id as tab to read that section; without it, the first section is read. Takes Dillard's sort orders and a page number. Prices are those of the US store.

### How do I automatically list Dillard's deals on dillards.com?

Ask an AI agent connected to Reduck to run reduck/dillards.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dillards.com/list_deals

### Is there a dillards.com API to list Dillard's deals?

You do not need one. "List Dillard's deals" drives the real dillards.com pages in a browser, so it works whether or not dillards.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, url, page, tabs, deals, total, currency, page_count, has_next_page.

### Do I need to be logged in to dillards.com?

No. It only uses pages of dillards.com that are reachable without signing in.

### Does it change anything on dillards.com, or only read data?

It only reads. It looks things up on dillards.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dillards.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dillards.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dillards.com/list_deals
