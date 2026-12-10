# List CDW cart items

Automatically list CDW cart items on cdw.com. List the items in this browser's CDW (cdw.com, US) cart, as the cart page shows them: for each line its line id (which remove_from_cart takes), CDW product code and link, name, manufacturer part number, picture, quantity, unit price, price before discount and price label, line price in US dollars, and the stock and delivery lines as written. Also returns the total units and the subtotal (before tax and shipping). Works signed out: the cart lives with the browser. An empty cart returns count 0 and an empty list.

- Site: cdw.com
- Address: `reduck/cdw.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cdw.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cdw.com/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required): Total quantity across the lines.
- `lines` (array, required)
- `currency` (string, optional)
- `subtotal` (number | null, optional): In US dollars, before tax and shipping; null for an empty cart.

## FAQ

### What does "List CDW cart items" do?

List the items in this browser's CDW (cdw.com, US) cart, as the cart page shows them: for each line its line id (which remove_from_cart takes), CDW product code and link, name, manufacturer part number, picture, quantity, unit price, price before discount and price label, line price in US dollars, and the stock and delivery lines as written. Also returns the total units and the subtotal (before tax and shipping). Works signed out: the cart lives with the browser. An empty cart returns count 0 and an empty list.

### How do I automatically list CDW cart items on cdw.com?

Ask an AI agent connected to Reduck to run reduck/cdw.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cdw.com/list_cart_items

### Is there a cdw.com API to list CDW cart items?

You do not need one. "List CDW cart items" drives the real cdw.com pages in a browser, so it works whether or not cdw.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, lines, currency, subtotal.

### Do I need to be logged in to cdw.com?

No. It only uses pages of cdw.com that are reachable without signing in.

### Does it change anything on cdw.com, or only read data?

It only reads. It looks things up on cdw.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cdw.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cdw.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cdw.com/list_cart_items
