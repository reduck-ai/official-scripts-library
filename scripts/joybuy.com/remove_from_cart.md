# Remove product from Joybuy cart

Automatically remove product from Joybuy cart on joybuy.com. Remove one product's line from the guest cart of a Joybuy store (joybuy.co.uk, joybuy.de or joybuy.fr), from its product link or from store and product id. Returns whether a line was removed, and the cart after the call: its lines (name, quantity, prices, line total), item count and totals. If the cart does not hold the product, it changes nothing and returns removed false. No sign-in is necessary.

- Site: joybuy.com
- Address: `reduck/joybuy.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/joybuy.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/joybuy.com/remove_from_cart
```

## Input

- `url` (string, optional): Link to a product page of joybuy.co.uk, joybuy.de or joybuy.fr (a /dp/ link). When given, store and sku_id are not used.
- `store` (string, optional): The Joybuy store whose cart to change.
- `sku_id` (string, optional): Product id of the line to remove, as list_cart_items gives it (sku_id).

## Output

- `count` (integer, required): Number of items in the cart after the call, all products together.
- `lines` (array, required): The lines of the cart after the call, newest add first.
- `store` (string, required)
- `sku_id` (string, required): The product asked for.
- `totals` (array, required): The summary of the cart after the call (subtotal, discounts, total), empty for an empty cart.
- `removed` (boolean, required): True if this call removed the product's line. False if the cart did not hold the product.
- `currency` (string | null, required): GBP for joybuy.co.uk, EUR for joybuy.de and joybuy.fr.

## FAQ

### What does "Remove product from Joybuy cart" do?

Remove one product's line from the guest cart of a Joybuy store (joybuy.co.uk, joybuy.de or joybuy.fr), from its product link or from store and product id. Returns whether a line was removed, and the cart after the call: its lines (name, quantity, prices, line total), item count and totals. If the cart does not hold the product, it changes nothing and returns removed false. No sign-in is necessary.

### How do I automatically remove product from Joybuy cart on joybuy.com?

Ask an AI agent connected to Reduck to run reduck/joybuy.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/joybuy.com/remove_from_cart

### Is there a joybuy.com API to remove product from Joybuy cart?

You do not need one. "Remove product from Joybuy cart" drives the real joybuy.com pages in a browser, so it works whether or not joybuy.com offers an API for this.

### What information do I need to provide?

Optional: url, store, sku_id.

### What does it return?

It returns count, lines, store, sku_id, totals, removed, currency.

### Do I need to be logged in to joybuy.com?

No. It only uses pages of joybuy.com that are reachable without signing in.

### Does it change anything on joybuy.com, or only read data?

It makes changes on joybuy.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/joybuy.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/joybuy.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/joybuy.com/remove_from_cart
