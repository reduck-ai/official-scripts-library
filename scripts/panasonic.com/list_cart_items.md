# List Panasonic cart items

Automatically list Panasonic cart items on panasonic.com. List the items in this browser's cart on the Panasonic US store (shop.panasonic.com), as the store holds it: the number of units, the subtotal in US dollars (before shipping and tax), and each line with its item_id and review_hash (to pass to remove_from_cart), variant id, product id, handle, URL, name, options, model number (SKU), picture, quantity, unit price, regular price when the line is discounted, line price and the discounts applied. The cart is the guest cart of the browser, so no sign-in is needed. An empty cart returns an empty list and a zero count.

- Site: panasonic.com
- Address: `reduck/panasonic.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/panasonic.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/panasonic.com/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required): The number of units in the cart.
- `items` (array, required)
- `currency` (string, optional)
- `subtotal` (number | null, optional): In USD, before shipping and tax.

## FAQ

### What does "List Panasonic cart items" do?

List the items in this browser's cart on the Panasonic US store (shop.panasonic.com), as the store holds it: the number of units, the subtotal in US dollars (before shipping and tax), and each line with its item_id and review_hash (to pass to remove_from_cart), variant id, product id, handle, URL, name, options, model number (SKU), picture, quantity, unit price, regular price when the line is discounted, line price and the discounts applied. The cart is the guest cart of the browser, so no sign-in is needed. An empty cart returns an empty list and a zero count.

### How do I automatically list Panasonic cart items on panasonic.com?

Ask an AI agent connected to Reduck to run reduck/panasonic.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/panasonic.com/list_cart_items

### Is there a panasonic.com API to list Panasonic cart items?

You do not need one. "List Panasonic cart items" drives the real panasonic.com pages in a browser, so it works whether or not panasonic.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, items, currency, subtotal.

### Do I need to be logged in to panasonic.com?

No. It only uses pages of panasonic.com that are reachable without signing in.

### Does it change anything on panasonic.com, or only read data?

It only reads. It looks things up on panasonic.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/panasonic.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/panasonic.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/panasonic.com/list_cart_items
