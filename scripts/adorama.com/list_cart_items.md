# List the Adorama cart items

Automatically list the Adorama cart items on adorama.com. List the items in the Adorama.com cart of this browser (signed out works): for each line, its cart line id, SKU, title, manufacturer part number, quantity, unit price, line total, whether only part of the quantity is in stock, whether it is a free bundle item, and whether its quantity can be changed; plus the cart's item count, subtotal and total, and the messages Adorama shows on the cart (for example an item that must be added with another). An empty cart gives an empty list.

- Site: adorama.com
- Address: `reduck/adorama.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/adorama.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/adorama.com/list_cart_items
```

## Input

It takes no input.

## Output

- `items` (array, required): The cart lines, in Adorama's order.
- `cart_count` (integer, required): Number of items Adorama counts in the cart.
- `total` (number | null, optional): Order total in US dollars, before shipping and taxes when not calculated.
- `currency` (string, optional): USD.
- `messages` (array, optional): Messages Adorama shows on the cart.
- `subtotal` (number | null, optional): Subtotal in US dollars.

## FAQ

### What does "List the Adorama cart items" do?

List the items in the Adorama.com cart of this browser (signed out works): for each line, its cart line id, SKU, title, manufacturer part number, quantity, unit price, line total, whether only part of the quantity is in stock, whether it is a free bundle item, and whether its quantity can be changed; plus the cart's item count, subtotal and total, and the messages Adorama shows on the cart (for example an item that must be added with another). An empty cart gives an empty list.

### How do I automatically list the Adorama cart items on adorama.com?

Ask an AI agent connected to Reduck to run reduck/adorama.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/adorama.com/list_cart_items

### Is there a adorama.com API to list the Adorama cart items?

You do not need one. "List the Adorama cart items" drives the real adorama.com pages in a browser, so it works whether or not adorama.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns items, total, currency, messages, subtotal, cart_count.

### Do I need to be logged in to adorama.com?

No. It only uses pages of adorama.com that are reachable without signing in.

### Does it change anything on adorama.com, or only read data?

It only reads. It looks things up on adorama.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/adorama.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/adorama.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/adorama.com/list_cart_items
