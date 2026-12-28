# List Cult Beauty UK deals

Automatically list Cult Beauty UK deals on cultbeauty.co.uk. List the reduced products of cultbeauty.co.uk's sale, one page at a time: each product's id, URL, name, brand, sale price and the recommended retail price it is reduced from, in GBP, picture, rating, review count, offer badge and sizes. Returns the sale's sections (skincare, makeup, haircare, perfume, body care, tools, offers) in tabs; pass a tab's id as tab to read that section only, else the whole sale is read. Pass next_cursor back as cursor for the next page; it is null on the last page. A product without a reduction of its own can appear in an offers section; its list_price is null.

- Site: cultbeauty.co.uk
- Address: `reduck/cultbeauty.co.uk/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cultbeauty.co.uk/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cultbeauty.co.uk/list_deals
```

## Input

- `tab` (string, optional): A section of the sale, by its id from tabs (for example sale/skin-care). Omit for the whole sale.
- `sort` (string, optional): The order, as the site's sort menu offers it. Omit for the default (popularity).
- `cursor` (integer, optional): next_cursor of the previous page; 1 for the first.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_cursor` (integer | null, required)
- `tab` (string | null, optional)
- `title` (string | null, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List Cult Beauty UK deals" do?

List the reduced products of cultbeauty.co.uk's sale, one page at a time: each product's id, URL, name, brand, sale price and the recommended retail price it is reduced from, in GBP, picture, rating, review count, offer badge and sizes. Returns the sale's sections (skincare, makeup, haircare, perfume, body care, tools, offers) in tabs; pass a tab's id as tab to read that section only, else the whole sale is read. Pass next_cursor back as cursor for the next page; it is null on the last page. A product without a reduction of its own can appear in an offers section; its list_price is null.

### How do I automatically list Cult Beauty UK deals on cultbeauty.co.uk?

Ask an AI agent connected to Reduck to run reduck/cultbeauty.co.uk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cultbeauty.co.uk/list_deals

### Is there a cultbeauty.co.uk API to list Cult Beauty UK deals?

You do not need one. "List Cult Beauty UK deals" drives the real cultbeauty.co.uk pages in a browser, so it works whether or not cultbeauty.co.uk offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor.

### What does it return?

It returns tab, url, tabs, deals, title, next_cursor, total_results.

### Do I need to be logged in to cultbeauty.co.uk?

No. It only uses pages of cultbeauty.co.uk that are reachable without signing in.

### Does it change anything on cultbeauty.co.uk, or only read data?

It only reads. It looks things up on cultbeauty.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cultbeauty.co.uk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cultbeauty.co.uk/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cultbeauty.co.uk/list_deals
