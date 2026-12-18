# List Tractor Supply cart items

Automatically list Tractor Supply cart items on tractorsupply.com. List the items in your Tractor Supply cart, with quantities and prices in US dollars.

- Site: tractorsupply.com
- Address: `reduck/tractorsupply.com/list_cart_items`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Use it to check the cart before you buy, or before you remove an item. You get each line with its SKU, name, quantity and prices after discounts, plus the item count, subtotal and total. Each line also has the value that the Remove from Tractor Supply cart script needs. No account is needed: it reads the guest cart of the browser.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/tractorsupply.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/tractorsupply.com/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `currency` (string, required)
- `subtotal` (number, required)
- `total` (number | null, optional)

## FAQ

### What does "List Tractor Supply cart items" do?

List the items in the Tractor Supply (tractorsupply.com) shopping cart of this browser: for each line its item id, SKU, name, quantity, unit price and line price in US dollars after discounts, image and a review_hash (pass it to Remove from Tractor Supply cart), plus the item count, subtotal and total. It is the browser's guest cart: no sign-in. An empty cart gives an empty list.

### How do I automatically list Tractor Supply cart items on tractorsupply.com?

Ask an AI agent connected to Reduck to run reduck/tractorsupply.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tractorsupply.com/list_cart_items

### Is there a tractorsupply.com API to list Tractor Supply cart items?

You do not need one. "List Tractor Supply cart items" drives the real tractorsupply.com pages in a browser, so it works whether or not tractorsupply.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, lines, total, currency, subtotal.

### Do I need to be logged in to tractorsupply.com?

No. It only uses pages of tractorsupply.com that are reachable without signing in.

### Does it change anything on tractorsupply.com, or only read data?

It only reads. It looks things up on tractorsupply.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/tractorsupply.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tractorsupply.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/tractorsupply.com/list_cart_items
