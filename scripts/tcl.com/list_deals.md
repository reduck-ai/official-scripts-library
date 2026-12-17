# List TCL US store deals

Automatically list TCL US store deals on tcl.com. List the products the TCL US online store (us.tcl.com) sells below their regular price, one shop category at a time: TVs by default, or another category by its id from tabs (tablets, mobile, monitors, sound bars, appliances…). Each deal has the product id, title, series label, URL, image, the SKU and size shown on the card, its price and regular price with the store's labels, the savings badge, and every size with its own price and regular price. Products of the category that are not reduced are left out. Returns the store's categories in tabs. A category has pages: pass next_cursor back as cursor; it is null on the last page. An unknown category is refused.

- Site: tcl.com
- Address: `reduck/tcl.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/tcl.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/tcl.com/list_deals
```

## Input

- `tab` (string, optional): A category of the store, by its id from tabs (for example tv-for-sale, tablets-for-sale, monitors-for-sale, sound-bars-for-sale). Default: tv-for-sale, the store's TVs.
- `cursor` (integer, optional): next_cursor of the previous call; 0 for the first page of the category.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_cursor` (integer | null, required): Pass as cursor for the next page of the category; null on the last page.
- `tab_label` (string | null, optional): The category's title as the page writes it.
- `products_on_page` (integer, optional): Every product the page lists, reduced or not.

## FAQ

### What does "List TCL US store deals" do?

List the products the TCL US online store (us.tcl.com) sells below their regular price, one shop category at a time: TVs by default, or another category by its id from tabs (tablets, mobile, monitors, sound bars, appliances…). Each deal has the product id, title, series label, URL, image, the SKU and size shown on the card, its price and regular price with the store's labels, the savings badge, and every size with its own price and regular price. Products of the category that are not reduced are left out. Returns the store's categories in tabs. A category has pages: pass next_cursor back as cursor; it is null on the last page. An unknown category is refused.

### How do I automatically list TCL US store deals on tcl.com?

Ask an AI agent connected to Reduck to run reduck/tcl.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tcl.com/list_deals

### Is there a tcl.com API to list TCL US store deals?

You do not need one. "List TCL US store deals" drives the real tcl.com pages in a browser, so it works whether or not tcl.com offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, tab_label, next_cursor, products_on_page.

### Do I need to be logged in to tcl.com?

No. It only uses pages of tcl.com that are reachable without signing in.

### Does it change anything on tcl.com, or only read data?

It only reads. It looks things up on tcl.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/tcl.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tcl.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/tcl.com/list_deals
