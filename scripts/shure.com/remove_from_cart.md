# Remove an item from the Shure USA cart

Automatically remove an item from the Shure USA cart on shure.com. Remove one line from the cart of the Shure US store (store.shure.com), with no sign-in, by its line_id as list_cart_items returns it. Returns the line removed and the line ids left in the cart.

- Site: shure.com
- Address: `reduck/shure.com/remove_from_cart`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/shure.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/shure.com/remove_from_cart
```

## Input

- `line_id` (string, required): The id of the cart line to remove, as list_cart_items returns it (for example 1480).

## Output

- `removed` (object, required): The line the script removed, as the cart showed it before.
- `remaining_line_ids` (array, required): The ids of the lines still in the cart; list_cart_items gives their details.
- `url` (string, optional): The cart page.

## FAQ

### What does "Remove an item from the Shure USA cart" do?

Remove one line from the cart of the Shure US store (store.shure.com), with no sign-in, by its line_id as list_cart_items returns it. Returns the line removed and the line ids left in the cart.

### How do I automatically remove an item from the Shure USA cart on shure.com?

Ask an AI agent connected to Reduck to run reduck/shure.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shure.com/remove_from_cart

### Is there a shure.com API to remove an item from the Shure USA cart?

You do not need one. "Remove an item from the Shure USA cart" drives the real shure.com pages in a browser, so it works whether or not shure.com offers an API for this.

### What information do I need to provide?

Required: line_id.

### What does it return?

It returns url, removed, remaining_line_ids.

### Do I need to be logged in to shure.com?

No. It only uses pages of shure.com that are reachable without signing in.

### Does it change anything on shure.com, or only read data?

It makes changes on shure.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/shure.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shure.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/shure.com/remove_from_cart
