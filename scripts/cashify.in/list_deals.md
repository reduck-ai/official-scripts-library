# List Cashify deals

Automatically list Cashify deals on cashify.in. List the reduced refurbished phones of Cashify (India) on one of its deals pages, 10 at a time: Flash Sale (the default, linked from the store's home page), Selling Fast and Best Android Deals, whose ids tabs gives. These pages list products in stock. Each deal has its name, url (for Get Cashify product), id, price in rupees, the struck-through list_price, the gold_price members pay, images, in_stock and stock_left, rating, assured_by, badge (for example "Lowest Price"), tags and warranty; a deals card draws no delivery, stock or cash-on-delivery line, so availability, delivery, shipping_price and cod_available are null (Get Cashify product has the rest). Pass page for the next 10; has_next_page is false only when a page comes back empty.

- Site: cashify.in
- Address: `reduck/cashify.in/list_deals`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cashify.in/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cashify.in/list_deals
```

## Input

- `tab` (string, optional): A deals page by its id from tabs. Flash Sale by default.
- `page` (integer, optional): Page of 10 deals.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "List Cashify deals" do?

List the reduced refurbished phones of Cashify (India) on one of its deals pages, 10 at a time: Flash Sale (the default, linked from the store's home page), Selling Fast and Best Android Deals, whose ids tabs gives. These pages list products in stock. Each deal has its name, url (for Get Cashify product), id, price in rupees, the struck-through list_price, the gold_price members pay, images, in_stock and stock_left, rating, assured_by, badge (for example "Lowest Price"), tags and warranty; a deals card draws no delivery, stock or cash-on-delivery line, so availability, delivery, shipping_price and cod_available are null (Get Cashify product has the rest). Pass page for the next 10; has_next_page is false only when a page comes back empty.

### How do I automatically list Cashify deals on cashify.in?

Ask an AI agent connected to Reduck to run reduck/cashify.in/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cashify.in/list_deals

### Is there a cashify.in API to list Cashify deals?

You do not need one. "List Cashify deals" drives the real cashify.in pages in a browser, so it works whether or not cashify.in offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, has_next_page.

### Do I need to be logged in to cashify.in?

No. It only uses pages of cashify.in that are reachable without signing in.

### Does it change anything on cashify.in, or only read data?

It only reads. It looks things up on cashify.in and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cashify.in/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cashify.in/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cashify.in/list_deals
