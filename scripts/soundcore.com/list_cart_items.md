# List soundcore US cart items

Automatically list soundcore US cart items on soundcore.com. List the items in the cart of the browser on the soundcore US store (soundcore.com), with no sign-in: for each line, the product, its handle and URL, the variant and its options, SKU, quantity, unit price, line subtotal, line total after the store's automatic discount, discount codes, stock state and image; plus the cart's item count, subtotal and total. An empty cart returns an empty list. Run it on a managed browser with a US proxy (browser "cloud", country "US"), in the same browser as add_to_cart: soundcore.com sends browsers from other countries to another store.

- Site: soundcore.com
- Address: `reduck/soundcore.com/list_cart_items`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/soundcore.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/soundcore.com/list_cart_items
```

## Input

It takes no input.

## Output

- `items` (array, required): In the cart's order. Empty when the cart is empty.
- `cart_count` (integer, required)
- `total` (number | null, optional): Estimated by the store before checkout.
- `currency` (string | null, optional)
- `subtotal` (number | null, optional): After the store's line discounts, before tax and shipping.

## FAQ

### What does "List soundcore US cart items" do?

List the items in the cart of the browser on the soundcore US store (soundcore.com), with no sign-in: for each line, the product, its handle and URL, the variant and its options, SKU, quantity, unit price, line subtotal, line total after the store's automatic discount, discount codes, stock state and image; plus the cart's item count, subtotal and total. An empty cart returns an empty list. Run it on a managed browser with a US proxy (browser "cloud", country "US"), in the same browser as add_to_cart: soundcore.com sends browsers from other countries to another store.

### How do I automatically list soundcore US cart items on soundcore.com?

Ask an AI agent connected to Reduck to run reduck/soundcore.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/soundcore.com/list_cart_items

### Is there a soundcore.com API to list soundcore US cart items?

You do not need one. "List soundcore US cart items" drives the real soundcore.com pages in a browser, so it works whether or not soundcore.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns items, total, currency, subtotal, cart_count.

### Do I need to be logged in to soundcore.com?

No. It only uses pages of soundcore.com that are reachable without signing in.

### Does it change anything on soundcore.com, or only read data?

It only reads. It looks things up on soundcore.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/soundcore.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/soundcore.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/soundcore.com/list_cart_items
