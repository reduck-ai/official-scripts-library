# Remove from Philips US cart

Automatically remove from Philips US cart on usa.philips.com. Remove one line from this browser's cart on the Philips US store (usa.philips.com), whatever its quantity, as the cart page's Remove button does. Pass the line's line_id and sku (model number) from list_cart_items: the removal is refused when that line is not in the cart or now holds another product (line ids are positions and move when a line is removed), so nothing else is ever removed. Returns the line removed (line id, model number, name, units removed) and the cart's unit count and subtotal in US dollars afterwards. Works as a guest, with no account.

- Site: usa.philips.com
- Address: `reduck/usa.philips.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/usa.philips.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/usa.philips.com/remove_from_cart
```

## Input

- `sku` (string, required): sku of the same line, from list_cart_items.
- `line_id` (string, required): line_id of the line, from list_cart_items.

## Output

- `sku` (string, required)
- `line_id` (string, required)
- `removed_quantity` (integer, required)
- `title` (string | null, optional)
- `currency` (string, optional)
- `cart_count` (integer | null, optional)
- `cart_subtotal` (number | null, optional): In USD, after the removal.

## FAQ

### What does "Remove from Philips US cart" do?

Remove one line from this browser's cart on the Philips US store (usa.philips.com), whatever its quantity, as the cart page's Remove button does. Pass the line's line_id and sku (model number) from list_cart_items: the removal is refused when that line is not in the cart or now holds another product (line ids are positions and move when a line is removed), so nothing else is ever removed. Returns the line removed (line id, model number, name, units removed) and the cart's unit count and subtotal in US dollars afterwards. Works as a guest, with no account.

### How do I automatically remove from Philips US cart on usa.philips.com?

Ask an AI agent connected to Reduck to run reduck/usa.philips.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/usa.philips.com/remove_from_cart

### Is there a usa.philips.com API to remove from Philips US cart?

You do not need one. "Remove from Philips US cart" drives the real usa.philips.com pages in a browser, so it works whether or not usa.philips.com offers an API for this.

### What information do I need to provide?

Required: line_id, sku.

### What does it return?

It returns sku, title, line_id, currency, cart_count, cart_subtotal, removed_quantity.

### Do I need to be logged in to usa.philips.com?

No. It only uses pages of usa.philips.com that are reachable without signing in.

### Does it change anything on usa.philips.com, or only read data?

It makes changes on usa.philips.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/usa.philips.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/usa.philips.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/usa.philips.com/remove_from_cart
