# List the items in the World Market cart

Automatically list the items in the World Market cart on worldmarket.com. List the items in the World Market (worldmarket.com, US) cart of this browser, as the site holds it: for each line its line id, product id (always null: the cart page names only the variant), offer id (the variant id), name, seller (always World Market), quantity, unit price and line price in US dollars, plus the number of units and the subtotal before shipping and tax. Store stock and pickup follow the store World Market picks for a new guest. The cart is the guest cart of the browser, so no sign-in is needed. An empty cart returns an empty list, a zero count and a zero total.

- Site: worldmarket.com
- Address: `reduck/worldmarket.com/list_cart_items`
- Updated: 2026-11-27 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/worldmarket.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/worldmarket.com/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required): Number of units in the cart.
- `lines` (array, required)
- `total` (number | null, required): Subtotal in US dollars, before shipping and tax.

## FAQ

### What does "List the items in the World Market cart" do?

List the items in the World Market (worldmarket.com, US) cart of this browser, as the site holds it: for each line its line id, product id (always null: the cart page names only the variant), offer id (the variant id), name, seller (always World Market), quantity, unit price and line price in US dollars, plus the number of units and the subtotal before shipping and tax. Store stock and pickup follow the store World Market picks for a new guest. The cart is the guest cart of the browser, so no sign-in is needed. An empty cart returns an empty list, a zero count and a zero total.

### How do I automatically list the items in the World Market cart on worldmarket.com?

Ask an AI agent connected to Reduck to run reduck/worldmarket.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/worldmarket.com/list_cart_items

### Is there a worldmarket.com API to list the items in the World Market cart?

You do not need one. "List the items in the World Market cart" drives the real worldmarket.com pages in a browser, so it works whether or not worldmarket.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, lines, total.

### Do I need to be logged in to worldmarket.com?

No. It only uses pages of worldmarket.com that are reachable without signing in.

### Does it change anything on worldmarket.com, or only read data?

It only reads. It looks things up on worldmarket.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/worldmarket.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/worldmarket.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/worldmarket.com/list_cart_items
