# List Banggood cart items

Automatically list Banggood cart items on banggood.com. List the items in the Banggood cart of this browser (no sign-in needed): each line's product id, cart line id, name, URL, image, options (e.g. Color1: White), quantity, unit price and line total (numbers and Banggood's labels), currency, ship-from warehouse, stock note, whether it is selected for checkout and whether Banggood still sells it. An empty cart returns an empty list. The cart lives in the browser, so run it in the same browser as add_to_cart.

- Site: banggood.com
- Address: `reduck/banggood.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/banggood.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/banggood.com/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required): Number of lines returned.
- `items` (array, required)

## FAQ

### What does "List Banggood cart items" do?

List the items in the Banggood cart of this browser (no sign-in needed): each line's product id, cart line id, name, URL, image, options (e.g. Color1: White), quantity, unit price and line total (numbers and Banggood's labels), currency, ship-from warehouse, stock note, whether it is selected for checkout and whether Banggood still sells it. An empty cart returns an empty list. The cart lives in the browser, so run it in the same browser as add_to_cart.

### How do I automatically list Banggood cart items on banggood.com?

Ask an AI agent connected to Reduck to run reduck/banggood.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/banggood.com/list_cart_items

### Is there a banggood.com API to list Banggood cart items?

You do not need one. "List Banggood cart items" drives the real banggood.com pages in a browser, so it works whether or not banggood.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, items.

### Do I need to be logged in to banggood.com?

No. It only uses pages of banggood.com that are reachable without signing in.

### Does it change anything on banggood.com, or only read data?

It only reads. It looks things up on banggood.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/banggood.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/banggood.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/banggood.com/list_cart_items
