# Remove item from Sonos US cart

Automatically remove item from Sonos US cart on sonos.com. Remove one line from the cart of Sonos's US store (sonos.com/en-us/cart), which needs no sign-in: the cart of the browser the script runs on. Give the line id that list_cart_items or add_to_cart returns, or the product id of the line. The whole line goes, whatever its quantity. Returns the line removed and the cart after the removal (its lines with id, product id, name and quantity, the unit count, subtotal and total in USD). A line that is not in the cart fails with a UserError that lists what the cart holds.

- Site: sonos.com
- Address: `reduck/sonos.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sonos.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sonos.com/remove_from_cart
```

## Input

- `item` (string, required): The cart line to remove: its line id (item_id from list_cart_items or add_to_cart) or the product id of the line (e.g. era-100-black).

## Output

- `items` (array, required): The lines the cart holds after the removal.
- `removed` (object, required)
- `cart_count` (integer, required)
- `total` (number | null, optional): In USD, after the removal.
- `currency` (string | null, optional)
- `subtotal` (number | null, optional): In USD, after the removal.

## FAQ

### What does "Remove item from Sonos US cart" do?

Remove one line from the cart of Sonos's US store (sonos.com/en-us/cart), which needs no sign-in: the cart of the browser the script runs on. Give the line id that list_cart_items or add_to_cart returns, or the product id of the line. The whole line goes, whatever its quantity. Returns the line removed and the cart after the removal (its lines with id, product id, name and quantity, the unit count, subtotal and total in USD). A line that is not in the cart fails with a UserError that lists what the cart holds.

### How do I automatically remove item from Sonos US cart on sonos.com?

Ask an AI agent connected to Reduck to run reduck/sonos.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sonos.com/remove_from_cart

### Is there a sonos.com API to remove item from Sonos US cart?

You do not need one. "Remove item from Sonos US cart" drives the real sonos.com pages in a browser, so it works whether or not sonos.com offers an API for this.

### What information do I need to provide?

Required: item.

### What does it return?

It returns items, total, removed, currency, subtotal, cart_count.

### Do I need to be logged in to sonos.com?

No. It only uses pages of sonos.com that are reachable without signing in.

### Does it change anything on sonos.com, or only read data?

It makes changes on sonos.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sonos.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sonos.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sonos.com/remove_from_cart
