# List ViewSonic US outlet deals

Automatically list ViewSonic US outlet deals on viewsonic.com. List the products of the ViewSonic US Outlet Store (viewsonic.com/us/outlet, certified refurbished monitors, projectors and accessories), one page of the store's listing at a time: each product's name, URL, picture, price, price before discount when the listing shows one, and its stock or buy button. Returns the outlet's sections in tabs (all, monitors, projectors, accessories); pass a tab id to read one section, and page for the next page. total and has_next_page say how far the listing goes.

- Site: viewsonic.com
- Address: `reduck/viewsonic.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/viewsonic.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/viewsonic.com/list_deals
```

## Input

- `tab` (string, optional): A section of the outlet, by its id from tabs: shop (every outlet product, the default), monitors, projectors or accessories.
- `page` (integer, optional): The page of the listing, from 1. has_next_page says when to stop.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `total` (integer | null, optional): The count the listing states.

## FAQ

### What does "List ViewSonic US outlet deals" do?

List the products of the ViewSonic US Outlet Store (viewsonic.com/us/outlet, certified refurbished monitors, projectors and accessories), one page of the store's listing at a time: each product's name, URL, picture, price, price before discount when the listing shows one, and its stock or buy button. Returns the outlet's sections in tabs (all, monitors, projectors, accessories); pass a tab id to read one section, and page for the next page. total and has_next_page say how far the listing goes.

### How do I automatically list ViewSonic US outlet deals on viewsonic.com?

Ask an AI agent connected to Reduck to run reduck/viewsonic.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/viewsonic.com/list_deals

### Is there a viewsonic.com API to list ViewSonic US outlet deals?

You do not need one. "List ViewSonic US outlet deals" drives the real viewsonic.com pages in a browser, so it works whether or not viewsonic.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, total, has_next_page.

### Do I need to be logged in to viewsonic.com?

No. It only uses pages of viewsonic.com that are reachable without signing in.

### Does it change anything on viewsonic.com, or only read data?

It only reads. It looks things up on viewsonic.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/viewsonic.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/viewsonic.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/viewsonic.com/list_deals
