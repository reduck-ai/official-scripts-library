# List Razer US store cart items

Automatically list Razer US store cart items on razer.com. List the items in the Razer US store (razer.com) cart of the browser, signed in or not: each line with its part number, title, URL, quantity, line total, total before discount and regular unit price, plus the cart's line count and totals in USD. A browser with no cart, or whose cart the store no longer serves (the cart page then shows no cart), returns items empty with has_cart false.

- Site: razer.com
- Address: `reduck/razer.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/razer.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/razer.com/list_cart_items
```

## Input

It takes no input.

## Output

- `cart` (object, required)
- `items` (array, required)
- `has_cart` (boolean, required): False when the browser has no cart the store serves: the cart page shows none.
- `reason` (string | null, optional): Why there is no cart: no_cart (the browser never made one) or refused (the store no longer serves the cart this browser holds).

## FAQ

### What does "List Razer US store cart items" do?

List the items in the Razer US store (razer.com) cart of the browser, signed in or not: each line with its part number, title, URL, quantity, line total, total before discount and regular unit price, plus the cart's line count and totals in USD. A browser with no cart, or whose cart the store no longer serves (the cart page then shows no cart), returns items empty with has_cart false.

### How do I automatically list Razer US store cart items on razer.com?

Ask an AI agent connected to Reduck to run reduck/razer.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/razer.com/list_cart_items

### Is there a razer.com API to list Razer US store cart items?

You do not need one. "List Razer US store cart items" drives the real razer.com pages in a browser, so it works whether or not razer.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns cart, items, reason, has_cart.

### Do I need to be logged in to razer.com?

No. It only uses pages of razer.com that are reachable without signing in.

### Does it change anything on razer.com, or only read data?

It only reads. It looks things up on razer.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/razer.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/razer.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/razer.com/list_cart_items
