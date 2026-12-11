# List H&M deals

Automatically list H&M deals on hm.com. List the products of a deals page of an H&M shop (France, United States or Germany, chosen with market), one page of about 36 at a time: product id, name, brand, link, price now and regular price with their currency and as the page writes them, discount badge, promotion and marketing markers, lowest price of the last 30 days when shown, image, colors, and sizes with their variant ids and stock. Also returns the deals pages of the shop's menu (sale by department and category, or a deal such as a multi-buy offer): pass one as deal_page; without it, the first deals page of the menu is read. The deals pages change with the shop's campaigns, and a shop can have none: then deal_pages and items are empty. Page through with page until has_next_page is false. A path that is not a product list of the shop fails with an error that says so.

- Site: hm.com
- Address: `reduck/hm.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/hm.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/hm.com/list_deals
```

## Input

- `page` (integer, optional): Result page, 1-based, of about 36 products. Stop when has_next_page is false.
- `market` (string, optional): The H&M shop: fr_fr (France, EUR), en_us (United States, USD) or de_de (Germany, EUR).
- `deal_page` (string, optional): Path of one deals page of the shop, from deal_pages of an earlier call, for example /en_us/women/sale/dresses.html. Omit it for the first deals page of the shop's menu.

## Output

- `page` (integer, required): The result page read.
- `items` (array, required): The products of the page, in the shop's order.
- `market` (string, required): The shop read.
- `currency` (string | null, required): Currency code of the prices (EUR or USD).
- `deal_page` (string | null, required): Path of the deals page read; null when the shop's menu has no deals page.
- `deal_pages` (array, required): The deals pages of the shop's menu, in menu order: pass a path as deal_page.
- `has_next_page` (boolean, required): True when a next result page exists.
- `heading` (string | null, optional): Heading of the deals page, as the shop writes it.
- `total_pages` (integer | null, optional): Number of result pages.
- `total_results` (integer | null, optional): Number of products on the deals page, all pages together.

## FAQ

### What does "List H&M deals" do?

List the products of a deals page of an H&M shop (France, United States or Germany, chosen with market), one page of about 36 at a time: product id, name, brand, link, price now and regular price with their currency and as the page writes them, discount badge, promotion and marketing markers, lowest price of the last 30 days when shown, image, colors, and sizes with their variant ids and stock. Also returns the deals pages of the shop's menu (sale by department and category, or a deal such as a multi-buy offer): pass one as deal_page; without it, the first deals page of the menu is read. The deals pages change with the shop's campaigns, and a shop can have none: then deal_pages and items are empty. Page through with page until has_next_page is false. A path that is not a product list of the shop fails with an error that says so.

### How do I automatically list H&M deals on hm.com?

Ask an AI agent connected to Reduck to run reduck/hm.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hm.com/list_deals

### Is there a hm.com API to list H&M deals?

You do not need one. "List H&M deals" drives the real hm.com pages in a browser, so it works whether or not hm.com offers an API for this.

### What information do I need to provide?

Optional: page, market, deal_page.

### What does it return?

It returns page, items, market, heading, currency, deal_page, deal_pages, total_pages, has_next_page, total_results.

### Do I need to be logged in to hm.com?

No. It only uses pages of hm.com that are reachable without signing in.

### Does it change anything on hm.com, or only read data?

It only reads. It looks things up on hm.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/hm.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hm.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/hm.com/list_deals
