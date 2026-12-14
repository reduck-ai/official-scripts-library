# Remove product from Razer US store cart

Automatically remove product from Razer US store cart on razer.com. Remove one product, by its part number, from the Razer US store (razer.com) cart of the browser, signed in or not: its whole line, as the cart page's remove button does. Returns the part number and quantity removed, the lines left in the cart and the cart totals in USD after the removal. A part number that is not in the cart, or a browser with no cart the store serves, fails with a message that lists what the cart holds.

- Site: razer.com
- Address: `reduck/razer.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/razer.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/razer.com/remove_from_cart
```

## Input

- `id` (string, required): Part number (SKU) of the cart line to remove, as list_cart_items returns it, e.g. RZ04-05400100-R3U1.

## Output

- `id` (string, required)
- `cart` (object, required)
- `items` (array, required)
- `removed_quantity` (integer, required)

## FAQ

### What does "Remove product from Razer US store cart" do?

Remove one product, by its part number, from the Razer US store (razer.com) cart of the browser, signed in or not: its whole line, as the cart page's remove button does. Returns the part number and quantity removed, the lines left in the cart and the cart totals in USD after the removal. A part number that is not in the cart, or a browser with no cart the store serves, fails with a message that lists what the cart holds.

### How do I automatically remove product from Razer US store cart on razer.com?

Ask an AI agent connected to Reduck to run reduck/razer.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/razer.com/remove_from_cart

### Is there a razer.com API to remove product from Razer US store cart?

You do not need one. "Remove product from Razer US store cart" drives the real razer.com pages in a browser, so it works whether or not razer.com offers an API for this.

### What information do I need to provide?

Required: id.

### What does it return?

It returns id, cart, items, removed_quantity.

### Do I need to be logged in to razer.com?

No. It only uses pages of razer.com that are reachable without signing in.

### Does it change anything on razer.com, or only read data?

It makes changes on razer.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/razer.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/razer.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/razer.com/remove_from_cart
