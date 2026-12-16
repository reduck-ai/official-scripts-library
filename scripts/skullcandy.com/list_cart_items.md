# List Skullcandy US cart items

Automatically list Skullcandy US cart items on skullcandy.com. List the items in the cart of the browser on Skullcandy's US store (www.skullcandy.com), without signing in, as the store holds them: variant id, product id, handle, name, variant (color) and options, SKU, quantity, unit price, price before discount when the cart shows one, line total, URL, picture and line id, with the cart's item count, subtotal and total discount in USD. An empty cart returns no items. The cart lives in the browser that filled it: run it in the same browser as add_to_cart.

- Site: skullcandy.com
- Address: `reduck/skullcandy.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/skullcandy.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/skullcandy.com/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer | null, required): Number of items the cart counts; 0 when empty.
- `items` (array, required): The cart lines, in cart order. Empty when the cart is empty.
- `currency` (string | null, required)
- `subtotal` (number | null, required): In USD; 0 when empty.
- `total_discount` (number | null, optional): In USD.

## FAQ

### What does "List Skullcandy US cart items" do?

List the items in the cart of the browser on Skullcandy's US store (www.skullcandy.com), without signing in, as the store holds them: variant id, product id, handle, name, variant (color) and options, SKU, quantity, unit price, price before discount when the cart shows one, line total, URL, picture and line id, with the cart's item count, subtotal and total discount in USD. An empty cart returns no items. The cart lives in the browser that filled it: run it in the same browser as add_to_cart.

### How do I automatically list Skullcandy US cart items on skullcandy.com?

Ask an AI agent connected to Reduck to run reduck/skullcandy.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/skullcandy.com/list_cart_items

### Is there a skullcandy.com API to list Skullcandy US cart items?

You do not need one. "List Skullcandy US cart items" drives the real skullcandy.com pages in a browser, so it works whether or not skullcandy.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, items, currency, subtotal, total_discount.

### Do I need to be logged in to skullcandy.com?

No. It only uses pages of skullcandy.com that are reachable without signing in.

### Does it change anything on skullcandy.com, or only read data?

It only reads. It looks things up on skullcandy.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/skullcandy.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/skullcandy.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/skullcandy.com/list_cart_items
