# List the Staples cart items

Automatically list the Staples cart items on staples.com. List the items in your Staples cart, with seller, quantity, prices and the subtotal.

- Site: staples.com
- Address: `reduck/staples.com/list_cart_items`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Use it to check the cart before you buy. You get each line with its item number, name, seller, quantity, unit price and line price, plus the unit count and the item subtotal. The subtotal does not include tax or shipping. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/staples.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/staples.com/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, optional): Units in the cart.
- `lines` (array, optional)
- `total` (number | null, optional): Item subtotal, without tax or shipping.

## FAQ

### What does "List the Staples cart items" do?

Read the Staples cart: each line with its item number, offer, name, seller, quantity, unit price and line price, plus the unit count and the item subtotal without tax or shipping.

### How do I automatically list the Staples cart items on staples.com?

Ask an AI agent connected to Reduck to run reduck/staples.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/staples.com/list_cart_items

### Is there a staples.com API to list the Staples cart items?

You do not need one. "List the Staples cart items" drives the real staples.com pages in a browser, so it works whether or not staples.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, lines, total.

### Do I need to be logged in to staples.com?

No. It only uses pages of staples.com that are reachable without signing in.

### Does it change anything on staples.com, or only read data?

It only reads. It looks things up on staples.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/staples.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/staples.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/staples.com/list_cart_items
