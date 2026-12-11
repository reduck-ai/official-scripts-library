# List Epson US deals

Automatically list Epson US deals on epson.com. List the products on sale in the Epson US store (epson.com): the weekly deals page (named after the current event, such as Cyber Week Deals) by default, or a Certified ReNew (refurbished) listing of printers, projectors or scanners by its id from tabs. Each product has its SKU, title, URL, image, price and price before the discount with their labels as the page writes them, the promotion label and its details with dates, badge, rating, review count and cart button label. Returns the deals tabs found in the store menu. 30 products a page: pass next_page back as page; it is null on the last page. An unknown tab is refused with the list of tabs. When a place has no product today, deals is empty.

- Site: epson.com
- Address: `reduck/epson.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/epson.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/epson.com/list_deals
```

## Input

- `tab` (string, optional): A deals place of the store, by its id from tabs of an earlier call (for example weekly-b2c-us for the weekly deals, cc-printer for Certified ReNew printers). Omit for the store's weekly deals.
- `page` (integer, optional): Page of the listing, 0 for the first; pass next_page of the previous call. The store shows 30 products a page.

## Output

- `tab` (string, required): Id of the tab read.
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_page` (integer | null, required): Pass as page for the next page; null on the last page.
- `page` (integer, optional)
- `tab_label` (string | null, optional): Name of the tab in the store menu (for example Cyber Week Deals).
- `page_title` (string | null, optional): Heading of the listing page.
- `total_results` (integer | null, optional): Number of products in this tab, all pages.

## FAQ

### What does "List Epson US deals" do?

List the products on sale in the Epson US store (epson.com): the weekly deals page (named after the current event, such as Cyber Week Deals) by default, or a Certified ReNew (refurbished) listing of printers, projectors or scanners by its id from tabs. Each product has its SKU, title, URL, image, price and price before the discount with their labels as the page writes them, the promotion label and its details with dates, badge, rating, review count and cart button label. Returns the deals tabs found in the store menu. 30 products a page: pass next_page back as page; it is null on the last page. An unknown tab is refused with the list of tabs. When a place has no product today, deals is empty.

### How do I automatically list Epson US deals on epson.com?

Ask an AI agent connected to Reduck to run reduck/epson.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/epson.com/list_deals

### Is there a epson.com API to list Epson US deals?

You do not need one. "List Epson US deals" drives the real epson.com pages in a browser, so it works whether or not epson.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, next_page, tab_label, page_title, total_results.

### Do I need to be logged in to epson.com?

No. It only uses pages of epson.com that are reachable without signing in.

### Does it change anything on epson.com, or only read data?

It only reads. It looks things up on epson.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/epson.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/epson.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/epson.com/list_deals
