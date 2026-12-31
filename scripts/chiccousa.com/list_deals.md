# List Chicco USA deals

Automatically list Chicco USA deals on chiccousa.com. List the products of the On Sale page of the Chicco USA shop (chiccousa.com), 18 a page: tab, page, has_next_page, currency, tabs (the deals places of the shop with the id that tab takes) and deals (id, url, name, price, price_text, list_price, coupon, promotions, currency, images, rating, review_count, and availability, condition, shipping_price, delivery and ships_to, which the cards never show and are null). The shop marks its sale with a promo code to type at checkout, given in coupon, rather than a struck-through price: price is the price before that code, and list_price is null unless the card strikes a price. An empty deals list means the sale page has no product today. Prices are in US dollars.

- Site: chiccousa.com
- Address: `reduck/chiccousa.com/list_deals`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/chiccousa.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/chiccousa.com/list_deals
```

## Input

- `tab` (string, optional): The deals place to read, by its id from tabs: gear_sale is the On Sale page.
- `page` (integer, optional): Result page, 18 products each. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the shop. Default: the page's own order.

## Output

- `tab` (string, required): The id of the place read.
- `page` (integer, required)
- `tabs` (array, required): The deals places of the shop, each with the id that tab takes.
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "List Chicco USA deals" do?

List the products of the On Sale page of the Chicco USA shop (chiccousa.com), 18 a page: tab, page, has_next_page, currency, tabs (the deals places of the shop with the id that tab takes) and deals (id, url, name, price, price_text, list_price, coupon, promotions, currency, images, rating, review_count, and availability, condition, shipping_price, delivery and ships_to, which the cards never show and are null). The shop marks its sale with a promo code to type at checkout, given in coupon, rather than a struck-through price: price is the price before that code, and list_price is null unless the card strikes a price. An empty deals list means the sale page has no product today. Prices are in US dollars.

### How do I automatically list Chicco USA deals on chiccousa.com?

Ask an AI agent connected to Reduck to run reduck/chiccousa.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chiccousa.com/list_deals

### Is there a chiccousa.com API to list Chicco USA deals?

You do not need one. "List Chicco USA deals" drives the real chiccousa.com pages in a browser, so it works whether or not chiccousa.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, page, tabs, deals, currency, has_next_page.

### Do I need to be logged in to chiccousa.com?

No. It only uses pages of chiccousa.com that are reachable without signing in.

### Does it change anything on chiccousa.com, or only read data?

It only reads. It looks things up on chiccousa.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/chiccousa.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chiccousa.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/chiccousa.com/list_deals
