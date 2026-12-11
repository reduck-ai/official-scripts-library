# List MaxiCoffee cart items

Automatically list MaxiCoffee cart items on maxicoffee.com. List the lines of the MaxiCoffee France cart in this browser, with prices in euros and the total.

- Site: maxicoffee.com
- Address: `reduck/maxicoffee.com/list_cart_items`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Use it to check the cart before you order or remove items. For each line you get the name, brand, quantity, prices and whether it can be ordered, plus the item count and total. An empty cart gives an empty list. It reads the guest cart of the browser. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/maxicoffee.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/maxicoffee.com/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `currency` (string, required)
- `total` (number | null, optional)
- `subtotal` (string | null, optional)

## FAQ

### What does "List MaxiCoffee cart items" do?

List the items in the MaxiCoffee France (maxicoffee.com) shopping cart of this browser: for each line its line id, product id, name, brand, barcode, quantity, unit price, struck-through price and line price in euros, whether it can be ordered, image and a review_hash (pass it to Remove from MaxiCoffee cart), plus the item count and total. It is the browser's guest cart: no sign-in. An empty cart gives an empty list.

### How do I automatically list MaxiCoffee cart items on maxicoffee.com?

Ask an AI agent connected to Reduck to run reduck/maxicoffee.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/maxicoffee.com/list_cart_items

### Is there a maxicoffee.com API to list MaxiCoffee cart items?

You do not need one. "List MaxiCoffee cart items" drives the real maxicoffee.com pages in a browser, so it works whether or not maxicoffee.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, lines, total, currency, subtotal.

### Do I need to be logged in to maxicoffee.com?

No. It only uses pages of maxicoffee.com that are reachable without signing in.

### Does it change anything on maxicoffee.com, or only read data?

It only reads. It looks things up on maxicoffee.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/maxicoffee.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/maxicoffee.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/maxicoffee.com/list_cart_items
