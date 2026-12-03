# List Bombas cart items

Automatically list Bombas cart items on bombas.com. List what is in the Bombas cart of this browser, with the color, size, quantity and price of each line.

- Site: bombas.com
- Address: `reduck/bombas.com/list_cart_items`
- Updated: 2026-12-02 (v1)
- Author: Reduck AI (reduck)

## About

Use it to review the cart before you change it. Prices are in the currency the site uses for the visitor's country. Each line also has the check code to pass to Remove from Bombas cart. A browser with no cart gives no lines. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bombas.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bombas.com/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `currency` (string, required)
- `subtotal` (number, required)

## FAQ

### What does "List Bombas cart items" do?

List the lines of this browser's Bombas (bombas.com) cart: product, variant (color and size), quantity, unit and line price in the cart's currency (the site prices a visitor's cart for their country), and the line_id and review_hash that Remove from Bombas cart needs. A browser with no cart returns no lines.

### How do I automatically list Bombas cart items on bombas.com?

Ask an AI agent connected to Reduck to run reduck/bombas.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bombas.com/list_cart_items

### Is there a bombas.com API to list Bombas cart items?

You do not need one. "List Bombas cart items" drives the real bombas.com pages in a browser, so it works whether or not bombas.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, lines, currency, subtotal.

### Do I need to be logged in to bombas.com?

No. It only uses pages of bombas.com that are reachable without signing in.

### Does it change anything on bombas.com, or only read data?

It only reads. It looks things up on bombas.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bombas.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bombas.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bombas.com/list_cart_items
