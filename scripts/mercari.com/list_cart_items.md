# List the Mercari US cart

Automatically list the Mercari US cart on mercari.com. List the items in the Mercari US (mercari.com) cart of this browser: each item with id, title, URL, photo, price in US dollars, the earlier price when the seller lowered it, quantity (always 1, a listing is one item), status, coupon and seller, and one group per seller with its price summary as the cart writes it (subtotal, savings, item price, delivery, buyer protection fee), since Mercari checks out one seller at a time. No sign-in is needed. An empty cart returns empty lists.

- Site: mercari.com
- Address: `reduck/mercari.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/mercari.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/mercari.com/list_cart_items
```

## Input

It takes no input.

## Output

- `items` (array, required): Every item in the cart, one unit of each listing.
- `groups` (array, required): Mercari checks out the cart one seller at a time: one group per seller, with its price summary as the cart writes it.

## FAQ

### What does "List the Mercari US cart" do?

List the items in the Mercari US (mercari.com) cart of this browser: each item with id, title, URL, photo, price in US dollars, the earlier price when the seller lowered it, quantity (always 1, a listing is one item), status, coupon and seller, and one group per seller with its price summary as the cart writes it (subtotal, savings, item price, delivery, buyer protection fee), since Mercari checks out one seller at a time. No sign-in is needed. An empty cart returns empty lists.

### How do I automatically list the Mercari US cart on mercari.com?

Ask an AI agent connected to Reduck to run reduck/mercari.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mercari.com/list_cart_items

### Is there a mercari.com API to list the Mercari US cart?

You do not need one. "List the Mercari US cart" drives the real mercari.com pages in a browser, so it works whether or not mercari.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns items, groups.

### Do I need to be logged in to mercari.com?

No. It only uses pages of mercari.com that are reachable without signing in.

### Does it change anything on mercari.com, or only read data?

It only reads. It looks things up on mercari.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/mercari.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mercari.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/mercari.com/list_cart_items
