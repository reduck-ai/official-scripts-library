# Remove an item from the Mercari US cart

Automatically remove an item from the Mercari US cart on mercari.com. Take one listing out of the Mercari US (mercari.com) cart of this browser, by its item id or URL, and return what is left in the cart: each item with price, coupon and seller, and one group per seller with its price summary as the cart writes it. No sign-in is needed. An item that is not in the cart is reported with was_in_cart false, and the cart is not changed. On a managed browser, Mercari can refuse the change without a US proxy: run it there with country US.

- Site: mercari.com
- Address: `reduck/mercari.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/mercari.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/mercari.com/remove_from_cart
```

## Input

- `id` (string, optional): Mercari item id, for example m86165518142 (id of search-products or get-product). Give id or url.
- `url` (string, optional): The item's page. Give id or url.

## Output

- `items` (array, required): Every item in the cart, one unit of each listing.
- `item_id` (string, required)
- `removed` (boolean, required): True when this run took the item out of the cart.
- `groups` (array, optional): Mercari checks out the cart one seller at a time: one group per seller, with its price summary as the cart writes it.
- `was_in_cart` (boolean, optional): False when the item was not in the cart; nothing was changed.

## FAQ

### What does "Remove an item from the Mercari US cart" do?

Take one listing out of the Mercari US (mercari.com) cart of this browser, by its item id or URL, and return what is left in the cart: each item with price, coupon and seller, and one group per seller with its price summary as the cart writes it. No sign-in is needed. An item that is not in the cart is reported with was_in_cart false, and the cart is not changed. On a managed browser, Mercari can refuse the change without a US proxy: run it there with country US.

### How do I automatically remove an item from the Mercari US cart on mercari.com?

Ask an AI agent connected to Reduck to run reduck/mercari.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mercari.com/remove_from_cart

### Is there a mercari.com API to remove an item from the Mercari US cart?

You do not need one. "Remove an item from the Mercari US cart" drives the real mercari.com pages in a browser, so it works whether or not mercari.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns items, groups, item_id, removed, was_in_cart.

### Do I need to be logged in to mercari.com?

No. It only uses pages of mercari.com that are reachable without signing in.

### Does it change anything on mercari.com, or only read data?

It makes changes on mercari.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/mercari.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mercari.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/mercari.com/remove_from_cart
