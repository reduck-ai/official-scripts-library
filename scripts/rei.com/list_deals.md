# List REI deals

Automatically list REI deals on rei.com. List the products rei.com (REI Co-op, US) sells below their regular price, from REI's Deals listing, one page at a time. Returns deals (each with id, url, brand, name, price, list price, REI's savings line, rating, review count, pictures, colours, badges and whether it is an REI Outlet item), the deals sections by category in tabs (name, id, count), total_results and has_next_page. Pass a tab id as tab to read the deals of that category only; without it, all of REI's deals.

- Site: rei.com
- Address: `reduck/rei.com/list_deals`
- Updated: 2026-12-14 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/rei.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/rei.com/list_deals
```

## Input

- `tab` (string, optional): A deals section, as an id from tabs (a category such as camping-and-hiking). Omit for all deals.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance (Best Match), title (Brand A-Z), title_r (Brand Z-A), min-price, max-price, days-old (Newest), rating|num-reviews (Customer Rating), sc_revenue (Bestselling), percentageoff (% Off).
- `page_size` (integer, optional): Results per page, as REI's View 30 / 90 switch.

## Output

- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `tab` (string | null, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List REI deals" do?

List the products rei.com (REI Co-op, US) sells below their regular price, from REI's Deals listing, one page at a time. Returns deals (each with id, url, brand, name, price, list price, REI's savings line, rating, review count, pictures, colours, badges and whether it is an REI Outlet item), the deals sections by category in tabs (name, id, count), total_results and has_next_page. Pass a tab id as tab to read the deals of that category only; without it, all of REI's deals.

### How do I automatically list REI deals on rei.com?

Ask an AI agent connected to Reduck to run reduck/rei.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/rei.com/list_deals

### Is there a rei.com API to list REI deals?

You do not need one. "List REI deals" drives the real rei.com pages in a browser, so it works whether or not rei.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, page_size.

### What does it return?

It returns tab, url, page, tabs, deals, currency, has_next_page, total_results.

### Do I need to be logged in to rei.com?

No. It only uses pages of rei.com that are reachable without signing in.

### Does it change anything on rei.com, or only read data?

It only reads. It looks things up on rei.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/rei.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/rei.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/rei.com/list_deals
