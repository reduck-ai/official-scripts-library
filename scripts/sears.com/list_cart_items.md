# List Sears cart items

Automatically list Sears cart items on sears.com. List the items in the Sears cart of a browser that is not signed in, as the cart page shows them: for each line its cart item id (which remove_from_cart takes), product id, offer id, title, brand, seller, quantity, unit price and line total in USD, fulfilment and earliest arrival, link and picture. Also returns the number of items, the merchandise subtotal, and the shipping, tax and estimated total of the order summary when the page shows one. An empty cart returns an empty list.

- Site: sears.com
- Address: `reduck/sears.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sears.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sears.com/list_cart_items
```

## Input

It takes no input.

## Output

- `items` (array, required)
- `tax` (number | null, optional): In USD, from the order summary; null when the page shows none.
- `currency` (string, optional)
- `shipping` (number | null, optional): In USD, from the order summary; null when the page shows none.
- `subtotal` (number | null, optional): In USD.
- `item_count` (number | null, optional): The number of items the cart states.
- `estimated_total` (number | null, optional): In USD, from the order summary; null when the page shows none.

## FAQ

### What does "List Sears cart items" do?

List the items in the Sears cart of a browser that is not signed in, as the cart page shows them: for each line its cart item id (which remove_from_cart takes), product id, offer id, title, brand, seller, quantity, unit price and line total in USD, fulfilment and earliest arrival, link and picture. Also returns the number of items, the merchandise subtotal, and the shipping, tax and estimated total of the order summary when the page shows one. An empty cart returns an empty list.

### How do I automatically list Sears cart items on sears.com?

Ask an AI agent connected to Reduck to run reduck/sears.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sears.com/list_cart_items

### Is there a sears.com API to list Sears cart items?

You do not need one. "List Sears cart items" drives the real sears.com pages in a browser, so it works whether or not sears.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns tax, items, currency, shipping, subtotal, item_count, estimated_total.

### Do I need to be logged in to sears.com?

No. It only uses pages of sears.com that are reachable without signing in.

### Does it change anything on sears.com, or only read data?

It only reads. It looks things up on sears.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sears.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sears.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sears.com/list_cart_items
