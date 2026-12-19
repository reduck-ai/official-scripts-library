# List Bazzar.hr deals

Automatically list Bazzar.hr deals on bazzar.hr. List the reduced products of the Croatian marketplace Bazzar.hr, from its deals page (Popusti i akcije), 48 a page: each deal's id, name, URL, brand, deal price and price before the discount (numbers and text, EUR), discount badge (e.g. "-20%"), other badges, sizes on the card, rating, review count and images. A few cards of the deals grid show no price before the discount: their list_price is null. Returns the page's tabs, the categories of reduced products with their counts: pass a tab's id as tab to list the deals of that category only (its own tabs are its sub-categories). total_deals is the count the page states, null in a tab, which states none; pass next_page back as page until it is null. A deal card shows no stock or delivery line: availability, delivery, shipping_price and condition are null, and Get Bazzar.hr product gives them. When Bazzar.hr refuses the browser, the run fails with cause "blocked": run it again on another browser.

- Site: bazzar.hr
- Address: `reduck/bazzar.hr/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bazzar.hr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bazzar.hr/list_deals
```

## Input

- `tab` (string, optional): A category of reduced products, by its id from tabs (e.g. "274" for Kućanski aparati). Omit for the whole deals page.
- `page` (integer, optional): Page of 48 deals: next_page of the previous call.

## Output

- `tab` (string | null, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `next_page` (integer | null, required)
- `total_deals` (integer | null, required): The count of reduced products the page states. Null when it states none.

## FAQ

### What does "List Bazzar.hr deals" do?

List the reduced products of the Croatian marketplace Bazzar.hr, from its deals page (Popusti i akcije), 48 a page: each deal's id, name, URL, brand, deal price and price before the discount (numbers and text, EUR), discount badge (e.g. "-20%"), other badges, sizes on the card, rating, review count and images. A few cards of the deals grid show no price before the discount: their list_price is null. Returns the page's tabs, the categories of reduced products with their counts: pass a tab's id as tab to list the deals of that category only (its own tabs are its sub-categories). total_deals is the count the page states, null in a tab, which states none; pass next_page back as page until it is null. A deal card shows no stock or delivery line: availability, delivery, shipping_price and condition are null, and Get Bazzar.hr product gives them. When Bazzar.hr refuses the browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically list Bazzar.hr deals on bazzar.hr?

Ask an AI agent connected to Reduck to run reduck/bazzar.hr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bazzar.hr/list_deals

### Is there a bazzar.hr API to list Bazzar.hr deals?

You do not need one. "List Bazzar.hr deals" drives the real bazzar.hr pages in a browser, so it works whether or not bazzar.hr offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, tabs, deals, currency, next_page, total_deals.

### Do I need to be logged in to bazzar.hr?

No. It only uses pages of bazzar.hr that are reachable without signing in.

### Does it change anything on bazzar.hr, or only read data?

It only reads. It looks things up on bazzar.hr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bazzar.hr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bazzar.hr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bazzar.hr/list_deals
