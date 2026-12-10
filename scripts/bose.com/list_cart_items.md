# List Bose cart items

Automatically list Bose cart items on bose.com. List the items in the Bose US store (bose.com) cart of this browser, as the site holds it: the number of units, the subtotal in US dollars (before shipping and tax), and each line with its item_id and review_hash to pass to remove_from_cart, product id, variant id, name, color, seller (always Bose), quantity, unit price, list price, line price and line price before the discount, stock and link. The cart is the guest cart of the browser, so no sign-in is needed. An empty cart returns an empty list and a zero count.

- Site: bose.com
- Address: `reduck/bose.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bose.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bose.com/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required): Number of units in the cart, as the cart page counts them ("Products (n)").
- `items` (array, required): The cart lines, in page order.
- `currency` (string, required): Always USD.
- `subtotal` (number | null, required): Subtotal of the items in USD, before shipping and tax, as the Order Summary shows it. 0 for an empty cart.
- `subtotal_text` (string | null, optional): The subtotal as the page writes it, e.g. "$910.00".

## FAQ

### What does "List Bose cart items" do?

List the items in the Bose US store (bose.com) cart of this browser, as the site holds it: the number of units, the subtotal in US dollars (before shipping and tax), and each line with its item_id and review_hash to pass to remove_from_cart, product id, variant id, name, color, seller (always Bose), quantity, unit price, list price, line price and line price before the discount, stock and link. The cart is the guest cart of the browser, so no sign-in is needed. An empty cart returns an empty list and a zero count.

### How do I automatically list Bose cart items on bose.com?

Ask an AI agent connected to Reduck to run reduck/bose.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bose.com/list_cart_items

### Is there a bose.com API to list Bose cart items?

You do not need one. "List Bose cart items" drives the real bose.com pages in a browser, so it works whether or not bose.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, items, currency, subtotal, subtotal_text.

### Do I need to be logged in to bose.com?

No. It only uses pages of bose.com that are reachable without signing in.

### Does it change anything on bose.com, or only read data?

It only reads. It looks things up on bose.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bose.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bose.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bose.com/list_cart_items
