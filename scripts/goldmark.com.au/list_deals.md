# List Goldmark deals

Automatically list Goldmark deals on goldmark.com.au. List the reduced products of goldmark.com.au (Australia) from its Sale pages, one page of 24 at a time: each product's item number, link, name, price and price before the discount with the page's labels (Now, Reg., Intro Price, Will be), currency, Sale badge, colour, size and pictures. Returns the Sale pages of the site's menu (by category, by price point) in tabs: pass one id back as tab to read that page only; without it, the main Sale page. Optional: a sort and filters by the ids that sorts and filters return. The list is empty when a Sale page holds no product.

- Site: goldmark.com.au
- Address: `reduck/goldmark.com.au/list_deals`
- Updated: 2026-12-19 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/goldmark.com.au/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/goldmark.com.au/list_deals
```

## Input

- `tab` (string, optional): A sale page by its id from tabs (sale/category/rings, sale/price-point?f[price][]=0:50). Omit for the main Sale page.
- `page` (integer, optional): The page of results, 24 per page.
- `sort` (string, optional): A sort by its id from sorts (relevance:desc, price:asc, price:desc, newest:desc, popular:desc, sale:desc). Omit for the page's default.
- `filters` (array, optional): Filters as field:value, from filters of an earlier run (gender:Ladies, material:9ct Yellow Gold, price:0:50).

## Output

- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string, optional)
- `url` (string, optional)
- `page` (integer | null, optional)
- `label` (string | null, optional)
- `sorts` (array, optional)
- `filters` (array, optional)
- `currency` (string | null, optional)
- `total_results` (integer | null, optional)
- `items_per_page` (integer | null, optional)

## FAQ

### What does "List Goldmark deals" do?

List the reduced products of goldmark.com.au (Australia) from its Sale pages, one page of 24 at a time: each product's item number, link, name, price and price before the discount with the page's labels (Now, Reg., Intro Price, Will be), currency, Sale badge, colour, size and pictures. Returns the Sale pages of the site's menu (by category, by price point) in tabs: pass one id back as tab to read that page only; without it, the main Sale page. Optional: a sort and filters by the ids that sorts and filters return. The list is empty when a Sale page holds no product.

### How do I automatically list Goldmark deals on goldmark.com.au?

Ask an AI agent connected to Reduck to run reduck/goldmark.com.au/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/goldmark.com.au/list_deals

### Is there a goldmark.com.au API to list Goldmark deals?

You do not need one. "List Goldmark deals" drives the real goldmark.com.au pages in a browser, so it works whether or not goldmark.com.au offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, filters.

### What does it return?

It returns tab, url, page, tabs, deals, label, sorts, filters, currency, total_results, items_per_page.

### Do I need to be logged in to goldmark.com.au?

No. It only uses pages of goldmark.com.au that are reachable without signing in.

### Does it change anything on goldmark.com.au, or only read data?

It only reads. It looks things up on goldmark.com.au and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/goldmark.com.au/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/goldmark.com.au/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/goldmark.com.au/list_deals
