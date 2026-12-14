# List Roku cart items

Automatically list Roku cart items on roku.com. List the items in the Roku US store cart of this browser (no sign-in needed), as the cart page shows them: each line's SKU, name, quantity, unit price and price before a discount in US dollars, the saving and the offers that apply, the delivery estimate, product URL and picture, plus the order summary (subtotal, discount, total). An empty cart returns an empty list.

- Site: roku.com
- Address: `reduck/roku.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/roku.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/roku.com/list_cart_items
```

## Input

It takes no input.

## Output

- `items` (array, required): Every line of the cart, in the order of the cart page.
- `total` (number | null, optional): The order summary estimated total; null on an empty cart.
- `totals` (array, optional): Every total the store computed for the cart (subtotal, discount, shipping, tax, grand total), with the store's label.
- `currency` (string, optional): Currency code of every amount (USD).
- `discount` (number | null, optional): The order summary discount, negative; null on an empty cart.
- `subtotal` (number | null, optional): The order summary subtotal, before discounts; null on an empty cart.
- `item_count` (integer, optional): Total units in the cart.

## FAQ

### What does "List Roku cart items" do?

List the items in the Roku US store cart of this browser (no sign-in needed), as the cart page shows them: each line's SKU, name, quantity, unit price and price before a discount in US dollars, the saving and the offers that apply, the delivery estimate, product URL and picture, plus the order summary (subtotal, discount, total). An empty cart returns an empty list.

### How do I automatically list Roku cart items on roku.com?

Ask an AI agent connected to Reduck to run reduck/roku.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/roku.com/list_cart_items

### Is there a roku.com API to list Roku cart items?

You do not need one. "List Roku cart items" drives the real roku.com pages in a browser, so it works whether or not roku.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns items, total, totals, currency, discount, subtotal, item_count.

### Do I need to be logged in to roku.com?

No. It only uses pages of roku.com that are reachable without signing in.

### Does it change anything on roku.com, or only read data?

It only reads. It looks things up on roku.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/roku.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/roku.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/roku.com/list_cart_items
