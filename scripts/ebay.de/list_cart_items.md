# List ebay.de cart items

Automatically list ebay.de cart items on ebay.de. List the items in this browser's ebay.de cart (cart.ebay.de), as a guest or signed in: for each line its line id, item id, variation id, title, seller, quantity, unit price and line total in euros, plus the cart's item count and the subtotal eBay shows. An empty cart returns an empty list, a count of 0 and no subtotal. Saved-for-later items are not included. Runs on a paired browser or on a cloud browser with country DE.

- Site: ebay.de
- Address: `reduck/ebay.de/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ebay.de/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ebay.de/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required): Total quantity in the cart; 0 for an empty cart.
- `lines` (array, required)
- `total` (number | null, required): Cart subtotal eBay shows, items and shipping, in euros; null for an empty cart.

## FAQ

### What does "List ebay.de cart items" do?

List the items in this browser's ebay.de cart (cart.ebay.de), as a guest or signed in: for each line its line id, item id, variation id, title, seller, quantity, unit price and line total in euros, plus the cart's item count and the subtotal eBay shows. An empty cart returns an empty list, a count of 0 and no subtotal. Saved-for-later items are not included. Runs on a paired browser or on a cloud browser with country DE.

### How do I automatically list ebay.de cart items on ebay.de?

Ask an AI agent connected to Reduck to run reduck/ebay.de/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ebay.de/list_cart_items

### Is there a ebay.de API to list ebay.de cart items?

You do not need one. "List ebay.de cart items" drives the real ebay.de pages in a browser, so it works whether or not ebay.de offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, lines, total.

### Do I need to be logged in to ebay.de?

No. It only uses pages of ebay.de that are reachable without signing in.

### Does it change anything on ebay.de, or only read data?

It only reads. It looks things up on ebay.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ebay.de/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ebay.de/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ebay.de/list_cart_items
