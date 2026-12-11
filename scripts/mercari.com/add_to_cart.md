# Add an item to the Mercari US cart

Automatically add an item to the Mercari US cart on mercari.com. Put one Mercari US (mercari.com) listing in the cart of this browser, by its id or URL, and return the cart: each item with price, coupon and seller, and one group per seller with its price summary as the cart writes it. A Mercari listing is one item, so there is no quantity and no option to choose. No sign-in is needed. An item already in the cart is left as it is and reported with already_in_cart. An item that is sold or not for sale, or an id Mercari does not know, is refused with an error that says so. On a managed browser, Mercari can refuse the add without a US proxy: run it there with country US.

- Site: mercari.com
- Address: `reduck/mercari.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/mercari.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/mercari.com/add_to_cart
```

## Input

- `id` (string, optional): Mercari item id, for example m86165518142 (id of search-products or get-product). Give id or url.
- `url` (string, optional): The item's page. Give id or url.

## Output

- `added` (boolean, required): True when this run put the item in the cart.
- `items` (array, required): Every item in the cart, one unit of each listing.
- `item_id` (string, required)
- `groups` (array, optional): Mercari checks out the cart one seller at a time: one group per seller, with its price summary as the cart writes it.
- `already_in_cart` (boolean, optional): True when the item was in the cart before the run; nothing was changed.

## FAQ

### What does "Add an item to the Mercari US cart" do?

Put one Mercari US (mercari.com) listing in the cart of this browser, by its id or URL, and return the cart: each item with price, coupon and seller, and one group per seller with its price summary as the cart writes it. A Mercari listing is one item, so there is no quantity and no option to choose. No sign-in is needed. An item already in the cart is left as it is and reported with already_in_cart. An item that is sold or not for sale, or an id Mercari does not know, is refused with an error that says so. On a managed browser, Mercari can refuse the add without a US proxy: run it there with country US.

### How do I automatically add an item to the Mercari US cart on mercari.com?

Ask an AI agent connected to Reduck to run reduck/mercari.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mercari.com/add_to_cart

### Is there a mercari.com API to add an item to the Mercari US cart?

You do not need one. "Add an item to the Mercari US cart" drives the real mercari.com pages in a browser, so it works whether or not mercari.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns added, items, groups, item_id, already_in_cart.

### Do I need to be logged in to mercari.com?

No. It only uses pages of mercari.com that are reachable without signing in.

### Does it change anything on mercari.com, or only read data?

It makes changes on mercari.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/mercari.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mercari.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/mercari.com/add_to_cart
