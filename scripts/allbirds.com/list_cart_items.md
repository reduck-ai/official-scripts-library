# List Allbirds cart items

Automatically list Allbirds cart items on allbirds.com. List what is in the Allbirds cart of this browser, with the size, quantity and price of each line.

- Site: allbirds.com
- Address: `reduck/allbirds.com/list_cart_items`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Use it to review the cart before you change it. Each line also has the check code to pass to Remove from Allbirds cart. An empty cart gives no lines. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/allbirds.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/allbirds.com/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `currency` (string, required)
- `subtotal` (number, required)

## FAQ

### What does "List Allbirds cart items" do?

List the lines of this browser's Allbirds (allbirds.com) shopping cart: product, size, quantity, unit and line price in the cart's currency, and the line_key and review_hash that Remove from Allbirds cart needs. An empty cart returns no lines.

### How do I automatically list Allbirds cart items on allbirds.com?

Ask an AI agent connected to Reduck to run reduck/allbirds.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/allbirds.com/list_cart_items

### Is there a allbirds.com API to list Allbirds cart items?

You do not need one. "List Allbirds cart items" drives the real allbirds.com pages in a browser, so it works whether or not allbirds.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, lines, currency, subtotal.

### Do I need to be logged in to allbirds.com?

No. It only uses pages of allbirds.com that are reachable without signing in.

### Does it change anything on allbirds.com, or only read data?

It only reads. It looks things up on allbirds.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/allbirds.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/allbirds.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/allbirds.com/list_cart_items
