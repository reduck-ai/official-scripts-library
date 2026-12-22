# List Decathlon India deals

Automatically list Decathlon India deals on decathlon.in. List the products of a deals page of Decathlon India (decathlon.in, prices in Indian rupees), 20 at a time, in the site's order or a sort it offers. The default is the first sale page of the site's menu (Clearance). tabs lists the sale pages the menu links, and tab reads one of them by its id. Each deal has its id and link (Get Decathlon India product takes either), name, brand, picture, price, MRP and discount, badges such as clearance, rating, review count, whether it is in stock and the other colours of the model. Pass next_cursor back as cursor for the next page; it is null on the last page. A tab that does not exist is refused with an error that says so. A sale page with no product today gives an empty list.

- Site: decathlon.in
- Address: `reduck/decathlon.in/list_deals`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decathlon.in/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decathlon.in/list_deals
```

## Input

- `tab` (string, optional): A tab id from tabs. Default: the first sale page of the site's menu (Clearance).
- `sort` (string, optional): A sort id from sort_options, such as dsi_pim_migration_sort discount.
- `cursor` (string, optional): next_cursor of the previous page.

## Output

- `deals` (array, required)
- `tab` (string, optional)
- `page` (integer, optional)
- `tabs` (array, optional)
- `tab_url` (string | null, optional)
- `currency` (string, optional)
- `tab_name` (string | null, optional)
- `page_count` (integer | null, optional)
- `next_cursor` (string | null, optional)
- `sort_options` (array, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List Decathlon India deals" do?

List the products of a deals page of Decathlon India (decathlon.in, prices in Indian rupees), 20 at a time, in the site's order or a sort it offers. The default is the first sale page of the site's menu (Clearance). tabs lists the sale pages the menu links, and tab reads one of them by its id. Each deal has its id and link (Get Decathlon India product takes either), name, brand, picture, price, MRP and discount, badges such as clearance, rating, review count, whether it is in stock and the other colours of the model. Pass next_cursor back as cursor for the next page; it is null on the last page. A tab that does not exist is refused with an error that says so. A sale page with no product today gives an empty list.

### How do I automatically list Decathlon India deals on decathlon.in?

Ask an AI agent connected to Reduck to run reduck/decathlon.in/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.in/list_deals

### Is there a decathlon.in API to list Decathlon India deals?

You do not need one. "List Decathlon India deals" drives the real decathlon.in pages in a browser, so it works whether or not decathlon.in offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor.

### What does it return?

It returns tab, page, tabs, deals, tab_url, currency, tab_name, page_count, next_cursor, sort_options, total_results.

### Do I need to be logged in to decathlon.in?

No. It only uses pages of decathlon.in that are reachable without signing in.

### Does it change anything on decathlon.in, or only read data?

It only reads. It looks things up on decathlon.in and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decathlon.in/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.in/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decathlon.in/list_deals
