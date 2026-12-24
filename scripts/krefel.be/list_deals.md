# List Krefel deals

Automatically list Krefel deals on krefel.be. List the products on a Krefel (krefel.be) deals page, in Dutch, 24 per page: each product's code, link, name, price in euros, price before the discount, discount, picture, stock or delivery line, rating and review count, badges and promotions (cashback and the like). Without a tab it reads "Deals van het moment", the page of all current promotions; tabs lists the other deals pages the page links to (eco deals, outlet deals, seasonal deals), whose id can be passed back as tab. Pass page for the next pages; total_pages says how many there are.

- Site: krefel.be
- Address: `reduck/krefel.be/list_deals`
- Updated: 2026-12-19 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/krefel.be/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/krefel.be/list_deals
```

## Input

- `tab` (string, optional): A deals page by its id from tabs (for example ecodeals). Omit for Deals van het moment, all current promotions.
- `page` (integer, optional): Page of results, from 1.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total_results` (integer | null, required)
- `tab` (string, optional)
- `page` (integer, optional)
- `title` (string | null, optional)
- `total_pages` (integer | null, optional)

## FAQ

### What does "List Krefel deals" do?

List the products on a Krefel (krefel.be) deals page, in Dutch, 24 per page: each product's code, link, name, price in euros, price before the discount, discount, picture, stock or delivery line, rating and review count, badges and promotions (cashback and the like). Without a tab it reads "Deals van het moment", the page of all current promotions; tabs lists the other deals pages the page links to (eco deals, outlet deals, seasonal deals), whose id can be passed back as tab. Pass page for the next pages; total_pages says how many there are.

### How do I automatically list Krefel deals on krefel.be?

Ask an AI agent connected to Reduck to run reduck/krefel.be/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/krefel.be/list_deals

### Is there a krefel.be API to list Krefel deals?

You do not need one. "List Krefel deals" drives the real krefel.be pages in a browser, so it works whether or not krefel.be offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, title, total_pages, total_results.

### Do I need to be logged in to krefel.be?

No. It only uses pages of krefel.be that are reachable without signing in.

### Does it change anything on krefel.be, or only read data?

It only reads. It looks things up on krefel.be and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/krefel.be/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/krefel.be/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/krefel.be/list_deals
