# Remove ebay.de item from cart

Automatically remove ebay.de item from cart on ebay.de. Remove an item from this browser's ebay.de cart (cart.ebay.de) by item id or listing link, as a guest or signed in. Every line of the item goes, whatever its quantity or variation. Returns what is left in the cart: its lines (title, seller, quantity, unit price and line total in euros), its item count and its subtotal. An item that is not in the cart is reported as not removed, and nothing changes. Runs on a paired browser or on a cloud browser with country DE.

- Site: ebay.de
- Address: `reduck/ebay.de/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ebay.de/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ebay.de/remove_from_cart
```

## Input

- `product_id` (string, required): eBay item id of the item to remove (productId from list_cart_items), or its ebay.de listing link. Every line of the item goes, whatever the quantity.

## Output

- `count` (integer, required): Units left in the cart, all lines together.
- `lines` (array, required): The lines left in the cart.
- `total` (number | null, required): The cart subtotal in euros that eBay shows; null for an empty cart.
- `removed` (boolean, required): False when the item was not in the cart; nothing changed then.

## FAQ

### What does "Remove ebay.de item from cart" do?

Remove an item from this browser's ebay.de cart (cart.ebay.de) by item id or listing link, as a guest or signed in. Every line of the item goes, whatever its quantity or variation. Returns what is left in the cart: its lines (title, seller, quantity, unit price and line total in euros), its item count and its subtotal. An item that is not in the cart is reported as not removed, and nothing changes. Runs on a paired browser or on a cloud browser with country DE.

### How do I automatically remove ebay.de item from cart on ebay.de?

Ask an AI agent connected to Reduck to run reduck/ebay.de/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ebay.de/remove_from_cart

### Is there a ebay.de API to remove ebay.de item from cart?

You do not need one. "Remove ebay.de item from cart" drives the real ebay.de pages in a browser, so it works whether or not ebay.de offers an API for this.

### What information do I need to provide?

Required: product_id.

### What does it return?

It returns count, lines, total, removed.

### Do I need to be logged in to ebay.de?

No. It only uses pages of ebay.de that are reachable without signing in.

### Does it change anything on ebay.de, or only read data?

It makes changes on ebay.de, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ebay.de/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ebay.de/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ebay.de/remove_from_cart
