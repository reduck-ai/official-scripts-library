# List Framework US outlet deals

Automatically list Framework US outlet deals on frame.work. List the products of the Framework US Outlet (marketplace filtered to refurbished, factory seconds and last-gen items): each product with SKU, name, link, picture, price in USD as the page shows it, price before discount when the card shows one, stock status and the outlet type. Optional tab: one outlet type from tabs. Callers must run it on a managed browser with a proxy in the United States (browser "cloud", country "US"): from other countries the site serves another store.

- Site: frame.work
- Address: `reduck/frame.work/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/frame.work/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/frame.work/list_deals
```

## Input

- `tab` (string, optional): One outlet type, by its id from tabs (e.g. Refurbished, Last gen, Factory seconds). Omit for every outlet type.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string | null, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List Framework US outlet deals" do?

List the products of the Framework US Outlet (marketplace filtered to refurbished, factory seconds and last-gen items): each product with SKU, name, link, picture, price in USD as the page shows it, price before discount when the card shows one, stock status and the outlet type. Optional tab: one outlet type from tabs. Callers must run it on a managed browser with a proxy in the United States (browser "cloud", country "US"): from other countries the site serves another store.

### How do I automatically list Framework US outlet deals on frame.work?

Ask an AI agent connected to Reduck to run reduck/frame.work/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/frame.work/list_deals

### Is there a frame.work API to list Framework US outlet deals?

You do not need one. "List Framework US outlet deals" drives the real frame.work pages in a browser, so it works whether or not frame.work offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals, total_results.

### Do I need to be logged in to frame.work?

No. It only uses pages of frame.work that are reachable without signing in.

### Does it change anything on frame.work, or only read data?

It only reads. It looks things up on frame.work and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/frame.work/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/frame.work/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/frame.work/list_deals
