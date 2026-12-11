# List Joybuy cart items

Automatically list Joybuy cart items on joybuy.com. List the lines of the guest cart of a Joybuy store (joybuy.co.uk, joybuy.de or joybuy.fr) in this browser: product id, link, title, picture, variant, quantity, unit price and the struck-through price when the cart shows one, line total after the store's promotions, unit price per measure, maximum quantity, stock, whether the line is selected for checkout, and its labels (deal, delivery promise). Also returns the number of items, the totals the cart shows (subtotal, discounts, total) and the delivery groups with their free-delivery note. An empty cart returns no lines. No sign-in is necessary. Prices are in the store's currency (GBP or EUR).

- Site: joybuy.com
- Address: `reduck/joybuy.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/joybuy.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/joybuy.com/list_cart_items
```

## Input

- `store` (string, optional): The Joybuy store whose cart to read: each store has a cart of its own.

## Output

- `url` (string, required): Link to the store's cart page.
- `count` (integer, required): Number of items in the cart, all lines together (the count of the header's cart icon).
- `lines` (array, required): The cart lines, one per product, in the cart page's order (the newest add first).
- `store` (string, required): The store whose cart was read.
- `totals` (array, required): The totals of the cart's summary, in its order. Empty when the cart is empty.
- `groups` (array, optional): The delivery groups the cart puts the lines in.
- `currency` (string | null, optional): Currency code of the prices: GBP for joybuy.co.uk, EUR for joybuy.de and joybuy.fr.

## FAQ

### What does "List Joybuy cart items" do?

List the lines of the guest cart of a Joybuy store (joybuy.co.uk, joybuy.de or joybuy.fr) in this browser: product id, link, title, picture, variant, quantity, unit price and the struck-through price when the cart shows one, line total after the store's promotions, unit price per measure, maximum quantity, stock, whether the line is selected for checkout, and its labels (deal, delivery promise). Also returns the number of items, the totals the cart shows (subtotal, discounts, total) and the delivery groups with their free-delivery note. An empty cart returns no lines. No sign-in is necessary. Prices are in the store's currency (GBP or EUR).

### How do I automatically list Joybuy cart items on joybuy.com?

Ask an AI agent connected to Reduck to run reduck/joybuy.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/joybuy.com/list_cart_items

### Is there a joybuy.com API to list Joybuy cart items?

You do not need one. "List Joybuy cart items" drives the real joybuy.com pages in a browser, so it works whether or not joybuy.com offers an API for this.

### What information do I need to provide?

Optional: store.

### What does it return?

It returns url, count, lines, store, groups, totals, currency.

### Do I need to be logged in to joybuy.com?

No. It only uses pages of joybuy.com that are reachable without signing in.

### Does it change anything on joybuy.com, or only read data?

It only reads. It looks things up on joybuy.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/joybuy.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/joybuy.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/joybuy.com/list_cart_items
