# Remove from antonline.com cart

Automatically remove from antonline.com cart on antonline.com. Remove one line from the antonline.com cart of this browser (no sign-in), by its item id or by the line id that list_cart_items returns. The whole line goes, whatever its quantity. Returns the line removed and the cart after it: its remaining lines, item count and subtotal. An item that is not in the cart is refused.

- Site: antonline.com
- Address: `reduck/antonline.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/antonline.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/antonline.com/remove_from_cart
```

## Input

- `id` (string, optional): The antonline.com item number of the line to remove, as list_cart_items and add_to_cart return it.
- `line_id` (string, optional): The cart line id from list_cart_items. Use it or id.

## Output

- `count` (integer, required)
- `items` (array, required)
- `removed` (object, required)
- `currency` (string, optional)
- `subtotal` (number | null, optional): US dollars; null when the cart is empty.

## FAQ

### What does "Remove from antonline.com cart" do?

Remove one line from the antonline.com cart of this browser (no sign-in), by its item id or by the line id that list_cart_items returns. The whole line goes, whatever its quantity. Returns the line removed and the cart after it: its remaining lines, item count and subtotal. An item that is not in the cart is refused.

### How do I automatically remove from antonline.com cart on antonline.com?

Ask an AI agent connected to Reduck to run reduck/antonline.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/antonline.com/remove_from_cart

### Is there a antonline.com API to remove from antonline.com cart?

You do not need one. "Remove from antonline.com cart" drives the real antonline.com pages in a browser, so it works whether or not antonline.com offers an API for this.

### What information do I need to provide?

Optional: id, line_id.

### What does it return?

It returns count, items, removed, currency, subtotal.

### Do I need to be logged in to antonline.com?

No. It only uses pages of antonline.com that are reachable without signing in.

### Does it change anything on antonline.com, or only read data?

It makes changes on antonline.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/antonline.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/antonline.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/antonline.com/remove_from_cart
