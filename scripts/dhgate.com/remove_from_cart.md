# Remove a line from the DHgate cart

Automatically remove a line from the DHgate cart on dhgate.com. Remove one line from the DHgate cart of the browser (the guest cart when signed out), by its cart line id: the cart_item_id that add_to_cart returns and list_cart_items lists. Returns the id removed and how many lines the cart still holds. A line id the cart does not hold is refused with an error that says so; nothing else in the cart changes.

- Site: dhgate.com
- Address: `reduck/dhgate.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dhgate.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dhgate.com/remove_from_cart
```

## Input

- `cart_item_id` (string, required): The cart_item_id of the line, from add_to_cart or list_cart_items.

## Output

- `removed` (boolean, required)
- `cart_item_id` (string, required)
- `remaining_lines` (integer, required)

## FAQ

### What does "Remove a line from the DHgate cart" do?

Remove one line from the DHgate cart of the browser (the guest cart when signed out), by its cart line id: the cart_item_id that add_to_cart returns and list_cart_items lists. Returns the id removed and how many lines the cart still holds. A line id the cart does not hold is refused with an error that says so; nothing else in the cart changes.

### How do I automatically remove a line from the DHgate cart on dhgate.com?

Ask an AI agent connected to Reduck to run reduck/dhgate.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dhgate.com/remove_from_cart

### Is there a dhgate.com API to remove a line from the DHgate cart?

You do not need one. "Remove a line from the DHgate cart" drives the real dhgate.com pages in a browser, so it works whether or not dhgate.com offers an API for this.

### What information do I need to provide?

Required: cart_item_id.

### What does it return?

It returns removed, cart_item_id, remaining_lines.

### Do I need to be logged in to dhgate.com?

No. It only uses pages of dhgate.com that are reachable without signing in.

### Does it change anything on dhgate.com, or only read data?

It makes changes on dhgate.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dhgate.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dhgate.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dhgate.com/remove_from_cart
