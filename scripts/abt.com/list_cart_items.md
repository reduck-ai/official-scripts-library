# List Abt cart items

Automatically list Abt cart items on abt.com. List the items in the browser's Abt (abt.com) cart, which needs no sign-in: each line's product id, title, brand, Abt model, unit price in US dollars, quantity, category path, product link and picture, plus the cart id, the number of units, the subtotal and the total as the site states them. An empty cart returns an empty list. Shipping and tax are not known until a ZIP code is given at checkout, so the total is the site's own figure before them.

- Site: abt.com
- Address: `reduck/abt.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/abt.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/abt.com/list_cart_items
```

## Input

It takes no input.

## Output

- `items` (array, required): The cart lines in the site's order; empty for an empty cart.
- `item_count` (integer | null, required): Units in the cart, as the site counts them.
- `total` (number | null, optional): The site's total before shipping and tax are known.
- `cart_id` (string | null, optional): The site's id for the cart.
- `currency` (string | null, optional)
- `subtotal` (number | null, optional)

## FAQ

### What does "List Abt cart items" do?

List the items in the browser's Abt (abt.com) cart, which needs no sign-in: each line's product id, title, brand, Abt model, unit price in US dollars, quantity, category path, product link and picture, plus the cart id, the number of units, the subtotal and the total as the site states them. An empty cart returns an empty list. Shipping and tax are not known until a ZIP code is given at checkout, so the total is the site's own figure before them.

### How do I automatically list Abt cart items on abt.com?

Ask an AI agent connected to Reduck to run reduck/abt.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/abt.com/list_cart_items

### Is there a abt.com API to list Abt cart items?

You do not need one. "List Abt cart items" drives the real abt.com pages in a browser, so it works whether or not abt.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns items, total, cart_id, currency, subtotal, item_count.

### Do I need to be logged in to abt.com?

No. It only uses pages of abt.com that are reachable without signing in.

### Does it change anything on abt.com, or only read data?

It only reads. It looks things up on abt.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/abt.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/abt.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/abt.com/list_cart_items
