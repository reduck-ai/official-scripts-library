# List digitec.ch deals

Automatically list digitec.ch deals on digitec.ch. List the products on digitec.ch's promotions page (Aktionen), 60 at a time in the site's order, or those of one promotion of that page: each product's id, name, brand, URL, price in CHF, the struck price and rebate when shown, badges, promotion stock, rating, review count, category and pictures. Also returns the promotions the page links to, in tabs: pass one id back as tab to read that promotion only. When digitec refuses this browser, the run fails with cause "blocked": run it again from another browser.

- Site: digitec.ch
- Address: `reduck/digitec.ch/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/digitec.ch/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/digitec.ch/list_deals
```

## Input

- `tab` (string, optional): A promotion by its id from tabs (e.g. promotion/smartphones-von-google-zum-aktionspreis-13189). Omit for the whole promotions page.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `total_count` (integer | null, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "List digitec.ch deals" do?

List the products on digitec.ch's promotions page (Aktionen), 60 at a time in the site's order, or those of one promotion of that page: each product's id, name, brand, URL, price in CHF, the struck price and rebate when shown, badges, promotion stock, rating, review count, category and pictures. Also returns the promotions the page links to, in tabs: pass one id back as tab to read that promotion only. When digitec refuses this browser, the run fails with cause "blocked": run it again from another browser.

### How do I automatically list digitec.ch deals on digitec.ch?

Ask an AI agent connected to Reduck to run reduck/digitec.ch/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/digitec.ch/list_deals

### Is there a digitec.ch API to list digitec.ch deals?

You do not need one. "List digitec.ch deals" drives the real digitec.ch pages in a browser, so it works whether or not digitec.ch offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals, currency, total_count, has_next_page.

### Do I need to be logged in to digitec.ch?

No. It only uses pages of digitec.ch that are reachable without signing in.

### Does it change anything on digitec.ch, or only read data?

It only reads. It looks things up on digitec.ch and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/digitec.ch/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/digitec.ch/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/digitec.ch/list_deals
