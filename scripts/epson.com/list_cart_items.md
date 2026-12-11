# List Epson US cart items

Automatically list Epson US cart items on epson.com. List the items in the browser's Epson US (epson.com) cart, signed in or not: each line's SKU, name, product URL, quantity, line total, sale and original unit prices, the savings and promotion the cart shows, plus the cart id, the number of items and the cart total. An empty cart returns an empty list.

- Site: epson.com
- Address: `reduck/epson.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/epson.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/epson.com/list_cart_items
```

## Input

It takes no input.

## Output

- `items` (array, required)
- `cart_id` (string | null, optional)
- `currency` (string, optional)
- `cart_total` (number | null, optional): The cart total after discounts, before tax, as the store states it.
- `item_count` (integer | null, optional): The number of units in the cart, as the store states it.

## FAQ

### What does "List Epson US cart items" do?

List the items in the browser's Epson US (epson.com) cart, signed in or not: each line's SKU, name, product URL, quantity, line total, sale and original unit prices, the savings and promotion the cart shows, plus the cart id, the number of items and the cart total. An empty cart returns an empty list.

### How do I automatically list Epson US cart items on epson.com?

Ask an AI agent connected to Reduck to run reduck/epson.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/epson.com/list_cart_items

### Is there a epson.com API to list Epson US cart items?

You do not need one. "List Epson US cart items" drives the real epson.com pages in a browser, so it works whether or not epson.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns items, cart_id, currency, cart_total, item_count.

### Do I need to be logged in to epson.com?

No. It only uses pages of epson.com that are reachable without signing in.

### Does it change anything on epson.com, or only read data?

It only reads. It looks things up on epson.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/epson.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/epson.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/epson.com/list_cart_items
