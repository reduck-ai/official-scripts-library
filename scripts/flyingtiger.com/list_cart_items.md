# List the Flying Tiger cart

Automatically list the Flying Tiger cart on flyingtiger.com. See what is in your Flying Tiger Copenhagen cart, with each item's price and the total.

- Site: flyingtiger.com
- Address: `reduck/flyingtiger.com/list_cart_items`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Use it to check a cart before you buy. Each line gives the product, variant, name, seller, quantity and prices, and the total comes with its currency. The cart stays with the browser, so a new browser has an empty cart. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/flyingtiger.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/flyingtiger.com/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required): The number of items in the cart, all quantities added.
- `lines` (array, required)
- `total` (number | null, required): The cart total, in the currency below.
- `currency` (string | null, required)

## FAQ

### What does "List the Flying Tiger cart" do?

List the items in the Flying Tiger Copenhagen (flyingtiger.com) cart of this browser: the item count, the total and its currency, and each line with its line id, product id, offer id (the variant), name, seller, quantity, unit price and line price. Works as a guest, with no account: the cart stays with the browser, so a new browser has an empty cart. An empty cart gives an empty list.

### How do I automatically list the Flying Tiger cart on flyingtiger.com?

Ask an AI agent connected to Reduck to run reduck/flyingtiger.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/flyingtiger.com/list_cart_items

### Is there a flyingtiger.com API to list the Flying Tiger cart?

You do not need one. "List the Flying Tiger cart" drives the real flyingtiger.com pages in a browser, so it works whether or not flyingtiger.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, lines, total, currency.

### Do I need to be logged in to flyingtiger.com?

No. It only uses pages of flyingtiger.com that are reachable without signing in.

### Does it change anything on flyingtiger.com, or only read data?

It only reads. It looks things up on flyingtiger.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/flyingtiger.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/flyingtiger.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/flyingtiger.com/list_cart_items
