# Remove an item from the Back Market US cart

Automatically remove an item from the Back Market US cart on backmarket.com. Removes one line from the cart of the browser on Back Market US (backmarket.com/en-us), by its offer id (listing_id from list_cart_items or add_to_cart), with the Remove button of the cart page: all units of that offer go. Returns the item removed and the number of lines left. Throws a user error when the cart has no such offer, and lists what it has.

- Site: backmarket.com
- Address: `reduck/backmarket.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/backmarket.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/backmarket.com/remove_from_cart
```

## Input

- `listing_id` (string, required): Back Market id (UUID) of the offer to remove, as list_cart_items or add_to_cart return it.

## Output

- `removed` (boolean, required)
- `listing_id` (string, required)
- `title` (string, optional): Title of the item removed.
- `items_left` (integer, optional): Number of lines left in the cart.
- `quantity_removed` (integer, optional): Remove takes out the whole line, so all its units.

## FAQ

### What does "Remove an item from the Back Market US cart" do?

Removes one line from the cart of the browser on Back Market US (backmarket.com/en-us), by its offer id (listing_id from list_cart_items or add_to_cart), with the Remove button of the cart page: all units of that offer go. Returns the item removed and the number of lines left. Throws a user error when the cart has no such offer, and lists what it has.

### How do I automatically remove an item from the Back Market US cart on backmarket.com?

Ask an AI agent connected to Reduck to run reduck/backmarket.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backmarket.com/remove_from_cart

### Is there a backmarket.com API to remove an item from the Back Market US cart?

You do not need one. "Remove an item from the Back Market US cart" drives the real backmarket.com pages in a browser, so it works whether or not backmarket.com offers an API for this.

### What information do I need to provide?

Required: listing_id.

### What does it return?

It returns title, removed, items_left, listing_id, quantity_removed.

### Do I need to be logged in to backmarket.com?

No. It only uses pages of backmarket.com that are reachable without signing in.

### Does it change anything on backmarket.com, or only read data?

It makes changes on backmarket.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/backmarket.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backmarket.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/backmarket.com/remove_from_cart
