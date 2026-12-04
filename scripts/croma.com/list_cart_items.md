# List Croma cart items

Automatically list Croma cart items on croma.com. List the items in your Croma cart with prices in rupees, subtotal, delivery and total.

- Site: croma.com
- Address: `reduck/croma.com/list_cart_items`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Use it to review the cart before you change or order it. Each line has the product name, quantity, prices, link and a check code for Remove from Croma cart. An empty cart gives an empty list. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/croma.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/croma.com/list_cart_items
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

### What does "List Croma cart items" do?

List the items in the Croma (croma.com, India) shopping cart of this browser: for each line its entry number, product code, name, quantity, unit price, struck-through price and line price in rupees, link, image and a review_hash (pass it to Remove from Croma cart), plus the item count, subtotal, delivery and total. It is the browser's guest cart: no sign-in. An empty cart gives an empty list.

### How do I automatically list Croma cart items on croma.com?

Ask an AI agent connected to Reduck to run reduck/croma.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/croma.com/list_cart_items

### Is there a croma.com API to list Croma cart items?

You do not need one. "List Croma cart items" drives the real croma.com pages in a browser, so it works whether or not croma.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, lines, total, currency, delivery, subtotal.

### Do I need to be logged in to croma.com?

No. It only uses pages of croma.com that are reachable without signing in.

### Does it change anything on croma.com, or only read data?

It only reads. It looks things up on croma.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/croma.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/croma.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/croma.com/list_cart_items
