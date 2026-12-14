# Remove Sceptre product from cart

Automatically remove Sceptre product from cart on sceptre.com. Remove one line from the browser's Sceptre US store cart, which needs no sign-in, by its cart key (from list_cart_items or add_to_cart) or by the product id or URL. The whole line goes, whatever its quantity. Returns the line removed and the cart after: its remaining lines, item count and subtotal. A product that is not in the cart is refused.

- Site: sceptre.com
- Address: `reduck/sceptre.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sceptre.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sceptre.com/remove_from_cart
```

## Input

- `item` (string, required): The cart key of the line (for example 1469::, from list_cart_items), or the product id or URL of a product in the cart.

## Output

- `items` (array, required): The cart lines after the removal, as list_cart_items returns them.
- `removed` (object, required): The line as the cart showed it before the removal.
- `currency` (string, required)
- `subtotal` (number | null, required): The Sub-Total after the removal, in US dollars; 0 when the cart is now empty.
- `item_count` (integer, required): The item count the cart link shows after the removal.

## FAQ

### What does "Remove Sceptre product from cart" do?

Remove one line from the browser's Sceptre US store cart, which needs no sign-in, by its cart key (from list_cart_items or add_to_cart) or by the product id or URL. The whole line goes, whatever its quantity. Returns the line removed and the cart after: its remaining lines, item count and subtotal. A product that is not in the cart is refused.

### How do I automatically remove Sceptre product from cart on sceptre.com?

Ask an AI agent connected to Reduck to run reduck/sceptre.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sceptre.com/remove_from_cart

### Is there a sceptre.com API to remove Sceptre product from cart?

You do not need one. "Remove Sceptre product from cart" drives the real sceptre.com pages in a browser, so it works whether or not sceptre.com offers an API for this.

### What information do I need to provide?

Required: item.

### What does it return?

It returns items, removed, currency, subtotal, item_count.

### Do I need to be logged in to sceptre.com?

No. It only uses pages of sceptre.com that are reachable without signing in.

### Does it change anything on sceptre.com, or only read data?

It makes changes on sceptre.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sceptre.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sceptre.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sceptre.com/remove_from_cart
