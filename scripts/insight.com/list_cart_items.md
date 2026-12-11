# List Insight cart items

Automatically list Insight cart items on insight.com. List the items in this browser's Insight (insight.com, US) cart, as the cart page shows them: for each line its line id, Insight part number, manufacturer part number, name, quantity, unit price and line price in US dollars, plus the total units and the subtotal (before tax and shipping). Works signed out, as a guest: the cart lives with the browser.

- Site: insight.com
- Address: `reduck/insight.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/insight.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/insight.com/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `currency` (string, optional)
- `subtotal` (number | null, optional): In US dollars, before tax and shipping.

## FAQ

### What does "List Insight cart items" do?

List the items in this browser's Insight (insight.com, US) cart, as the cart page shows them: for each line its line id, Insight part number, manufacturer part number, name, quantity, unit price and line price in US dollars, plus the total units and the subtotal (before tax and shipping). Works signed out, as a guest: the cart lives with the browser.

### How do I automatically list Insight cart items on insight.com?

Ask an AI agent connected to Reduck to run reduck/insight.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/insight.com/list_cart_items

### Is there a insight.com API to list Insight cart items?

You do not need one. "List Insight cart items" drives the real insight.com pages in a browser, so it works whether or not insight.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, lines, currency, subtotal.

### Do I need to be logged in to insight.com?

No. It only uses pages of insight.com that are reachable without signing in.

### Does it change anything on insight.com, or only read data?

It only reads. It looks things up on insight.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/insight.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/insight.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/insight.com/list_cart_items
