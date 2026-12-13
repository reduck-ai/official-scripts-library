# List Polk Audio cart items

Automatically list Polk Audio cart items on polkaudio.com. Read the cart of the Polk Audio US store (polkaudio.com/en-us/cart) in this browser; it needs no sign-in. Returns each line with its line id, SKU, name, link, picture, its attributes as the cart shows them (quality, color), its stock line, unit price and price before discount in USD, and quantity, plus the number of items and the subtotal. An empty cart returns no items.

- Site: polkaudio.com
- Address: `reduck/polkaudio.com/list_cart_items`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/polkaudio.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/polkaudio.com/list_cart_items
```

## Input

It takes no input.

## Output

- `items` (array, required)
- `subtotal` (string | null, optional): As the store writes it, for example $359.00. Null for an empty cart.
- `cart_count` (integer, optional): The sum of the quantities of the lines. 0 for an empty cart.

## FAQ

### What does "List Polk Audio cart items" do?

Read the cart of the Polk Audio US store (polkaudio.com/en-us/cart) in this browser; it needs no sign-in. Returns each line with its line id, SKU, name, link, picture, its attributes as the cart shows them (quality, color), its stock line, unit price and price before discount in USD, and quantity, plus the number of items and the subtotal. An empty cart returns no items.

### How do I automatically list Polk Audio cart items on polkaudio.com?

Ask an AI agent connected to Reduck to run reduck/polkaudio.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/polkaudio.com/list_cart_items

### Is there a polkaudio.com API to list Polk Audio cart items?

You do not need one. "List Polk Audio cart items" drives the real polkaudio.com pages in a browser, so it works whether or not polkaudio.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns items, subtotal, cart_count.

### Do I need to be logged in to polkaudio.com?

No. It only uses pages of polkaudio.com that are reachable without signing in.

### Does it change anything on polkaudio.com, or only read data?

It only reads. It looks things up on polkaudio.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/polkaudio.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/polkaudio.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/polkaudio.com/list_cart_items
