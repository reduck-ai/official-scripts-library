# List Depop deals

Automatically list Depop deals on depop.com. List the reduced listings of Depop's US Sale pages: the first page (about 20 to 24, fewer with limit) of one tab of the Sale menu (women's sale, men's sale, their categories, under a price), each with its price, price before the discount and discount percentage, currency and whether the price includes Depop's marketplace fee, brand line, the seller's description, sizes, condition code, colours, location, likes, pictures, and the id, slug and URL Get Depop product takes. Without tab, reads the first tab of the menu (all women's sale today). Returns the menu's tabs, each with the id to pass back as tab, its label and section, as the site lists them today; they change with Depop's menu. A tab the menu does not list is refused. Depop refuses some datacenter addresses: run it on a cloud browser with a US address (browser "cloud", country "US"). When Depop refuses the browser, the run fails with cause "blocked": run it again on another browser.

- Site: depop.com
- Address: `reduck/depop.com/list_deals`
- Updated: 2026-12-16 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/depop.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/depop.com/list_deals
```

## Input

- `tab` (string, optional): A tab of Depop's Sale menu, by its id from tabs (for example /category/mens/?isDiscounted=true). Omit for the menu's first tab.
- `limit` (integer, optional): How many deals to return, at most 24: the first page of the tab.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `has_more` (boolean, required)
- `total_count` (integer | null, required): The count of listings Depop states for the tab.

## FAQ

### What does "List Depop deals" do?

List the reduced listings of Depop's US Sale pages: the first page (about 20 to 24, fewer with limit) of one tab of the Sale menu (women's sale, men's sale, their categories, under a price), each with its price, price before the discount and discount percentage, currency and whether the price includes Depop's marketplace fee, brand line, the seller's description, sizes, condition code, colours, location, likes, pictures, and the id, slug and URL Get Depop product takes. Without tab, reads the first tab of the menu (all women's sale today). Returns the menu's tabs, each with the id to pass back as tab, its label and section, as the site lists them today; they change with Depop's menu. A tab the menu does not list is refused. Depop refuses some datacenter addresses: run it on a cloud browser with a US address (browser "cloud", country "US"). When Depop refuses the browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically list Depop deals on depop.com?

Ask an AI agent connected to Reduck to run reduck/depop.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/depop.com/list_deals

### Is there a depop.com API to list Depop deals?

You do not need one. "List Depop deals" drives the real depop.com pages in a browser, so it works whether or not depop.com offers an API for this.

### What information do I need to provide?

Optional: tab, limit.

### What does it return?

It returns tab, url, tabs, deals, has_more, total_count.

### Do I need to be logged in to depop.com?

No. It only uses pages of depop.com that are reachable without signing in.

### Does it change anything on depop.com, or only read data?

It only reads. It looks things up on depop.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/depop.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/depop.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/depop.com/list_deals
