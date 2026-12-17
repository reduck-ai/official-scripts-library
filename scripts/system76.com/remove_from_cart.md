# Remove item from System76 cart

Automatically remove item from System76 cart on system76.com. Remove one line from the cart of the System76 US store, without signing in, by its line id (as add_to_cart and list_cart_items return it). The whole line goes, whatever its quantity. Returns the line removed and the lines left (id, name, quantity). Fails with a UserError when the cart has no line with that id, naming the ids it has. The cart lives in the browser's cookies: run it in the same browser as add_to_cart.

- Site: system76.com
- Address: `reduck/system76.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/system76.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/system76.com/remove_from_cart
```

## Input

- `line_id` (string, required): The cart line to remove (line_id of add_to_cart or list_cart_items).

## Output

- `items` (array, required)
- `removed` (object, required)

## FAQ

### What does "Remove item from System76 cart" do?

Remove one line from the cart of the System76 US store, without signing in, by its line id (as add_to_cart and list_cart_items return it). The whole line goes, whatever its quantity. Returns the line removed and the lines left (id, name, quantity). Fails with a UserError when the cart has no line with that id, naming the ids it has. The cart lives in the browser's cookies: run it in the same browser as add_to_cart.

### How do I automatically remove item from System76 cart on system76.com?

Ask an AI agent connected to Reduck to run reduck/system76.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/system76.com/remove_from_cart

### Is there a system76.com API to remove item from System76 cart?

You do not need one. "Remove item from System76 cart" drives the real system76.com pages in a browser, so it works whether or not system76.com offers an API for this.

### What information do I need to provide?

Required: line_id.

### What does it return?

It returns items, removed.

### Do I need to be logged in to system76.com?

No. It only uses pages of system76.com that are reachable without signing in.

### Does it change anything on system76.com, or only read data?

It makes changes on system76.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/system76.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/system76.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/system76.com/remove_from_cart
