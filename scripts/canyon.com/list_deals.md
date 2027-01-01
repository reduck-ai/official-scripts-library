# List Canyon deals

Automatically list Canyon deals on canyon.com. The products of canyon.com's Factory Outlet (German store, de-de), its deals page: reduced bikes, used and refurbished bikes, previous-year models and gear, 48 a page, each with id, name, url, price, struck-through list_price, savings line, badges and image. tabs lists the outlet's sections (Rennrad, Gebraucht, Vorjahresmodelle...) by id; pass one as tab to read that section only. Prices in euros.

- Site: canyon.com
- Address: `reduck/canyon.com/list_deals`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/canyon.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/canyon.com/list_deals
```

## Input

- `tab` (string, optional): A section id from tabs, e.g. "rennrad", "gebraucht" or "vorjahresmodelle". Default: the whole outlet.
- `page` (integer, optional): Result page, 48 products a page.

## Output

- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `tab` (string | null, optional)

## FAQ

### What does "List Canyon deals" do?

The products of canyon.com's Factory Outlet (German store, de-de), its deals page: reduced bikes, used and refurbished bikes, previous-year models and gear, 48 a page, each with id, name, url, price, struck-through list_price, savings line, badges and image. tabs lists the outlet's sections (Rennrad, Gebraucht, Vorjahresmodelle...) by id; pass one as tab to read that section only. Prices in euros.

### How do I automatically list Canyon deals on canyon.com?

Ask an AI agent connected to Reduck to run reduck/canyon.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/canyon.com/list_deals

### Is there a canyon.com API to list Canyon deals?

You do not need one. "List Canyon deals" drives the real canyon.com pages in a browser, so it works whether or not canyon.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, has_next_page.

### Do I need to be logged in to canyon.com?

No. It only uses pages of canyon.com that are reachable without signing in.

### Does it change anything on canyon.com, or only read data?

It only reads. It looks things up on canyon.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/canyon.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/canyon.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/canyon.com/list_deals
