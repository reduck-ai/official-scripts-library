# List the Daily Steals cart

Automatically list the Daily Steals cart on dailysteals.com. Lists the items in the Daily Steals (dailysteals.com) cart of the browser, as the cart page shows them: cart item id (what remove_from_cart takes), product id, variant id, SKU, title, brand, URL, picture, chosen options, quantity, unit price, MSRP, line total and whether it is out of stock, plus the subtotal and currency. Works without sign-in: the cart belongs to the browser. An empty cart returns an empty list.

- Site: dailysteals.com
- Address: `reduck/dailysteals.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dailysteals.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dailysteals.com/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required): Total units in the cart.
- `items` (array, required): The lines of the cart, in the order of the cart page.
- `currency` (string, required): Currency code, e.g. USD.
- `cart_id` (string | null, optional): The shop's id of the cart; null when the browser has no cart.
- `subtotal` (number | null, optional): Subtotal of the cart, in currency.

## FAQ

### What does "List the Daily Steals cart" do?

Lists the items in the Daily Steals (dailysteals.com) cart of the browser, as the cart page shows them: cart item id (what remove_from_cart takes), product id, variant id, SKU, title, brand, URL, picture, chosen options, quantity, unit price, MSRP, line total and whether it is out of stock, plus the subtotal and currency. Works without sign-in: the cart belongs to the browser. An empty cart returns an empty list.

### How do I automatically list the Daily Steals cart on dailysteals.com?

Ask an AI agent connected to Reduck to run reduck/dailysteals.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dailysteals.com/list_cart_items

### Is there a dailysteals.com API to list the Daily Steals cart?

You do not need one. "List the Daily Steals cart" drives the real dailysteals.com pages in a browser, so it works whether or not dailysteals.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, items, cart_id, currency, subtotal.

### Do I need to be logged in to dailysteals.com?

No. It only uses pages of dailysteals.com that are reachable without signing in.

### Does it change anything on dailysteals.com, or only read data?

It only reads. It looks things up on dailysteals.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dailysteals.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dailysteals.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dailysteals.com/list_cart_items
