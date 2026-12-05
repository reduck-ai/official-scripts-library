# List the items in the Darty cart

Automatically list the items in the Darty cart on darty.com. List the Darty cart of this browser: each line with its name, seller, quantity and prices in euros.

- Site: darty.com
- Address: `reduck/darty.com/list_cart_items`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Use it to check the cart before you remove items or order. You get the number of units and the subtotal before delivery and services. An empty cart gives zero lines. Nothing is paid or ordered. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/darty.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/darty.com/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `subtotal` (number, required)
- `currency` (string, optional)

## FAQ

### What does "List the items in the Darty cart" do?

List the Darty.com (France) cart of this browser, as a guest: for each line its line id, product id, offer id (for a marketplace seller's offer), name, brand, seller, condition, quantity, unit price, line price and struck-through price in euros, link, image and the review_hash that Remove a product from the Darty cart asks for, plus the number of units and the subtotal before delivery and services. An empty cart gives count 0 and no lines. Nothing is paid or ordered.

### How do I automatically list the items in the Darty cart on darty.com?

Ask an AI agent connected to Reduck to run reduck/darty.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/darty.com/list_cart_items

### Is there a darty.com API to list the items in the Darty cart?

You do not need one. "List the items in the Darty cart" drives the real darty.com pages in a browser, so it works whether or not darty.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, lines, currency, subtotal.

### Do I need to be logged in to darty.com?

No. It only uses pages of darty.com that are reachable without signing in.

### Does it change anything on darty.com, or only read data?

It only reads. It looks things up on darty.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/darty.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/darty.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/darty.com/list_cart_items
