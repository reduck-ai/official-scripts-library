# List Target.com cart items

Automatically list Target.com cart items on target.com. List the items in the Target.com cart of this browser, as the site holds it: for each line its line id, product id (tcin), name, seller, quantity, unit price and line price in dollars, plus the number of items and the cart subtotal before shipping and tax. The cart is the guest cart of the browser, so no sign-in is needed. An empty cart returns an empty list and a zero count.

- Site: target.com
- Address: `reduck/target.com/list_cart_items`
- Updated: 2026-11-25 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/target.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/target.com/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `total` (number | null, required)

## FAQ

### What does "List Target.com cart items" do?

List the items in the Target.com cart of this browser, as the site holds it: for each line its line id, product id (tcin), name, seller, quantity, unit price and line price in dollars, plus the number of items and the cart subtotal before shipping and tax. The cart is the guest cart of the browser, so no sign-in is needed. An empty cart returns an empty list and a zero count.

### How do I automatically list Target.com cart items on target.com?

Ask an AI agent connected to Reduck to run reduck/target.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/target.com/list_cart_items

### Is there a target.com API to list Target.com cart items?

You do not need one. "List Target.com cart items" drives the real target.com pages in a browser, so it works whether or not target.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, lines, total.

### Do I need to be logged in to target.com?

No. It only uses pages of target.com that are reachable without signing in.

### Does it change anything on target.com, or only read data?

It only reads. It looks things up on target.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/target.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/target.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/target.com/list_cart_items
