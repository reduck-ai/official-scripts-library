# List AUTODOC Spain deals

Automatically list AUTODOC Spain deals on autodoc.es. The current offers of autodoc.es (AUTODOC Spain, its "Ofertas %" page): the promotions it lists, in tabs, and the reduced products of one of them, with price, recommended retail price and discount in EUR, pictures, rating and seller line. Without tab, reads the first promotion. Promotions change with each sale: take a tab id from tabs. 20 products a page.

- Site: autodoc.es
- Address: `reduck/autodoc.es/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/autodoc.es/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/autodoc.es/list_deals
```

## Input

- `tab` (string, optional): The id of a promotion from tabs ("1", "2", ...). Default: the first one.
- `page` (integer, optional)

## Output

- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string, optional)
- `page` (integer, optional)
- `currency` (string, optional)
- `has_next_page` (boolean, optional)

## FAQ

### What does "List AUTODOC Spain deals" do?

The current offers of autodoc.es (AUTODOC Spain, its "Ofertas %" page): the promotions it lists, in tabs, and the reduced products of one of them, with price, recommended retail price and discount in EUR, pictures, rating and seller line. Without tab, reads the first promotion. Promotions change with each sale: take a tab id from tabs. 20 products a page.

### How do I automatically list AUTODOC Spain deals on autodoc.es?

Ask an AI agent connected to Reduck to run reduck/autodoc.es/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autodoc.es/list_deals

### Is there a autodoc.es API to list AUTODOC Spain deals?

You do not need one. "List AUTODOC Spain deals" drives the real autodoc.es pages in a browser, so it works whether or not autodoc.es offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, page, tabs, deals, currency, has_next_page.

### Do I need to be logged in to autodoc.es?

No. It only uses pages of autodoc.es that are reachable without signing in.

### Does it change anything on autodoc.es, or only read data?

It only reads. It looks things up on autodoc.es and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/autodoc.es/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autodoc.es/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/autodoc.es/list_deals
