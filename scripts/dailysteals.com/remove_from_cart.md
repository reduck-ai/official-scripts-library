# Remove a product from the Daily Steals cart

Automatically remove a product from the Daily Steals cart on dailysteals.com. Removes a product from the Daily Steals (dailysteals.com) cart of the browser, whatever its quantity, with the Remove button of the cart page, and returns what is left in the cart. Give the product id (every line of that product goes), or also a cart item id from list_cart_items to remove that one line only (one variant). A product that is not in the cart is reported as not present rather than failing. Works without sign-in: the cart belongs to the browser.

- Site: dailysteals.com
- Address: `reduck/dailysteals.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dailysteals.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dailysteals.com/remove_from_cart
```

## Input

- `product_id` (string, required): The product id of the cart line(s) to delete, from list_cart_items, add_to_cart or get-product.
- `item_id` (string, optional): Optional: one cart line of that product (item_id from list_cart_items), to remove only that variant. Without it, every line of the product goes.

## Output

- `remaining` (array, required): The cart lines left after the removal.
- `product_id` (string, required): The product asked for.
- `was_present` (boolean, required): True when the cart held the product (or the line asked for) before the call.
- `currency` (string, optional): Currency code, e.g. USD.
- `subtotal` (number | null, optional): Subtotal of the cart left.
- `removed_item_ids` (array, optional): Cart item ids of the removed lines.
- `removed_quantity` (integer | null, optional): Units of the removed lines; null when nothing was present.

## FAQ

### What does "Remove a product from the Daily Steals cart" do?

Removes a product from the Daily Steals (dailysteals.com) cart of the browser, whatever its quantity, with the Remove button of the cart page, and returns what is left in the cart. Give the product id (every line of that product goes), or also a cart item id from list_cart_items to remove that one line only (one variant). A product that is not in the cart is reported as not present rather than failing. Works without sign-in: the cart belongs to the browser.

### How do I automatically remove a product from the Daily Steals cart on dailysteals.com?

Ask an AI agent connected to Reduck to run reduck/dailysteals.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dailysteals.com/remove_from_cart

### Is there a dailysteals.com API to remove a product from the Daily Steals cart?

You do not need one. "Remove a product from the Daily Steals cart" drives the real dailysteals.com pages in a browser, so it works whether or not dailysteals.com offers an API for this.

### What information do I need to provide?

Required: product_id. Optional: item_id.

### What does it return?

It returns currency, subtotal, remaining, product_id, was_present, removed_item_ids, removed_quantity.

### Do I need to be logged in to dailysteals.com?

No. It only uses pages of dailysteals.com that are reachable without signing in.

### Does it change anything on dailysteals.com, or only read data?

It makes changes on dailysteals.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dailysteals.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dailysteals.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dailysteals.com/remove_from_cart
