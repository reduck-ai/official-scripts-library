# List Beliani.be deals

Automatically list Beliani.be deals on beliani.be. List the reduced products of the Belgian Beliani shop (beliani.be, in Dutch) from its sale pages ("Woonkamer aanbiedingen", "Lampen aanbiedingen"…). tabs lists the sale pages of the shop's menu, each with an id; pass one as tab to read that page, else the first of the menu is read. Returns the sale page's product count and the products it draws first, each with name, URL, price and struck-through price in euros, pictures, stars and review count, stock line, badge, colours and sizes. complete is false when the page counts more products than it draws. When Beliani refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: beliani.be
- Address: `reduck/beliani.be/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/beliani.be/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/beliani.be/list_deals
```

## Input

- `tab` (string, optional): A sale page by its id from tabs, for example woonkamer-aanbiedingen. Omit for the first sale page of the menu.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `total` (integer | null, optional): The product count of the sale page, as its title gives it.
- `complete` (boolean | null, optional): False when the page counts more products than it drew: Beliani loads the rest as the shopper scrolls.

## FAQ

### What does "List Beliani.be deals" do?

List the reduced products of the Belgian Beliani shop (beliani.be, in Dutch) from its sale pages ("Woonkamer aanbiedingen", "Lampen aanbiedingen"…). tabs lists the sale pages of the shop's menu, each with an id; pass one as tab to read that page, else the first of the menu is read. Returns the sale page's product count and the products it draws first, each with name, URL, price and struck-through price in euros, pictures, stars and review count, stock line, badge, colours and sizes. complete is false when the page counts more products than it draws. When Beliani refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically list Beliani.be deals on beliani.be?

Ask an AI agent connected to Reduck to run reduck/beliani.be/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/beliani.be/list_deals

### Is there a beliani.be API to list Beliani.be deals?

You do not need one. "List Beliani.be deals" drives the real beliani.be pages in a browser, so it works whether or not beliani.be offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals, total, complete, currency.

### Do I need to be logged in to beliani.be?

No. It only uses pages of beliani.be that are reachable without signing in.

### Does it change anything on beliani.be, or only read data?

It only reads. It looks things up on beliani.be and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/beliani.be/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/beliani.be/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/beliani.be/list_deals
