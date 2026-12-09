# List Denon deals

Automatically list Denon deals on denon.com. List the reduced products of the Denon US store (denon.com/en-us), 18 at a time: its Outlet page by default, or its Sale or Denon Certified Refurbished page, by the id from tabs. Each deal has its product id, title, tagline, URL, image, price and the MSRP it is reduced from, with the badge the store shows ("Sale", "Refurbished"). Optional: the page's Product Type filter (a name from product_types, for example "AV Receivers"). Pass next_cursor back as cursor for the next products; it is null on the last page. Also returns the deals pages of the store's Outlet menu in tabs, and the product count the page shows.

- Site: denon.com
- Address: `reduck/denon.com/list_deals`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/denon.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/denon.com/list_deals
```

## Input

- `tab` (string, optional): A deals page of the store, by its id from tabs: outlet (all reduced and refurbished products), sale, or denon-certified-refurbished. Omit for outlet.
- `cursor` (integer, optional): next_cursor of the previous call, for the next 18 products; 0 for the first.
- `product_type` (string, optional): The Product Type filter of the page, by a name from product_types (for example "AV Receivers", "Soundbars"). Case is ignored. Omit for every type.

## Output

- `tab` (string, required): The id of the deals page read.
- `url` (string, required): The URL of the deals page read.
- `tabs` (array, required): The deals pages of the store's Outlet menu.
- `deals` (array, required)
- `next_cursor` (integer | null, required): Pass it back as cursor for the next products; null on the last page.
- `product_types` (array, required): The values of the page's Product Type filter.
- `tab_label` (string | null, optional): The heading of the deals page, for example "Sale".
- `total_count` (integer | null, optional): The number of products the page says it has, with the product type filter when one is applied.
- `product_type` (string | null, optional): The product type filter applied, as the page writes it, or null.

## FAQ

### What does "List Denon deals" do?

List the reduced products of the Denon US store (denon.com/en-us), 18 at a time: its Outlet page by default, or its Sale or Denon Certified Refurbished page, by the id from tabs. Each deal has its product id, title, tagline, URL, image, price and the MSRP it is reduced from, with the badge the store shows ("Sale", "Refurbished"). Optional: the page's Product Type filter (a name from product_types, for example "AV Receivers"). Pass next_cursor back as cursor for the next products; it is null on the last page. Also returns the deals pages of the store's Outlet menu in tabs, and the product count the page shows.

### How do I automatically list Denon deals on denon.com?

Ask an AI agent connected to Reduck to run reduck/denon.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/denon.com/list_deals

### Is there a denon.com API to list Denon deals?

You do not need one. "List Denon deals" drives the real denon.com pages in a browser, so it works whether or not denon.com offers an API for this.

### What information do I need to provide?

Optional: tab, cursor, product_type.

### What does it return?

It returns tab, url, tabs, deals, tab_label, next_cursor, total_count, product_type, product_types.

### Do I need to be logged in to denon.com?

No. It only uses pages of denon.com that are reachable without signing in.

### Does it change anything on denon.com, or only read data?

It only reads. It looks things up on denon.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/denon.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/denon.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/denon.com/list_deals
