# List Panasonic deals

Automatically list Panasonic deals on panasonic.com. List the deals of the Panasonic US store (shop.panasonic.com): by default its all-deals page, or one deals section of its Deals menu (Kitchen, Personal Care, Telephone & Smart Home, Audio & Entertainment, LUMIX Cameras) by the id from tabs. Each deal has its title, model number (SKU), product URL, picture, sale price and regular price in US dollars as the card writes them ("From" when the variants differ), the discount badge (for example "Save 26%" or "On sale"), the other badges, the promotion labels (for example "Cyber Monday Deal") and the rating when the card shows it. One page of the store's grid at a time: pass next_page back as page; it is null on the last page. deals is empty when the section has none. The sections change with Panasonic's sales.

- Site: panasonic.com
- Address: `reduck/panasonic.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/panasonic.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/panasonic.com/list_deals
```

## Input

- `tab` (string, optional): A deals section by its id from tabs (for example lumix-deals). Omit for the store's all-deals page (shop-our-deals).
- `page` (integer, optional): The page of the grid: 1 for the first, then next_page of the previous call.

## Output

- `tab` (string, required): The id of the section read.
- `url` (string, required): The page read.
- `page` (integer, required)
- `tabs` (array, required): The deals pages the store's menu links to, in menu order; pass an id as tab.
- `deals` (array, required): The products of the page in grid order; empty when the section has none.
- `next_page` (integer | null, required): The page to ask for next; null on the last page.
- `currency` (string | null, optional): The currency of every price, as the store sets it (USD).
- `page_count` (integer | null, optional): The number of pages of the section, as its pagination shows it; null when it has one page.

## FAQ

### What does "List Panasonic deals" do?

List the deals of the Panasonic US store (shop.panasonic.com): by default its all-deals page, or one deals section of its Deals menu (Kitchen, Personal Care, Telephone & Smart Home, Audio & Entertainment, LUMIX Cameras) by the id from tabs. Each deal has its title, model number (SKU), product URL, picture, sale price and regular price in US dollars as the card writes them ("From" when the variants differ), the discount badge (for example "Save 26%" or "On sale"), the other badges, the promotion labels (for example "Cyber Monday Deal") and the rating when the card shows it. One page of the store's grid at a time: pass next_page back as page; it is null on the last page. deals is empty when the section has none. The sections change with Panasonic's sales.

### How do I automatically list Panasonic deals on panasonic.com?

Ask an AI agent connected to Reduck to run reduck/panasonic.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/panasonic.com/list_deals

### Is there a panasonic.com API to list Panasonic deals?

You do not need one. "List Panasonic deals" drives the real panasonic.com pages in a browser, so it works whether or not panasonic.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, next_page, page_count.

### Do I need to be logged in to panasonic.com?

No. It only uses pages of panasonic.com that are reachable without signing in.

### Does it change anything on panasonic.com, or only read data?

It only reads. It looks things up on panasonic.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/panasonic.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/panasonic.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/panasonic.com/list_deals
