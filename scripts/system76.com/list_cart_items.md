# List System76 cart items

Automatically list System76 cart items on system76.com. List the items in the cart of the System76 US store, without signing in: each line with its line id (as add_to_cart returns it), name, product id when the page gives it, picture, the options chosen, quantity, unit price and line total; plus the cart subtotal and grand total. An empty cart returns an empty list. The cart lives in the browser's cookies: run it in the same browser as add_to_cart to see what it added.

- Site: system76.com
- Address: `reduck/system76.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/system76.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/system76.com/list_cart_items
```

## Input

It takes no input.

## Output

- `items` (array, required)
- `total` (number | null, required): The grand total the cart shows (before shipping).
- `currency` (string, required)
- `subtotal` (number | null, required)
- `item_count` (integer, required): Sum of the line quantities.

## FAQ

### What does "List System76 cart items" do?

List the items in the cart of the System76 US store, without signing in: each line with its line id (as add_to_cart returns it), name, product id when the page gives it, picture, the options chosen, quantity, unit price and line total; plus the cart subtotal and grand total. An empty cart returns an empty list. The cart lives in the browser's cookies: run it in the same browser as add_to_cart to see what it added.

### How do I automatically list System76 cart items on system76.com?

Ask an AI agent connected to Reduck to run reduck/system76.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/system76.com/list_cart_items

### Is there a system76.com API to list System76 cart items?

You do not need one. "List System76 cart items" drives the real system76.com pages in a browser, so it works whether or not system76.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns items, total, currency, subtotal, item_count.

### Do I need to be logged in to system76.com?

No. It only uses pages of system76.com that are reachable without signing in.

### Does it change anything on system76.com, or only read data?

It only reads. It looks things up on system76.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/system76.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/system76.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/system76.com/list_cart_items
