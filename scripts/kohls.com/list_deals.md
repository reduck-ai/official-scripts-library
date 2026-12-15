# List Kohl's deals

Automatically list Kohl's deals on kohls.com. List the products Kohls.com sells below their regular price, from the sale and clearance places of its menu (Sale & Clearance by default; Shop All Sale, Shop All Clearance, and each department's sale or clearance), 120 a page plus the sponsored ones Kohl's mixes in (marked). For each product: id, link, name, current price and its label (Sale, Clearance), regular price and its label (Reg., Orig.), the lower price with a coupon code when the card shows one, rating, review count, colors and picture, in US dollars. Returns the deals tabs of the menu (pass an id back as tab), the sorts the page offers (pass an id as sort, such as Percent Off), and the total count and pages. A tab the menu does not offer is refused. Pass a product link to Get Kohl's product for its stock and delivery.

- Site: kohls.com
- Address: `reduck/kohls.com/list_deals`
- Updated: 2026-12-14 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/kohls.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/kohls.com/list_deals
```

## Input

- `tab` (string, optional): A deals tab by its id from tabs, e.g. Promotions:Sale or Promotions:Clearance+Department:Shoes. Omit for the menu's Sale & Clearance page.
- `page` (integer, optional): Result page, 120 products each (plus sponsored ones).
- `sort` (string, optional): A sort by its id from sorts, e.g. 7 for Percent Off. Omit for the page's default (Featured).

## Output

- `tab` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `sorts` (array, optional)
- `tab_label` (string | null, optional)
- `total_pages` (integer | null, optional)
- `has_next_page` (boolean, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List Kohl's deals" do?

List the products Kohls.com sells below their regular price, from the sale and clearance places of its menu (Sale & Clearance by default; Shop All Sale, Shop All Clearance, and each department's sale or clearance), 120 a page plus the sponsored ones Kohl's mixes in (marked). For each product: id, link, name, current price and its label (Sale, Clearance), regular price and its label (Reg., Orig.), the lower price with a coupon code when the card shows one, rating, review count, colors and picture, in US dollars. Returns the deals tabs of the menu (pass an id back as tab), the sorts the page offers (pass an id as sort, such as Percent Off), and the total count and pages. A tab the menu does not offer is refused. Pass a product link to Get Kohl's product for its stock and delivery.

### How do I automatically list Kohl's deals on kohls.com?

Ask an AI agent connected to Reduck to run reduck/kohls.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/kohls.com/list_deals

### Is there a kohls.com API to list Kohl's deals?

You do not need one. "List Kohl's deals" drives the real kohls.com pages in a browser, so it works whether or not kohls.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, page, tabs, deals, sorts, tab_label, total_pages, has_next_page, total_results.

### Do I need to be logged in to kohls.com?

No. It only uses pages of kohls.com that are reachable without signing in.

### Does it change anything on kohls.com, or only read data?

It only reads. It looks things up on kohls.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/kohls.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/kohls.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/kohls.com/list_deals
