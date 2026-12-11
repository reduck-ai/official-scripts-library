# List Focus Camera cart items

Automatically list Focus Camera cart items on focuscamera.com. List the items in this browser's Focus Camera (focuscamera.com) cart, as its cart page shows them. No sign-in is needed: the cart lives with the browser. Each line has its key, variant and product ids, handle and link, title, brand, item number, quantity, unit price and line price in US dollars, the struck regular price and the sale label when the page shows them, its options (such as a configuration) and the discounts applied to it. Also returns the unit count, the subtotal, the total discount and the discount codes. An empty cart returns no lines and a subtotal of 0.

- Site: focuscamera.com
- Address: `reduck/focuscamera.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/focuscamera.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/focuscamera.com/list_cart_items
```

## Input

It takes no input.

## Output

- `lines` (array, required)
- `item_count` (integer, required): The number of units in the cart, all lines.
- `currency` (string | null, optional)
- `subtotal` (number | null, optional): The cart subtotal, in the currency below.
- `discount_codes` (array, optional)
- `total_discount` (number | null, optional): The discounts the cart applies, in the currency below.

## FAQ

### What does "List Focus Camera cart items" do?

List the items in this browser's Focus Camera (focuscamera.com) cart, as its cart page shows them. No sign-in is needed: the cart lives with the browser. Each line has its key, variant and product ids, handle and link, title, brand, item number, quantity, unit price and line price in US dollars, the struck regular price and the sale label when the page shows them, its options (such as a configuration) and the discounts applied to it. Also returns the unit count, the subtotal, the total discount and the discount codes. An empty cart returns no lines and a subtotal of 0.

### How do I automatically list Focus Camera cart items on focuscamera.com?

Ask an AI agent connected to Reduck to run reduck/focuscamera.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/focuscamera.com/list_cart_items

### Is there a focuscamera.com API to list Focus Camera cart items?

You do not need one. "List Focus Camera cart items" drives the real focuscamera.com pages in a browser, so it works whether or not focuscamera.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns lines, currency, subtotal, item_count, discount_codes, total_discount.

### Do I need to be logged in to focuscamera.com?

No. It only uses pages of focuscamera.com that are reachable without signing in.

### Does it change anything on focuscamera.com, or only read data?

It only reads. It looks things up on focuscamera.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/focuscamera.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/focuscamera.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/focuscamera.com/list_cart_items
