# List CellphoneS deals

Automatically list CellphoneS deals on cellphones.com.vn. List the products that cellphones.com.vn (CellphoneS, Vietnam) sells now below their regular price, 20 at a time: name, link, price and price before the discount in Vietnamese dong, discount in percent, picture, rating, delivery time and the lower prices of each member tier. Without tab, it reads the first tab of the shop's daily deals (accessories). tabs lists every place with deals now, each with its id: the daily deals by category and brand, the groups of the sale of the moment when there is one, and the flash sale. Pass an id back as tab to read that place. A tab that the site no longer has is refused. Prices and stock are for one province, Hồ Chí Minh unless province names another. A flash sale gives its own lower price, for signed-in members, in flash_sale. next_page is null on the last page.

- Site: cellphones.com.vn
- Address: `reduck/cellphones.com.vn/list_deals`
- Updated: 2026-12-29 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cellphones.com.vn/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cellphones.com.vn/list_deals
```

## Input

- `tab` (string, optional): A place with deals, by its id from tabs, e.g. "category:3:20" or "flash-sale". Omit for the first tab of the daily deals.
- `page` (integer, optional): Page of the tab, 20 products a page: next_page of the previous one.
- `province` (string, optional): Province to show prices and stock for, as the site's picker names it. Default Hồ Chí Minh.

## Output

- `tab` (string, required): The id of the tab read.
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required): Every place with deals on the site now.
- `deals` (array, required): Empty when the tab has no deal now.
- `next_page` (integer | null, required)

## FAQ

### What does "List CellphoneS deals" do?

List the products that cellphones.com.vn (CellphoneS, Vietnam) sells now below their regular price, 20 at a time: name, link, price and price before the discount in Vietnamese dong, discount in percent, picture, rating, delivery time and the lower prices of each member tier. Without tab, it reads the first tab of the shop's daily deals (accessories). tabs lists every place with deals now, each with its id: the daily deals by category and brand, the groups of the sale of the moment when there is one, and the flash sale. Pass an id back as tab to read that place. A tab that the site no longer has is refused. Prices and stock are for one province, Hồ Chí Minh unless province names another. A flash sale gives its own lower price, for signed-in members, in flash_sale. next_page is null on the last page.

### How do I automatically list CellphoneS deals on cellphones.com.vn?

Ask an AI agent connected to Reduck to run reduck/cellphones.com.vn/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cellphones.com.vn/list_deals

### Is there a cellphones.com.vn API to list CellphoneS deals?

You do not need one. "List CellphoneS deals" drives the real cellphones.com.vn pages in a browser, so it works whether or not cellphones.com.vn offers an API for this.

### What information do I need to provide?

Optional: tab, page, province.

### What does it return?

It returns tab, url, page, tabs, deals, next_page.

### Do I need to be logged in to cellphones.com.vn?

No. It only uses pages of cellphones.com.vn that are reachable without signing in.

### Does it change anything on cellphones.com.vn, or only read data?

It only reads. It looks things up on cellphones.com.vn and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cellphones.com.vn/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cellphones.com.vn/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cellphones.com.vn/list_deals
