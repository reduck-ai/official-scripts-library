# List Athleta deals

Automatically list Athleta deals on athleta.gap.com. List the products on sale in the Athleta US store (athleta.gap.com), from its Sale pages, one page of up to 30 at a time as the site lists them: for each color on sale, the product id, color id, name, link, sale price and the regular price it strikes through in US dollars, percent off, the offer shown on the card (for example "Extra 40% Off at Checkout"), badges, rating, review count and picture. Without tab, reads All Sale; pass a tab id from tabs (for example Sale Bottoms, New Markdowns) to read that page only. Returns the tabs of the Sale menu, the page, the page count and whether a next page exists. A page past the last one returns an empty list. Pass productId or url to Get Athleta product for the sizes and the shipping line.

- Site: athleta.gap.com
- Address: `reduck/athleta.gap.com/list_deals`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/athleta.gap.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/athleta.gap.com/list_deals
```

## Input

- `tab` (string, optional): The id of a Sale page, from tabs of an earlier call (for example 50000 for Sale Bottoms). Omit for All Sale.
- `page` (integer, optional): Page of results, 30 products a page, starting at 1. Stop when hasNextPage is false.

## Output

- `tab` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `tabName` (string | null, required)
- `totalPages` (integer | null, required)
- `hasNextPage` (boolean, required)

## FAQ

### What does "List Athleta deals" do?

List the products on sale in the Athleta US store (athleta.gap.com), from its Sale pages, one page of up to 30 at a time as the site lists them: for each color on sale, the product id, color id, name, link, sale price and the regular price it strikes through in US dollars, percent off, the offer shown on the card (for example "Extra 40% Off at Checkout"), badges, rating, review count and picture. Without tab, reads All Sale; pass a tab id from tabs (for example Sale Bottoms, New Markdowns) to read that page only. Returns the tabs of the Sale menu, the page, the page count and whether a next page exists. A page past the last one returns an empty list. Pass productId or url to Get Athleta product for the sizes and the shipping line.

### How do I automatically list Athleta deals on athleta.gap.com?

Ask an AI agent connected to Reduck to run reduck/athleta.gap.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/athleta.gap.com/list_deals

### Is there a athleta.gap.com API to list Athleta deals?

You do not need one. "List Athleta deals" drives the real athleta.gap.com pages in a browser, so it works whether or not athleta.gap.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, page, tabs, deals, tabName, totalPages, hasNextPage.

### Do I need to be logged in to athleta.gap.com?

No. It only uses pages of athleta.gap.com that are reachable without signing in.

### Does it change anything on athleta.gap.com, or only read data?

It only reads. It looks things up on athleta.gap.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/athleta.gap.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/athleta.gap.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/athleta.gap.com/list_deals
