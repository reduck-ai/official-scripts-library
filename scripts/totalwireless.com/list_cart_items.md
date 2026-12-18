# List Total Wireless cart items

Automatically list Total Wireless cart items on totalwireless.com. List the items in this browser's Total Wireless (totalwireless.com) cart, no sign-in needed, as its cart page shows them: for each line its item id, bundle id, kind (accessories…), name, part number, quantity, allowed quantity, price of one in USD and image, plus the cart's item count and subtotal in USD. An empty cart returns items empty. The item id and bundle id are what removing a line from the cart takes.

- Site: totalwireless.com
- Address: `reduck/totalwireless.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/totalwireless.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/totalwireless.com/list_cart_items
```

## Input

It takes no input.

## Output

- `items` (array, required): The lines of the cart, in its order.
- `item_count` (integer, required): The number of items the cart page states; 0 for an empty cart.
- `currency` (string, optional): USD.
- `subtotal` (number | null, optional): The cart's subtotal in USD as the cart page shows it; null for an empty cart.

## FAQ

### What does "List Total Wireless cart items" do?

List the items in this browser's Total Wireless (totalwireless.com) cart, no sign-in needed, as its cart page shows them: for each line its item id, bundle id, kind (accessories…), name, part number, quantity, allowed quantity, price of one in USD and image, plus the cart's item count and subtotal in USD. An empty cart returns items empty. The item id and bundle id are what removing a line from the cart takes.

### How do I automatically list Total Wireless cart items on totalwireless.com?

Ask an AI agent connected to Reduck to run reduck/totalwireless.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/totalwireless.com/list_cart_items

### Is there a totalwireless.com API to list Total Wireless cart items?

You do not need one. "List Total Wireless cart items" drives the real totalwireless.com pages in a browser, so it works whether or not totalwireless.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns items, currency, subtotal, item_count.

### Do I need to be logged in to totalwireless.com?

No. It only uses pages of totalwireless.com that are reachable without signing in.

### Does it change anything on totalwireless.com, or only read data?

It only reads. It looks things up on totalwireless.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/totalwireless.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/totalwireless.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/totalwireless.com/list_cart_items
