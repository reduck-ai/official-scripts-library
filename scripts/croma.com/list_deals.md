# List Croma deals

Automatically list Croma deals on croma.com. List the products of Croma's Deals Corner (croma.com, India), 21 a page, in the store's own order: for each product its code (pass it to Get Croma product), name, link, brand, price and struck-through price in rupees, discount as the page writes it, offer text, rating and review count, and image. Returns the Deals Corner's categories as tabs: pass a tab's id to read that category only. Also gives the total number of products and whether another page follows. A tab the page does not offer is refused. When Croma refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: croma.com
- Address: `reduck/croma.com/list_deals`
- Updated: 2026-12-18 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/croma.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/croma.com/list_deals
```

## Input

- `tab` (string, optional): A category of the Deals Corner, by its id from tabs (e.g. 397). Omit for every deal.
- `page` (integer, optional): Result page, 1 for the first.

## Output

- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `tab` (string | null, optional)

## FAQ

### What does "List Croma deals" do?

List the products of Croma's Deals Corner (croma.com, India), 21 a page, in the store's own order: for each product its code (pass it to Get Croma product), name, link, brand, price and struck-through price in rupees, discount as the page writes it, offer text, rating and review count, and image. Returns the Deals Corner's categories as tabs: pass a tab's id to read that category only. Also gives the total number of products and whether another page follows. A tab the page does not offer is refused. When Croma refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically list Croma deals on croma.com?

Ask an AI agent connected to Reduck to run reduck/croma.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/croma.com/list_deals

### Is there a croma.com API to list Croma deals?

You do not need one. "List Croma deals" drives the real croma.com pages in a browser, so it works whether or not croma.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, has_next_page, total_results.

### Do I need to be logged in to croma.com?

No. It only uses pages of croma.com that are reachable without signing in.

### Does it change anything on croma.com, or only read data?

It only reads. It looks things up on croma.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/croma.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/croma.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/croma.com/list_deals
