# Remove a device from the Consumer Cellular cart

Automatically remove a device from the Consumer Cellular cart on consumercellular.com. Remove one device line from the Consumer Cellular (consumercellular.com) cart of the browser, signed in or not, as the Remove link of its cart page does, by the line's item id (from add_to_cart or list_cart_items). Returns the line removed and the cart after it. An item id that is not in the cart fails with a clear error that lists the lines of the cart.

- Site: consumercellular.com
- Address: `reduck/consumercellular.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/consumercellular.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/consumercellular.com/remove_from_cart
```

## Input

- `item_id` (string, required): The id of the line to remove, from add_to_cart (added.item_id) or list_cart_items (devices[].item_id).

## Output

- `cart` (object, required)
- `removed` (object, required)

## FAQ

### What does "Remove a device from the Consumer Cellular cart" do?

Remove one device line from the Consumer Cellular (consumercellular.com) cart of the browser, signed in or not, as the Remove link of its cart page does, by the line's item id (from add_to_cart or list_cart_items). Returns the line removed and the cart after it. An item id that is not in the cart fails with a clear error that lists the lines of the cart.

### How do I automatically remove a device from the Consumer Cellular cart on consumercellular.com?

Ask an AI agent connected to Reduck to run reduck/consumercellular.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/consumercellular.com/remove_from_cart

### Is there a consumercellular.com API to remove a device from the Consumer Cellular cart?

You do not need one. "Remove a device from the Consumer Cellular cart" drives the real consumercellular.com pages in a browser, so it works whether or not consumercellular.com offers an API for this.

### What information do I need to provide?

Required: item_id.

### What does it return?

It returns cart, removed.

### Do I need to be logged in to consumercellular.com?

No. It only uses pages of consumercellular.com that are reachable without signing in.

### Does it change anything on consumercellular.com, or only read data?

It makes changes on consumercellular.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/consumercellular.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/consumercellular.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/consumercellular.com/remove_from_cart
