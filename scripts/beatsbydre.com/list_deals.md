# List Beats by Dre US deals

Automatically list Beats by Dre US deals on beatsbydre.com. List the products on sale on Beats by Dre's US site (www.beatsbydre.com), from its special offers page (the page its menu calls Special Offers and Gift Guide). Returns the deals pages in tabs, the number of products the page shows, and the products the page marks as on sale, with name, SKU, URL, price and price before the discount in USD, label and picture. When the site runs no sale (every product at its regular price), deals is empty and products_on_page still counts what the page shows.

- Site: beatsbydre.com
- Address: `reduck/beatsbydre.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/beatsbydre.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/beatsbydre.com/list_deals
```

## Input

- `tab` (string, optional): A deals page by its id from tabs. Omit for the special offers page.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required): Products the page marks as on sale, in page order.
- `products_on_page` (integer, required): Products the page shows, on sale or not.
- `title` (string | null, optional)

## FAQ

### What does "List Beats by Dre US deals" do?

List the products on sale on Beats by Dre's US site (www.beatsbydre.com), from its special offers page (the page its menu calls Special Offers and Gift Guide). Returns the deals pages in tabs, the number of products the page shows, and the products the page marks as on sale, with name, SKU, URL, price and price before the discount in USD, label and picture. When the site runs no sale (every product at its regular price), deals is empty and products_on_page still counts what the page shows.

### How do I automatically list Beats by Dre US deals on beatsbydre.com?

Ask an AI agent connected to Reduck to run reduck/beatsbydre.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/beatsbydre.com/list_deals

### Is there a beatsbydre.com API to list Beats by Dre US deals?

You do not need one. "List Beats by Dre US deals" drives the real beatsbydre.com pages in a browser, so it works whether or not beatsbydre.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals, title, products_on_page.

### Do I need to be logged in to beatsbydre.com?

No. It only uses pages of beatsbydre.com that are reachable without signing in.

### Does it change anything on beatsbydre.com, or only read data?

It only reads. It looks things up on beatsbydre.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/beatsbydre.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/beatsbydre.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/beatsbydre.com/list_deals
