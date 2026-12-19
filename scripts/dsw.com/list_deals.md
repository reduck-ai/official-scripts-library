# List DSW deals

Automatically list DSW deals on dsw.com. List the products of DSW's Clearance page (dsw.com, US), the first 60 in page order: each product's id, URL, name, brand, clearance price and the top of its price range, original price when the card shows it, the card's price text and promotion line, picture, colors, rating and review count. Returns the total count and the deals pages found in the site's menu as tabs; pass a tab's id to read it. Prices are in US dollars. When DSW refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: dsw.com
- Address: `reduck/dsw.com/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dsw.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dsw.com/list_deals
```

## Input

- `tab` (string, optional): A deals page by its id from tabs, e.g. clearance.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `total_results` (integer, required)
- `title` (string | null, optional)

## FAQ

### What does "List DSW deals" do?

List the products of DSW's Clearance page (dsw.com, US), the first 60 in page order: each product's id, URL, name, brand, clearance price and the top of its price range, original price when the card shows it, the card's price text and promotion line, picture, colors, rating and review count. Returns the total count and the deals pages found in the site's menu as tabs; pass a tab's id to read it. Prices are in US dollars. When DSW refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically list DSW deals on dsw.com?

Ask an AI agent connected to Reduck to run reduck/dsw.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dsw.com/list_deals

### Is there a dsw.com API to list DSW deals?

You do not need one. "List DSW deals" drives the real dsw.com pages in a browser, so it works whether or not dsw.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals, title, currency, total_results.

### Do I need to be logged in to dsw.com?

No. It only uses pages of dsw.com that are reachable without signing in.

### Does it change anything on dsw.com, or only read data?

It only reads. It looks things up on dsw.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dsw.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dsw.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dsw.com/list_deals
