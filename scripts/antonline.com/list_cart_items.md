# List antonline.com cart items

Automatically list antonline.com cart items on antonline.com. List the items in the antonline.com cart of this browser (no sign-in: the site keeps the cart in the browser's session). Returns each line with its line id, item id, URL, title, picture, quantity, unit price and line total, plus the item count and subtotal the cart shows. An empty cart returns no items and a count of 0.

- Site: antonline.com
- Address: `reduck/antonline.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/antonline.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/antonline.com/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required): The count the site shows on its cart.
- `items` (array, required): The cart's lines, in its order.
- `currency` (string, optional)
- `subtotal` (number | null, optional): US dollars; null when the cart is empty.

## FAQ

### What does "List antonline.com cart items" do?

List the items in the antonline.com cart of this browser (no sign-in: the site keeps the cart in the browser's session). Returns each line with its line id, item id, URL, title, picture, quantity, unit price and line total, plus the item count and subtotal the cart shows. An empty cart returns no items and a count of 0.

### How do I automatically list antonline.com cart items on antonline.com?

Ask an AI agent connected to Reduck to run reduck/antonline.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/antonline.com/list_cart_items

### Is there a antonline.com API to list antonline.com cart items?

You do not need one. "List antonline.com cart items" drives the real antonline.com pages in a browser, so it works whether or not antonline.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, items, currency, subtotal.

### Do I need to be logged in to antonline.com?

No. It only uses pages of antonline.com that are reachable without signing in.

### Does it change anything on antonline.com, or only read data?

It only reads. It looks things up on antonline.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/antonline.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/antonline.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/antonline.com/list_cart_items
