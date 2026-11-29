# List Wayfair cart items

Automatically list Wayfair cart items on wayfair.com. List what the browser's Wayfair.com guest cart holds: the unit count, the item subtotal in USD (without tax or delivery) and each line with its product id, name, seller, quantity, unit price and line price. No sign-in is needed. An empty cart returns no lines and a count of 0. Run it in the same browser that added the items (a managed session in region us-east-1).

- Site: wayfair.com
- Address: `reduck/wayfair.com/list_cart_items`
- Updated: 2026-11-25 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/wayfair.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/wayfair.com/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required): Units in the cart.
- `lines` (array, required)
- `total` (number | null, required): Cart total with estimated tax, in USD; 0 for an empty cart.

## FAQ

### What does "List Wayfair cart items" do?

List what the browser's Wayfair.com guest cart holds: the unit count, the item subtotal in USD (without tax or delivery) and each line with its product id, name, seller, quantity, unit price and line price. No sign-in is needed. An empty cart returns no lines and a count of 0. Run it in the same browser that added the items (a managed session in region us-east-1).

### How do I automatically list Wayfair cart items on wayfair.com?

Ask an AI agent connected to Reduck to run reduck/wayfair.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/wayfair.com/list_cart_items

### Is there a wayfair.com API to list Wayfair cart items?

You do not need one. "List Wayfair cart items" drives the real wayfair.com pages in a browser, so it works whether or not wayfair.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, lines, total.

### Do I need to be logged in to wayfair.com?

No. It only uses pages of wayfair.com that are reachable without signing in.

### Does it change anything on wayfair.com, or only read data?

It only reads. It looks things up on wayfair.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/wayfair.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/wayfair.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/wayfair.com/list_cart_items
