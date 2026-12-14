# List Reliance Digital cart items

Automatically list Reliance Digital cart items on reliancedigital.in. See what is in the Reliance Digital cart of this browser, with prices in rupees, delivery and the total.

- Site: reliancedigital.in
- Address: `reduck/reliancedigital.in/list_cart_items`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

For each line you get the item, size, quantity, price, struck-through price, link, image and a check code for the Remove from Reliance Digital cart script. You also get the subtotal, the delivery cost and the total. An empty cart gives an empty list. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/reliancedigital.in/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/reliancedigital.in/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `currency` (string, required)
- `subtotal` (number, required)
- `total` (number | null, optional)
- `delivery` (number | null, optional)

## FAQ

### What does "List Reliance Digital cart items" do?

List the items in the Reliance Digital (reliancedigital.in, India) shopping cart of this browser: for each line its item id, size, slug, name, quantity, unit price, struck-through price and line price in rupees, link, image and a review_hash (pass it to Remove from Reliance Digital cart), plus the item count, subtotal, delivery and total. It is the browser's guest cart: no sign-in. An empty cart gives an empty list.

### How do I automatically list Reliance Digital cart items on reliancedigital.in?

Ask an AI agent connected to Reduck to run reduck/reliancedigital.in/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/reliancedigital.in/list_cart_items

### Is there a reliancedigital.in API to list Reliance Digital cart items?

You do not need one. "List Reliance Digital cart items" drives the real reliancedigital.in pages in a browser, so it works whether or not reliancedigital.in offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, lines, total, currency, delivery, subtotal.

### Do I need to be logged in to reliancedigital.in?

No. It only uses pages of reliancedigital.in that are reachable without signing in.

### Does it change anything on reliancedigital.in, or only read data?

It only reads. It looks things up on reliancedigital.in and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/reliancedigital.in/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/reliancedigital.in/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/reliancedigital.in/list_cart_items
