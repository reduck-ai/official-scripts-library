# List Decathlon Switzerland cart items

Automatically list Decathlon Switzerland cart items on decathlon.ch. See what is in the Decathlon Switzerland cart of this browser, with prices and the total in Swiss francs.

- Site: decathlon.ch
- Address: `reduck/decathlon.ch/list_cart_items`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Use it to check the cart before you buy, or before you remove a product. Each line has the product, size, seller, quantity, unit price and line price, plus the item count and the total without delivery. It works only in your own browser, through the Reduck extension. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decathlon.ch/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decathlon.ch/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `total` (number | null, required)
- `currency` (string, required)

## FAQ

### What does "List Decathlon Switzerland cart items" do?

List the items in the Decathlon Switzerland (decathlon.ch) cart of this browser, as the site holds it: for each line its line id, product id (the sku id of the exact size), offer id, name, seller, quantity, unit price and line price in Swiss francs, and the reviewHash that Remove Decathlon Switzerland product from cart needs, plus the number of items and the total, delivery not included. The cart is the guest cart of the browser, so no sign-in is needed. An empty cart returns an empty list and a zero count. Works in your own browser (the extension), not in a cloud browser.

### How do I automatically list Decathlon Switzerland cart items on decathlon.ch?

Ask an AI agent connected to Reduck to run reduck/decathlon.ch/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.ch/list_cart_items

### Is there a decathlon.ch API to list Decathlon Switzerland cart items?

You do not need one. "List Decathlon Switzerland cart items" drives the real decathlon.ch pages in a browser, so it works whether or not decathlon.ch offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, lines, total, currency.

### Do I need to be logged in to decathlon.ch?

No. It only uses pages of decathlon.ch that are reachable without signing in.

### Does it change anything on decathlon.ch, or only read data?

It only reads. It looks things up on decathlon.ch and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decathlon.ch/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.ch/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decathlon.ch/list_cart_items
