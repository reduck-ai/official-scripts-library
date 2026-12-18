# List Tira cart items

Automatically list Tira cart items on tirabeauty.com. List the items in your Tira cart, with prices in Indian rupees and the cart total.

- Site: tirabeauty.com
- Address: `reduck/tirabeauty.com/list_cart_items`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Use it to check what is in the cart before you buy. Each line gives the product, seller, quantity, unit price and line price, and the total is after the discounts the site applies. An empty cart gives a count of 0. Nothing is paid or ordered. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/tirabeauty.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/tirabeauty.com/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required): The number of items in the cart, all quantities added.
- `lines` (array, required)
- `total` (number | null, required): The cart total in Indian rupees, after discounts.

## FAQ

### What does "List Tira cart items" do?

List the items in the Tira (tirabeauty.com, India) cart of this browser, as a guest: each line with its line id, product id, offer id, name, seller, quantity, unit price and line price in Indian rupees, plus the item count and the cart total after the discounts the site applies. An empty cart gives count 0 and no lines. Nothing is paid or ordered.

### How do I automatically list Tira cart items on tirabeauty.com?

Ask an AI agent connected to Reduck to run reduck/tirabeauty.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tirabeauty.com/list_cart_items

### Is there a tirabeauty.com API to list Tira cart items?

You do not need one. "List Tira cart items" drives the real tirabeauty.com pages in a browser, so it works whether or not tirabeauty.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, lines, total.

### Do I need to be logged in to tirabeauty.com?

No. It only uses pages of tirabeauty.com that are reachable without signing in.

### Does it change anything on tirabeauty.com, or only read data?

It only reads. It looks things up on tirabeauty.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/tirabeauty.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tirabeauty.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/tirabeauty.com/list_cart_items
