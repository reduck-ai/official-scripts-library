# List Google Store cart items

Automatically list Google Store cart items on store.google.com. List the items in your Google Store US cart, with quantities and prices in US dollars.

- Site: store.google.com
- Address: `reduck/store.google.com/list_cart_items`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Use it to check the cart before you buy, or before you remove an item. You get each line with its product, quantity, line price and old price, plus the item count and subtotal. Each line also has the value that the Remove from Google Store cart script needs. An empty cart gives an empty list. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/store.google.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/store.google.com/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `currency` (string, required)
- `subtotal` (number | null, required)
- `cart_id` (string | null, optional)

## FAQ

### What does "List Google Store cart items" do?

List the items in the Google Store US (store.google.com/us) shopping cart of this browser: for each line its line id, SKU, product slug, name, quantity, line price and struck-through line price in US dollars, image and a review_hash (pass it to Remove from Google Store cart), plus the item count and subtotal. It is the browser's guest cart: no sign-in. An empty cart gives an empty list.

### How do I automatically list Google Store cart items on store.google.com?

Ask an AI agent connected to Reduck to run reduck/store.google.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/store.google.com/list_cart_items

### Is there a store.google.com API to list Google Store cart items?

You do not need one. "List Google Store cart items" drives the real store.google.com pages in a browser, so it works whether or not store.google.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, lines, cart_id, currency, subtotal.

### Do I need to be logged in to store.google.com?

No. It only uses pages of store.google.com that are reachable without signing in.

### Does it change anything on store.google.com, or only read data?

It only reads. It looks things up on store.google.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/store.google.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/store.google.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/store.google.com/list_cart_items
