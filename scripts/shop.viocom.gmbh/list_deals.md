# VIOCOM Shop: list deals

Automatically list deals on shop.viocom.gmbh. Lists the products of one VIOCOM shop category (collection) that show a price before a discount, with their gross and net prices, and the categories of the shop menu in tabs. The shop has no sale page, so each category is a deals place. Run it on a managed browser with a proxy in Germany (browser: "cloud", country: "DE").

- Site: shop.viocom.gmbh
- Address: `reduck/shop.viocom.gmbh/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/shop.viocom.gmbh/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/shop.viocom.gmbh/list_deals
```

## Input

- `tab` (string, optional): The id of a category from `tabs` (a collection handle such as "laptops-notebooks"). Without it, the script reads the first category of the shop menu.
- `page` (integer, optional): The page of the category to read (24 products a page).

## Output

- `tab` (string, optional): The id of the category read.
- `page` (integer, optional): The page read.
- `tabs` (array, optional): The categories of the shop menu. Pass an id as `tab`.
- `deals` (array, optional): The products of the page that show a price before a discount.
- `tab_name` (string | null, optional): The heading of the category page.
- `page_count` (integer, optional): The number of pages of the category.
- `products_on_page` (integer, optional): The number of products on the page, with or without a discount.

## FAQ

### What does "VIOCOM Shop: list deals" do?

Lists the products of one VIOCOM shop category (collection) that show a price before a discount, with their gross and net prices, and the categories of the shop menu in tabs. The shop has no sale page, so each category is a deals place. Run it on a managed browser with a proxy in Germany (browser: "cloud", country: "DE").

### How do I automatically list deals on shop.viocom.gmbh?

Ask an AI agent connected to Reduck to run reduck/shop.viocom.gmbh/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shop.viocom.gmbh/list_deals

### Is there a shop.viocom.gmbh API to list deals?

You do not need one. "VIOCOM Shop: list deals" drives the real shop.viocom.gmbh pages in a browser, so it works whether or not shop.viocom.gmbh offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, page, tabs, deals, tab_name, page_count, products_on_page.

### Do I need to be logged in to shop.viocom.gmbh?

No. It only uses pages of shop.viocom.gmbh that are reachable without signing in.

### Does it change anything on shop.viocom.gmbh, or only read data?

It only reads. It looks things up on shop.viocom.gmbh and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/shop.viocom.gmbh/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shop.viocom.gmbh/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/shop.viocom.gmbh/list_deals
