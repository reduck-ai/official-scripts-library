# List Polk Audio deals

Automatically list Polk Audio deals on polkaudio.com. List the reduced products of the Polk Audio US store (polkaudio.com/en-us): by default its Sale page, or another page of its Outlet menu (Outlet, Sale, Refurbished) by the id from tabs. Each deal has its product id, title, tagline, URL, image, price and MSRP before the discount in USD with the labels the page shows, and its badge (for example "Sale" or "Refurbished"). Optional: a sort by the id from sorts. Pages hold up to 16 or 18 products: pass next_cursor back as cursor for the next page; it is null on the last page. A page with no reduced product returns deals empty. A tab or a sort the site does not offer is refused.

- Site: polkaudio.com
- Address: `reduck/polkaudio.com/list_deals`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/polkaudio.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/polkaudio.com/list_deals
```

## Input

- `tab` (string, optional): A deals page of the Outlet menu, by its id from tabs (outlet, sale, refurbished). Omit for the Sale page.
- `sort` (string, optional): A sort the page offers, by its id from sorts (for example price-low-to-high, top-sellers). Omit for the page's default order.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required): The id of the deals page read.
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `sorts` (array, required)
- `next_cursor` (integer | null, required)
- `total` (integer | null, optional): The number of products the page says it holds, across all its pages.

## FAQ

### What does "List Polk Audio deals" do?

List the reduced products of the Polk Audio US store (polkaudio.com/en-us): by default its Sale page, or another page of its Outlet menu (Outlet, Sale, Refurbished) by the id from tabs. Each deal has its product id, title, tagline, URL, image, price and MSRP before the discount in USD with the labels the page shows, and its badge (for example "Sale" or "Refurbished"). Optional: a sort by the id from sorts. Pages hold up to 16 or 18 products: pass next_cursor back as cursor for the next page; it is null on the last page. A page with no reduced product returns deals empty. A tab or a sort the site does not offer is refused.

### How do I automatically list Polk Audio deals on polkaudio.com?

Ask an AI agent connected to Reduck to run reduck/polkaudio.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/polkaudio.com/list_deals

### Is there a polkaudio.com API to list Polk Audio deals?

You do not need one. "List Polk Audio deals" drives the real polkaudio.com pages in a browser, so it works whether or not polkaudio.com offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor.

### What does it return?

It returns tab, url, tabs, deals, sorts, total, next_cursor.

### Do I need to be logged in to polkaudio.com?

No. It only uses pages of polkaudio.com that are reachable without signing in.

### Does it change anything on polkaudio.com, or only read data?

It only reads. It looks things up on polkaudio.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/polkaudio.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/polkaudio.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/polkaudio.com/list_deals
