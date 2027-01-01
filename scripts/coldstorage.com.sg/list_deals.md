# List Cold Storage deals

Automatically list Cold Storage deals on coldstorage.com.sg. List the products of a deals page of Cold Storage Singapore (coldstorage.com.sg), 30 at a time: by default the deals entry of the store menu (Carton Deals), or a promotion page of the home page banners by its id from tabs (for example Chivas). Each product has its slug, link, name, price of one item in Singapore dollars and the price before the discount when the card shows one, the multi-buy offer in coupon (for example "Any 2 @ $12.00"), the promotion label as the card writes it (for example "25% off"), all its labels, whether it is in stock and its picture. A product on a multi-buy offer keeps its single price and has no price before a discount. Also returns the page title, its product count and the deals pages found on the site (tabs). Pass next_cursor back as cursor for the next 30; it is null at the end of the list.

- Site: coldstorage.com.sg
- Address: `reduck/coldstorage.com.sg/list_deals`
- Updated: 2026-12-30 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/coldstorage.com.sg/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/coldstorage.com.sg/list_deals
```

## Input

- `tab` (string, optional): A deals page by its id from tabs of an earlier call (for example carton-deals or christmas-treats). Omit for the deals entry of the store menu.
- `cursor` (integer, optional): next_cursor of the previous call; 0 for the first 30 products.

## Output

- `tab` (string, required)
- `url` (string, required): The deals page that was read.
- `tabs` (array, required): The deals entry of the store menu, then the promotion pages of the home page banners.
- `deals` (array, required)
- `next_cursor` (integer | null, required): Pass it as cursor for the next 30 products. Null at the end of the list.
- `title` (string | null, optional)
- `total` (integer | null, optional): The number of products the page says it holds.

## FAQ

### What does "List Cold Storage deals" do?

List the products of a deals page of Cold Storage Singapore (coldstorage.com.sg), 30 at a time: by default the deals entry of the store menu (Carton Deals), or a promotion page of the home page banners by its id from tabs (for example Chivas). Each product has its slug, link, name, price of one item in Singapore dollars and the price before the discount when the card shows one, the multi-buy offer in coupon (for example "Any 2 @ $12.00"), the promotion label as the card writes it (for example "25% off"), all its labels, whether it is in stock and its picture. A product on a multi-buy offer keeps its single price and has no price before a discount. Also returns the page title, its product count and the deals pages found on the site (tabs). Pass next_cursor back as cursor for the next 30; it is null at the end of the list.

### How do I automatically list Cold Storage deals on coldstorage.com.sg?

Ask an AI agent connected to Reduck to run reduck/coldstorage.com.sg/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coldstorage.com.sg/list_deals

### Is there a coldstorage.com.sg API to list Cold Storage deals?

You do not need one. "List Cold Storage deals" drives the real coldstorage.com.sg pages in a browser, so it works whether or not coldstorage.com.sg offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, title, total, next_cursor.

### Do I need to be logged in to coldstorage.com.sg?

No. It only uses pages of coldstorage.com.sg that are reachable without signing in.

### Does it change anything on coldstorage.com.sg, or only read data?

It only reads. It looks things up on coldstorage.com.sg and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/coldstorage.com.sg/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coldstorage.com.sg/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/coldstorage.com.sg/list_deals
