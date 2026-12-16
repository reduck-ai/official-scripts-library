# Remove a product from the Sklum cart

Automatically remove a product from the Sklum cart on sklum.com. Remove one line from the Sklum France cart of this browser.

- Site: sklum.com
- Address: `reduck/sklum.com/remove_from_cart`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Pass the line's details from List Sklum cart items. It removes the whole line, whatever the quantity. It refuses if the line changed since you read it, or if the item is not in the cart, so nothing else is removed. It returns the item removed and the new cart count and subtotal in euros. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sklum.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sklum.com/remove_from_cart
```

## Input

- `item_id` (string, required): item_id of the line, from List Sklum cart items.
- `review_hash` (string, required): review_hash of the same line, from List Sklum cart items.

## Output

- `item_id` (string, required)
- `removed_quantity` (integer, required)
- `name` (string | null, optional)
- `currency` (string, optional)
- `cart_count` (integer, optional)
- `cart_subtotal` (number, optional)

## FAQ

### What does "Remove a product from the Sklum cart" do?

Remove one line from the Sklum France (sklum.com/fr) cart of this browser, whatever its quantity, as the cart page does. Pass the line's item_id and review_hash from List Sklum cart items: the removal is refused when the line changed since it was read (another quantity or price), and an item that is not in the cart is refused too, so nothing else is ever removed. Returns the item removed, its name, the units removed, and the cart's count and subtotal in euros afterwards. Works as a guest, with no account.

### How do I automatically remove a product from the Sklum cart on sklum.com?

Ask an AI agent connected to Reduck to run reduck/sklum.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sklum.com/remove_from_cart

### Is there a sklum.com API to remove a product from the Sklum cart?

You do not need one. "Remove a product from the Sklum cart" drives the real sklum.com pages in a browser, so it works whether or not sklum.com offers an API for this.

### What information do I need to provide?

Required: item_id, review_hash.

### What does it return?

It returns name, item_id, currency, cart_count, cart_subtotal, removed_quantity.

### Do I need to be logged in to sklum.com?

No. It only uses pages of sklum.com that are reachable without signing in.

### Does it change anything on sklum.com, or only read data?

It makes changes on sklum.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sklum.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sklum.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sklum.com/remove_from_cart
