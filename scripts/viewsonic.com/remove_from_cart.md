# Remove item from ViewSonic US cart

Automatically remove item from ViewSonic US cart on viewsonic.com. Remove one line from the browser's cart on the ViewSonic US store (viewsonic.com/us), without signing in, by its cart item id (from list_cart_items or add_to_cart) or by the product id it holds. Returns the line removed and the cart after the removal (its lines, item count, subtotal and grand total). A line that is not in the cart fails with a user error and nothing changes.

- Site: viewsonic.com
- Address: `reduck/viewsonic.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/viewsonic.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/viewsonic.com/remove_from_cart
```

## Input

- `item_id` (string, optional): The line to remove, as list_cart_items and add_to_cart return it. Pass item_id or product_id.
- `product_id` (string, optional): Remove the line that holds this product. Pass item_id or product_id.

## Output

- `cart` (object, required)
- `removed` (object, required)

## FAQ

### What does "Remove item from ViewSonic US cart" do?

Remove one line from the browser's cart on the ViewSonic US store (viewsonic.com/us), without signing in, by its cart item id (from list_cart_items or add_to_cart) or by the product id it holds. Returns the line removed and the cart after the removal (its lines, item count, subtotal and grand total). A line that is not in the cart fails with a user error and nothing changes.

### How do I automatically remove item from ViewSonic US cart on viewsonic.com?

Ask an AI agent connected to Reduck to run reduck/viewsonic.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/viewsonic.com/remove_from_cart

### Is there a viewsonic.com API to remove item from ViewSonic US cart?

You do not need one. "Remove item from ViewSonic US cart" drives the real viewsonic.com pages in a browser, so it works whether or not viewsonic.com offers an API for this.

### What information do I need to provide?

Optional: item_id, product_id.

### What does it return?

It returns cart, removed.

### Do I need to be logged in to viewsonic.com?

No. It only uses pages of viewsonic.com that are reachable without signing in.

### Does it change anything on viewsonic.com, or only read data?

It makes changes on viewsonic.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/viewsonic.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/viewsonic.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/viewsonic.com/remove_from_cart
