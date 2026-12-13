# List Pioneer cart items

Automatically list Pioneer cart items on pioneerelectronics.com. List the items in this browser's cart on the Pioneer Electronics USA store (usa.pioneer), as a guest: each line with its line key, product id (handle), variant id, title, SKU, quantity, unit price and line total in USD, plus the item count and the subtotal. An empty cart gives no lines and a count of 0. The store can keep one product on two lines, each with its own key.

- Site: pioneerelectronics.com
- Address: `reduck/pioneerelectronics.com/list_cart_items`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/pioneerelectronics.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/pioneerelectronics.com/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required): The number of items in the cart.
- `lines` (array, required): Every line of the cart, in the cart order.
- `currency` (string | null, optional)
- `subtotal` (number | null, optional): The cart total before shipping and tax, in currency.

## FAQ

### What does "List Pioneer cart items" do?

List the items in this browser's cart on the Pioneer Electronics USA store (usa.pioneer), as a guest: each line with its line key, product id (handle), variant id, title, SKU, quantity, unit price and line total in USD, plus the item count and the subtotal. An empty cart gives no lines and a count of 0. The store can keep one product on two lines, each with its own key.

### How do I automatically list Pioneer cart items on pioneerelectronics.com?

Ask an AI agent connected to Reduck to run reduck/pioneerelectronics.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/pioneerelectronics.com/list_cart_items

### Is there a pioneerelectronics.com API to list Pioneer cart items?

You do not need one. "List Pioneer cart items" drives the real pioneerelectronics.com pages in a browser, so it works whether or not pioneerelectronics.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, lines, currency, subtotal.

### Do I need to be logged in to pioneerelectronics.com?

No. It only uses pages of pioneerelectronics.com that are reachable without signing in.

### Does it change anything on pioneerelectronics.com, or only read data?

It only reads. It looks things up on pioneerelectronics.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/pioneerelectronics.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/pioneerelectronics.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/pioneerelectronics.com/list_cart_items
