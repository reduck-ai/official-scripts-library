# List SHEIN cart items

Automatically list SHEIN cart items on shein.com. The items in the SHEIN US (us.shein.com) cart of the browser (no sign-in needed), as the cart page shows them: each line's id, goods id, title, colour and size, quantity, unit price and price before discount, seller, and whether it is selected for checkout; plus the cart's item count. An empty cart returns no items.

- Site: shein.com
- Address: `reduck/shein.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/shein.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/shein.com/list_cart_items
```

## Input

It takes no input.

## Output

- `items` (array, required)
- `cart_count` (integer | null, required): Items in the cart (sum of quantities), as SHEIN counts them.

## FAQ

### What does "List SHEIN cart items" do?

The items in the SHEIN US (us.shein.com) cart of the browser (no sign-in needed), as the cart page shows them: each line's id, goods id, title, colour and size, quantity, unit price and price before discount, seller, and whether it is selected for checkout; plus the cart's item count. An empty cart returns no items.

### How do I automatically list SHEIN cart items on shein.com?

Ask an AI agent connected to Reduck to run reduck/shein.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shein.com/list_cart_items

### Is there a shein.com API to list SHEIN cart items?

You do not need one. "List SHEIN cart items" drives the real shein.com pages in a browser, so it works whether or not shein.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns items, cart_count.

### Do I need to be logged in to shein.com?

No. It only uses pages of shein.com that are reachable without signing in.

### Does it change anything on shein.com, or only read data?

It only reads. It looks things up on shein.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/shein.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shein.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/shein.com/list_cart_items
