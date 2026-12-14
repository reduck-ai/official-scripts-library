# Remove Sears cart item

Automatically remove Sears cart item on sears.com. Remove one line from the Sears cart of a browser that is not signed in. The item is named by its offer id, its product id or its cart item id, as list_cart_items and add_to_cart return them; the offer id is the steadiest, as Sears gives a line a new cart item id when the cart changes. Returns the line removed and the cart after the removal: its remaining lines, item count and merchandise subtotal in USD. An item that is not in the cart, or a product id that names several lines (two variants), fails with an error that says so.

- Site: sears.com
- Address: `reduck/sears.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sears.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sears.com/remove_from_cart
```

## Input

- `item` (string, required): The line to remove: its offer_id (for example 00913161000), its product id (for example A102532126) or its item_id, as list_cart_items returns them.

## Output

- `items` (array, required)
- `removed` (object, required)
- `currency` (string, optional)
- `subtotal` (number | null, optional): In USD.
- `item_count` (number | null, optional)

## FAQ

### What does "Remove Sears cart item" do?

Remove one line from the Sears cart of a browser that is not signed in. The item is named by its offer id, its product id or its cart item id, as list_cart_items and add_to_cart return them; the offer id is the steadiest, as Sears gives a line a new cart item id when the cart changes. Returns the line removed and the cart after the removal: its remaining lines, item count and merchandise subtotal in USD. An item that is not in the cart, or a product id that names several lines (two variants), fails with an error that says so.

### How do I automatically remove Sears cart item on sears.com?

Ask an AI agent connected to Reduck to run reduck/sears.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sears.com/remove_from_cart

### Is there a sears.com API to remove Sears cart item?

You do not need one. "Remove Sears cart item" drives the real sears.com pages in a browser, so it works whether or not sears.com offers an API for this.

### What information do I need to provide?

Required: item.

### What does it return?

It returns items, removed, currency, subtotal, item_count.

### Do I need to be logged in to sears.com?

No. It only uses pages of sears.com that are reachable without signing in.

### Does it change anything on sears.com, or only read data?

It makes changes on sears.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sears.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sears.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sears.com/remove_from_cart
