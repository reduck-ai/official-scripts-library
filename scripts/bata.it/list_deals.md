# List Bata Italy deals

Automatically list Bata Italy deals on bata.it. The reduced products of the Italian Bata store (bata.it, served from bata.com/it), from its sale section, 24 a page: each with name, brand, url, price, list_price (struck-through price), discount, promotion, colors and images. tabs lists the sale sections the site's menu links to (all, donna, uomo, bambini), each with its id and its name: pass an id as tab to read that section only. Without tab, the whole sale section is read. When Bata refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: bata.it
- Address: `reduck/bata.it/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bata.it/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bata.it/list_deals
```

## Input

- `tab` (string, optional): A tab id from tabs (e.g. donna, uomo, bambini). Default: the whole sale section.
- `page` (integer, optional): Page, 24 products a page. has_next_page says when to stop.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string | null, required)
- `has_next_page` (boolean, required)
- `title` (string | null, optional)

## FAQ

### What does "List Bata Italy deals" do?

The reduced products of the Italian Bata store (bata.it, served from bata.com/it), from its sale section, 24 a page: each with name, brand, url, price, list_price (struck-through price), discount, promotion, colors and images. tabs lists the sale sections the site's menu links to (all, donna, uomo, bambini), each with its id and its name: pass an id as tab to read that section only. Without tab, the whole sale section is read. When Bata refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically list Bata Italy deals on bata.it?

Ask an AI agent connected to Reduck to run reduck/bata.it/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bata.it/list_deals

### Is there a bata.it API to list Bata Italy deals?

You do not need one. "List Bata Italy deals" drives the real bata.it pages in a browser, so it works whether or not bata.it offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, title, currency, has_next_page.

### Do I need to be logged in to bata.it?

No. It only uses pages of bata.it that are reachable without signing in.

### Does it change anything on bata.it, or only read data?

It only reads. It looks things up on bata.it and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bata.it/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bata.it/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bata.it/list_deals
