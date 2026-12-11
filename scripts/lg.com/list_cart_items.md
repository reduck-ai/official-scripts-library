# List LG US cart items

Automatically list LG US cart items on lg.com. List the items in the cart of the browser on the LG US store (lg.com/us), without signing in: the cart id, each line (line id, product id, name, quantity, price, price before discount) and the subtotal and item count, as the store prices them on its cart page.

- Site: lg.com
- Address: `reduck/lg.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/lg.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/lg.com/list_cart_items
```

## Input

It takes no input.

## Output

- `items` (array, required)
- `total_quantity` (integer, required)
- `cart_id` (string | null, optional)
- `currency` (string, optional)
- `is_guest` (boolean | null, optional)
- `subtotal` (number | null, optional)

## FAQ

### What does "List LG US cart items" do?

List the items in the cart of the browser on the LG US store (lg.com/us), without signing in: the cart id, each line (line id, product id, name, quantity, price, price before discount) and the subtotal and item count, as the store prices them on its cart page.

### How do I automatically list LG US cart items on lg.com?

Ask an AI agent connected to Reduck to run reduck/lg.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lg.com/list_cart_items

### Is there a lg.com API to list LG US cart items?

You do not need one. "List LG US cart items" drives the real lg.com pages in a browser, so it works whether or not lg.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns items, cart_id, currency, is_guest, subtotal, total_quantity.

### Do I need to be logged in to lg.com?

No. It only uses pages of lg.com that are reachable without signing in.

### Does it change anything on lg.com, or only read data?

It only reads. It looks things up on lg.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/lg.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lg.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/lg.com/list_cart_items
