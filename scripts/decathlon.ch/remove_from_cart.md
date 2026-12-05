# Remove Decathlon Switzerland product from cart

Automatically remove Decathlon Switzerland product from cart on decathlon.ch. Remove one product from your Decathlon Switzerland cart and see what is left, with prices in Swiss francs.

- Site: decathlon.ch
- Address: `reduck/decathlon.ch/remove_from_cart`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Use it to clean up the cart before checkout. It removes the product whatever its quantity. If the line changed since you listed the cart, or is not in the cart, it refuses and removes nothing. It works in your own browser through the Reduck extension, not in a cloud browser. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decathlon.ch/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decathlon.ch/remove_from_cart
```

## Input

- `product_id` (string, required): productId of the line to remove (the sku id of the size), from List Decathlon Switzerland cart items.
- `review_hash` (string, required): reviewHash of the same line, from List Decathlon Switzerland cart items.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `total` (number | null, required)
- `removed` (boolean, required)
- `currency` (string, optional)
- `removedQuantity` (integer | null, optional)

## FAQ

### What does "Remove Decathlon Switzerland product from cart" do?

Remove one product from the Decathlon Switzerland (decathlon.ch) cart of this browser, whatever its quantity, as the cart page's delete link does. Pass the line's productId and reviewHash from List Decathlon Switzerland cart items: the removal is refused when the line changed since it was read (another quantity, seller or price) and when the product is not in the cart, so nothing else is ever removed. Returns the units removed and what is left in the cart: each line with its product id, offer id, name, seller, quantity, unit price and line price in Swiss francs, the count and the total. Works as a guest, with no account. Works in your own browser (the extension), not in a cloud browser.

### How do I automatically remove Decathlon Switzerland product from cart on decathlon.ch?

Ask an AI agent connected to Reduck to run reduck/decathlon.ch/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.ch/remove_from_cart

### Is there a decathlon.ch API to remove Decathlon Switzerland product from cart?

You do not need one. "Remove Decathlon Switzerland product from cart" drives the real decathlon.ch pages in a browser, so it works whether or not decathlon.ch offers an API for this.

### What information do I need to provide?

Required: product_id, review_hash.

### What does it return?

It returns count, lines, total, removed, currency, removedQuantity.

### Do I need to be logged in to decathlon.ch?

No. It only uses pages of decathlon.ch that are reachable without signing in.

### Does it change anything on decathlon.ch, or only read data?

It makes changes on decathlon.ch, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decathlon.ch/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.ch/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decathlon.ch/remove_from_cart
