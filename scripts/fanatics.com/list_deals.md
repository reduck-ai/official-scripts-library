# List Fanatics deals

Automatically list Fanatics deals on fanatics.com. List the products on sale at Fanatics.com, from the sale pages of the store's Sale menu (one per league, for example NFL Sale), one page at a time. Returns tabs, the sale pages the menu offers now, each with its name and id, and deals, the products of one of them: product_id, name, url, price, price_max, list_price, price_text, price_note, images, badges, labels and availability. Without tab, it reads the first sale page of the menu; pass an id from tabs to read another. price is the first price the card shows and list_price the struck-through price; price_note says when the price needs a coupon code. A product of a sale page can show no struck-through price: its list_price is null. A tab that the menu does not offer is refused with the list of the current ones.

- Site: fanatics.com
- Address: `reduck/fanatics.com/list_deals`
- Updated: 2026-12-20 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/fanatics.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/fanatics.com/list_deals
```

## Input

- `tab` (string, optional): The id of a sale page, from tabs. Default: the first one of the Sale menu.
- `page` (integer, optional): Result page. has_next_page says when to stop.

## Output

- `tab` (string, required): The id of the sale page that was read.
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required): The sale pages of the store's Sale menu.
- `deals` (array, required): The products of the sale page, in page order.
- `currency` (string | null, required): ISO 4217 code of every price in this result. Null when the page has no product.
- `has_next_page` (boolean, required)
- `total_results` (integer, required): The number of products the store counts on this sale page.

## FAQ

### What does "List Fanatics deals" do?

List the products on sale at Fanatics.com, from the sale pages of the store's Sale menu (one per league, for example NFL Sale), one page at a time. Returns tabs, the sale pages the menu offers now, each with its name and id, and deals, the products of one of them: product_id, name, url, price, price_max, list_price, price_text, price_note, images, badges, labels and availability. Without tab, it reads the first sale page of the menu; pass an id from tabs to read another. price is the first price the card shows and list_price the struck-through price; price_note says when the price needs a coupon code. A product of a sale page can show no struck-through price: its list_price is null. A tab that the menu does not offer is refused with the list of the current ones.

### How do I automatically list Fanatics deals on fanatics.com?

Ask an AI agent connected to Reduck to run reduck/fanatics.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fanatics.com/list_deals

### Is there a fanatics.com API to list Fanatics deals?

You do not need one. "List Fanatics deals" drives the real fanatics.com pages in a browser, so it works whether or not fanatics.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, has_next_page, total_results.

### Do I need to be logged in to fanatics.com?

No. It only uses pages of fanatics.com that are reachable without signing in.

### Does it change anything on fanatics.com, or only read data?

It only reads. It looks things up on fanatics.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/fanatics.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fanatics.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/fanatics.com/list_deals
