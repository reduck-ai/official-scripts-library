# List HSN deals

Automatically list HSN deals on hsn.com. List the products on an HSN deals page, one page of the site's grid at a time (about 60): by default the Sale page, or another deals place of the site's menu (Cyber Week, Today's Special, Big Deals, Clearance...) by its id from tabs. Each deal has its product id, SKU, title, brand, link, picture, price and the price before the discount in USD as the page shows them, the discount ("17% off"), the deal label the page puts on it (for example Today's Special or Weekly Deal Drop), stock, a shipping note, and the rating and review count when the page shows them. Also returns the deals places the site's menu links to, in tabs, and whether a next page exists (pass page to continue). A page with no product returns an empty list.

- Site: hsn.com
- Address: `reduck/hsn.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/hsn.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/hsn.com/list_deals
```

## Input

- `tab` (string, optional): The id of a listing from tabs of an earlier call (for example sale/5544, clearance/4525, cyber-monday/24235, hot-items/8413). Omit for the Sale page.
- `page` (integer, optional): Page of the grid, from 1 (59 products on page 1, then 60 a page).

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string, optional)
- `page` (integer, optional)
- `page_title` (string | null, optional)
- `has_next_page` (boolean, optional)

## FAQ

### What does "List HSN deals" do?

List the products on an HSN deals page, one page of the site's grid at a time (about 60): by default the Sale page, or another deals place of the site's menu (Cyber Week, Today's Special, Big Deals, Clearance...) by its id from tabs. Each deal has its product id, SKU, title, brand, link, picture, price and the price before the discount in USD as the page shows them, the discount ("17% off"), the deal label the page puts on it (for example Today's Special or Weekly Deal Drop), stock, a shipping note, and the rating and review count when the page shows them. Also returns the deals places the site's menu links to, in tabs, and whether a next page exists (pass page to continue). A page with no product returns an empty list.

### How do I automatically list HSN deals on hsn.com?

Ask an AI agent connected to Reduck to run reduck/hsn.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hsn.com/list_deals

### Is there a hsn.com API to list HSN deals?

You do not need one. "List HSN deals" drives the real hsn.com pages in a browser, so it works whether or not hsn.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, page_title, has_next_page.

### Do I need to be logged in to hsn.com?

No. It only uses pages of hsn.com that are reachable without signing in.

### Does it change anything on hsn.com, or only read data?

It only reads. It looks things up on hsn.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/hsn.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hsn.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/hsn.com/list_deals
