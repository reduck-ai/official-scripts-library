# List Bever sale deals

Automatically list Bever sale deals on bever.nl. The reduced products of bever.nl's Sale, one page at a time (about 50), each with its price, the price before the discount and the discount, plus the sale sections of the site's menu (women, men, kids, shoes, backpacks, activities…) in tabs. Pass a tab id to read that section only; without it, the whole Sale. An empty list means the section has no product now.

- Site: bever.nl
- Address: `reduck/bever.nl/list_deals`
- Updated: 2026-12-30 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bever.nl/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bever.nl/list_deals
```

## Input

- `tab` (string, optional): The id of a section from tabs ("dames", "heren/jassen"). Omit for the whole Sale.
- `page` (integer, optional): The result page, from 0.

## Output

- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string | null, optional)
- `url` (string, optional)
- `page` (integer, optional)
- `total_pages` (integer | null, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List Bever sale deals" do?

The reduced products of bever.nl's Sale, one page at a time (about 50), each with its price, the price before the discount and the discount, plus the sale sections of the site's menu (women, men, kids, shoes, backpacks, activities…) in tabs. Pass a tab id to read that section only; without it, the whole Sale. An empty list means the section has no product now.

### How do I automatically list Bever sale deals on bever.nl?

Ask an AI agent connected to Reduck to run reduck/bever.nl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bever.nl/list_deals

### Is there a bever.nl API to list Bever sale deals?

You do not need one. "List Bever sale deals" drives the real bever.nl pages in a browser, so it works whether or not bever.nl offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, total_pages, total_results.

### Do I need to be logged in to bever.nl?

No. It only uses pages of bever.nl that are reachable without signing in.

### Does it change anything on bever.nl, or only read data?

It only reads. It looks things up on bever.nl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bever.nl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bever.nl/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bever.nl/list_deals
