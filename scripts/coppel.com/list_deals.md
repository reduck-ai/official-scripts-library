# List Coppel deals

Automatically list Coppel deals on coppel.com. The deals of coppel.com (Mexico): the products of one of the deals pages of Coppel's Ofertas menu, 24 a page, each with its price and its price before the discount in MXN, and the deals pages the menu lists now in tabs (id and name, e.g. mejores-ofertas, outlet-de-zapatos). Without tab, reads the first deals page of the menu (Mejores Ofertas). A tab that is a landing page of banners rather than a product list (Outlet) fails with an error that says so.

- Site: coppel.com
- Address: `reduck/coppel.com/list_deals`
- Updated: 2026-12-21 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/coppel.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/coppel.com/list_deals
```

## Input

- `tab` (string, optional): The id of a deals page, from tabs of an earlier run, e.g. mejores-ofertas. Default: the first deals page of the menu.
- `page` (integer, optional): Result page, 24 products a page.

## Output

- `tab` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `url` (string, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List Coppel deals" do?

The deals of coppel.com (Mexico): the products of one of the deals pages of Coppel's Ofertas menu, 24 a page, each with its price and its price before the discount in MXN, and the deals pages the menu lists now in tabs (id and name, e.g. mejores-ofertas, outlet-de-zapatos). Without tab, reads the first deals page of the menu (Mejores Ofertas). A tab that is a landing page of banners rather than a product list (Outlet) fails with an error that says so.

### How do I automatically list Coppel deals on coppel.com?

Ask an AI agent connected to Reduck to run reduck/coppel.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coppel.com/list_deals

### Is there a coppel.com API to list Coppel deals?

You do not need one. "List Coppel deals" drives the real coppel.com pages in a browser, so it works whether or not coppel.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, has_next_page, total_results.

### Do I need to be logged in to coppel.com?

No. It only uses pages of coppel.com that are reachable without signing in.

### Does it change anything on coppel.com, or only read data?

It only reads. It looks things up on coppel.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/coppel.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coppel.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/coppel.com/list_deals
