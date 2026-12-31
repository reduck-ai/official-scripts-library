# List Babylist deals

Automatically list Babylist deals on babylist.com. List the products of the Babylist Shop's Sale page, 48 a page in the page's order: id, URL, name, brand, price (the lowest of a range), the price as written, the struck-through list price, the sale badge (for example "17% off"), a promo code offer (coupon), picture, rating, review count, badges, the line about other variants, category and FSA and HSA eligibility. Some products of the page are on sale through a promo code only: their list_price is null and coupon gives the code. Returns total, the number of products on sale, and tabs, the deals pages of the shop. Pass next_cursor back as cursor for the next page; it is null on the last page. Prices are in US dollars.

- Site: babylist.com
- Address: `reduck/babylist.com/list_deals`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/babylist.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/babylist.com/list_deals
```

## Input

- `tab` (string, optional): The deals page, by its id from tabs. Babylist has one: sale.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total` (integer, required): The number of products on the page, all its pages counted.
- `currency` (string, required)
- `next_cursor` (integer | null, required)

## FAQ

### What does "List Babylist deals" do?

List the products of the Babylist Shop's Sale page, 48 a page in the page's order: id, URL, name, brand, price (the lowest of a range), the price as written, the struck-through list price, the sale badge (for example "17% off"), a promo code offer (coupon), picture, rating, review count, badges, the line about other variants, category and FSA and HSA eligibility. Some products of the page are on sale through a promo code only: their list_price is null and coupon gives the code. Returns total, the number of products on sale, and tabs, the deals pages of the shop. Pass next_cursor back as cursor for the next page; it is null on the last page. Prices are in US dollars.

### How do I automatically list Babylist deals on babylist.com?

Ask an AI agent connected to Reduck to run reduck/babylist.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/babylist.com/list_deals

### Is there a babylist.com API to list Babylist deals?

You do not need one. "List Babylist deals" drives the real babylist.com pages in a browser, so it works whether or not babylist.com offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, total, currency, next_cursor.

### Do I need to be logged in to babylist.com?

No. It only uses pages of babylist.com that are reachable without signing in.

### Does it change anything on babylist.com, or only read data?

It only reads. It looks things up on babylist.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/babylist.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/babylist.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/babylist.com/list_deals
