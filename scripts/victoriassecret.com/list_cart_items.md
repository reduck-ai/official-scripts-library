# List Victoria's Secret bag items

Automatically list Victoria's Secret bag items on victoriassecret.com. List the items in your Victoria's Secret US bag, with colour, size and prices in US dollars.

- Site: victoriassecret.com
- Address: `reduck/victoriassecret.com/list_cart_items`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Use it to check the bag before you buy, or before you remove an item. You get each line with its name, colour, size, quantity, prices and status, plus the item count, subtotal and order total. Each line also has the value that the Remove from Victoria's Secret bag script needs. No account is needed: it reads the guest bag of the browser.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/victoriassecret.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/victoriassecret.com/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `currency` (string, required)
- `total` (number | null, optional)
- `subtotal` (number | null, optional)

## FAQ

### What does "List Victoria's Secret bag items" do?

List the items in the Victoria's Secret US shopping bag of this browser: for each line its line id, variant id, name, colour, size (and length or cup), quantity, unit price, struck-through price and line price in US dollars, status, link, image and a review_hash (pass it to Remove from Victoria's Secret bag), plus the item count, merchandise subtotal and order total. It is the browser's guest bag: no sign-in. An empty bag gives an empty list.

### How do I automatically list Victoria's Secret bag items on victoriassecret.com?

Ask an AI agent connected to Reduck to run reduck/victoriassecret.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/victoriassecret.com/list_cart_items

### Is there a victoriassecret.com API to list Victoria's Secret bag items?

You do not need one. "List Victoria's Secret bag items" drives the real victoriassecret.com pages in a browser, so it works whether or not victoriassecret.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, lines, total, currency, subtotal.

### Do I need to be logged in to victoriassecret.com?

No. It only uses pages of victoriassecret.com that are reachable without signing in.

### Does it change anything on victoriassecret.com, or only read data?

It only reads. It looks things up on victoriassecret.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/victoriassecret.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/victoriassecret.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/victoriassecret.com/list_cart_items
