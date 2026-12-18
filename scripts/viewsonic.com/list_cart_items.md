# List ViewSonic US cart items

Automatically list ViewSonic US cart items on viewsonic.com. List the items in the browser's cart on the ViewSonic US store (viewsonic.com/us), without signing in: each line's cart item id (the id remove_from_cart takes), product id, SKU, name, quantity, unit price, line total, product URL and picture, with the cart's item count, total quantity, subtotal, estimated tax, shipping, discount and grand total in USD. An empty cart returns an empty list.

- Site: viewsonic.com
- Address: `reduck/viewsonic.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/viewsonic.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/viewsonic.com/list_cart_items
```

## Input

It takes no input.

## Output

- `items` (array, required)
- `item_count` (integer, required)
- `tax` (number | null, optional)
- `currency` (string | null, optional)
- `discount` (number | null, optional)
- `quantity` (integer, optional)
- `shipping` (number | null, optional)
- `subtotal` (number | null, optional)
- `grand_total` (number | null, optional)

## FAQ

### What does "List ViewSonic US cart items" do?

List the items in the browser's cart on the ViewSonic US store (viewsonic.com/us), without signing in: each line's cart item id (the id remove_from_cart takes), product id, SKU, name, quantity, unit price, line total, product URL and picture, with the cart's item count, total quantity, subtotal, estimated tax, shipping, discount and grand total in USD. An empty cart returns an empty list.

### How do I automatically list ViewSonic US cart items on viewsonic.com?

Ask an AI agent connected to Reduck to run reduck/viewsonic.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/viewsonic.com/list_cart_items

### Is there a viewsonic.com API to list ViewSonic US cart items?

You do not need one. "List ViewSonic US cart items" drives the real viewsonic.com pages in a browser, so it works whether or not viewsonic.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns tax, items, currency, discount, quantity, shipping, subtotal, item_count, grand_total.

### Do I need to be logged in to viewsonic.com?

No. It only uses pages of viewsonic.com that are reachable without signing in.

### Does it change anything on viewsonic.com, or only read data?

It only reads. It looks things up on viewsonic.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/viewsonic.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/viewsonic.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/viewsonic.com/list_cart_items
