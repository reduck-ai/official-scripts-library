# List Veepee cart items

Automatically list Veepee cart items on veepee.fr. Read your Veepee cart: each item with its sale, size, quantity and price in euros, and when the cart's hold ends.

- Site: veepee.fr
- Address: `reduck/veepee.fr/list_cart_items`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Use it to check your cart before the hold on the items ends. It also gives what the Remove from Veepee cart script needs. It needs a browser signed in to veepee.fr.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/veepee.fr/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/veepee.fr/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `total` (number | null, optional)
- `expires_at` (string | null, optional)

## FAQ

### What does "List Veepee cart items" do?

Read the signed-in member's veepee.fr cart: each line's id, product, sale, size, quantity, unit and line price in euros, and the review_hash that Remove from Veepee cart needs, plus the item count, total and when the cart's hold on the items ends.

### How do I automatically list Veepee cart items on veepee.fr?

Ask an AI agent connected to Reduck to run reduck/veepee.fr/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/veepee.fr/list_cart_items

### Is there a veepee.fr API to list Veepee cart items?

You do not need one. "List Veepee cart items" drives the real veepee.fr pages in a browser, so it works whether or not veepee.fr offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, lines, total, expires_at.

### Do I need to be logged in to veepee.fr?

Yes. It acts as you on veepee.fr: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for veepee.fr.

### Does it change anything on veepee.fr, or only read data?

It only reads. It looks things up on veepee.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/veepee.fr/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/veepee.fr/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/veepee.fr/list_cart_items
