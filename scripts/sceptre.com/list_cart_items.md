# List Sceptre cart items

Automatically list Sceptre cart items on sceptre.com. List the items in the browser's Sceptre US store cart, which needs no sign-in: each line's product id, cart key (as remove_from_cart takes it), name, model, URL, picture, quantity, unit price and line total in US dollars, plus the cart's totals rows (Sub-Total), its subtotal and the item count. An empty cart returns no line and a subtotal of 0.

- Site: sceptre.com
- Address: `reduck/sceptre.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sceptre.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sceptre.com/list_cart_items
```

## Input

It takes no input.

## Output

- `items` (array, required): The cart lines in page order. Empty when the cart is empty.
- `totals` (array, required): The totals rows of the cart as the store labels them (Sub-Total...).
- `currency` (string, required)
- `subtotal` (number | null, required): The Sub-Total in US dollars; 0 for an empty cart.
- `item_count` (integer, required): The item count the store's cart link shows.

## FAQ

### What does "List Sceptre cart items" do?

List the items in the browser's Sceptre US store cart, which needs no sign-in: each line's product id, cart key (as remove_from_cart takes it), name, model, URL, picture, quantity, unit price and line total in US dollars, plus the cart's totals rows (Sub-Total), its subtotal and the item count. An empty cart returns no line and a subtotal of 0.

### How do I automatically list Sceptre cart items on sceptre.com?

Ask an AI agent connected to Reduck to run reduck/sceptre.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sceptre.com/list_cart_items

### Is there a sceptre.com API to list Sceptre cart items?

You do not need one. "List Sceptre cart items" drives the real sceptre.com pages in a browser, so it works whether or not sceptre.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns items, totals, currency, subtotal, item_count.

### Do I need to be logged in to sceptre.com?

No. It only uses pages of sceptre.com that are reachable without signing in.

### Does it change anything on sceptre.com, or only read data?

It only reads. It looks things up on sceptre.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sceptre.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sceptre.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sceptre.com/list_cart_items
