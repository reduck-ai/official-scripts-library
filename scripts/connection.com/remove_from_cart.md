# Remove product from Connection.com cart

Automatically remove product from Connection.com cart on connection.com. Remove one product line from the Connection.com cart of this browser (no sign-in needed) by its SKU (Item #, as list_cart_items returns it). Returns the cart after the removal: its lines, number of lines, Product Subtotal and the site's confirmation message. A SKU that is not in the cart is refused.

- Site: connection.com
- Address: `reduck/connection.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/connection.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/connection.com/remove_from_cart
```

## Input

- `sku` (string, required): Connection item number of the cart line to remove (list_cart_items items[].sku).

## Output

- `sku` (string, required): The SKU removed.
- `items` (array, required): The cart lines left, in page order.
- `message` (string | null, required): The site's message above the cart, e.g. The following item has been deleted: 12762408 - <name>.
- `removed` (boolean, required): True when the cart no longer shows the SKU after the removal.
- `currency` (string, required): ISO currency code, USD.
- `subtotal` (string | null, required): Product Subtotal after the removal, as the page writes it; null when the cart is now empty.
- `cart_count` (integer, required): Number of lines left in the cart.

## FAQ

### What does "Remove product from Connection.com cart" do?

Remove one product line from the Connection.com cart of this browser (no sign-in needed) by its SKU (Item #, as list_cart_items returns it). Returns the cart after the removal: its lines, number of lines, Product Subtotal and the site's confirmation message. A SKU that is not in the cart is refused.

### How do I automatically remove product from Connection.com cart on connection.com?

Ask an AI agent connected to Reduck to run reduck/connection.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/connection.com/remove_from_cart

### Is there a connection.com API to remove product from Connection.com cart?

You do not need one. "Remove product from Connection.com cart" drives the real connection.com pages in a browser, so it works whether or not connection.com offers an API for this.

### What information do I need to provide?

Required: sku.

### What does it return?

It returns sku, items, message, removed, currency, subtotal, cart_count.

### Do I need to be logged in to connection.com?

No. It only uses pages of connection.com that are reachable without signing in.

### Does it change anything on connection.com, or only read data?

It makes changes on connection.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/connection.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/connection.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/connection.com/remove_from_cart
