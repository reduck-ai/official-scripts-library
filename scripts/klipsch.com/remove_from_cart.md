# Remove an item from the Klipsch cart

Automatically remove an item from the Klipsch cart on klipsch.com. Remove one line from the cart of the browser on Klipsch.com's US store (no sign-in needed), with the cart page's Remove link. Give the line's item_id (from list_cart_items or add_to_cart) or the product's SKU. Returns the line removed and the lines left in the cart. A line that is not in the cart fails with a user error that lists the lines of the cart. Run it on a managed browser with a US proxy (browser cloud, country US), in the browser where add_to_cart ran: Klipsch sends other countries to a local site without a shop.

- Site: klipsch.com
- Address: `reduck/klipsch.com/remove_from_cart`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/klipsch.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/klipsch.com/remove_from_cart
```

## Input

- `sku` (string, optional): The product's SKU, used when item_id is not given: the first line with this SKU is removed.
- `item_id` (string, optional): The cart line id, from list_cart_items or add_to_cart.

## Output

- `count` (integer, required): Units left in the cart.
- `items` (array, required): The lines left in the cart, as the cart page shows them after the removal.
- `removed` (object, required): The line removed.
- `currency` (string, optional): USD.

## FAQ

### What does "Remove an item from the Klipsch cart" do?

Remove one line from the cart of the browser on Klipsch.com's US store (no sign-in needed), with the cart page's Remove link. Give the line's item_id (from list_cart_items or add_to_cart) or the product's SKU. Returns the line removed and the lines left in the cart. A line that is not in the cart fails with a user error that lists the lines of the cart. Run it on a managed browser with a US proxy (browser cloud, country US), in the browser where add_to_cart ran: Klipsch sends other countries to a local site without a shop.

### How do I automatically remove an item from the Klipsch cart on klipsch.com?

Ask an AI agent connected to Reduck to run reduck/klipsch.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/klipsch.com/remove_from_cart

### Is there a klipsch.com API to remove an item from the Klipsch cart?

You do not need one. "Remove an item from the Klipsch cart" drives the real klipsch.com pages in a browser, so it works whether or not klipsch.com offers an API for this.

### What information do I need to provide?

Optional: sku, item_id.

### What does it return?

It returns count, items, removed, currency.

### Do I need to be logged in to klipsch.com?

No. It only uses pages of klipsch.com that are reachable without signing in.

### Does it change anything on klipsch.com, or only read data?

It makes changes on klipsch.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/klipsch.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/klipsch.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/klipsch.com/remove_from_cart
