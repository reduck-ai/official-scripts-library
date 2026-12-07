# List Garmin cart items

Automatically list Garmin cart items on garmin.com. See what is in your Garmin US cart, with prices in US dollars and the subtotal.

- Site: garmin.com
- Address: `reduck/garmin.com/list_cart_items`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Use it to check a cart before you buy or remove an item. Each line gives the part number, name, variation, quantity, prices, link and image, and a key for the Remove from Garmin cart script. An empty cart gives an empty list. No account is needed: it reads the guest cart of the browser.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/garmin.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/garmin.com/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `currency` (string, required)
- `subtotal` (number, required)
- `cart_id` (string | null, optional)

## FAQ

### What does "List Garmin cart items" do?

List the items in the Garmin US (buy.garmin.com) shopping cart of this browser: for each line its line id, part number, product id, name, variation, quantity, unit price, struck-through price and line price in US dollars, link, image and a review_hash (pass it to Remove from Garmin cart), plus the item count and subtotal. It is the browser's guest cart: no sign-in. An empty cart gives an empty list.

### How do I automatically list Garmin cart items on garmin.com?

Ask an AI agent connected to Reduck to run reduck/garmin.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/garmin.com/list_cart_items

### Is there a garmin.com API to list Garmin cart items?

You do not need one. "List Garmin cart items" drives the real garmin.com pages in a browser, so it works whether or not garmin.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, lines, cart_id, currency, subtotal.

### Do I need to be logged in to garmin.com?

No. It only uses pages of garmin.com that are reachable without signing in.

### Does it change anything on garmin.com, or only read data?

It only reads. It looks things up on garmin.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/garmin.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/garmin.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/garmin.com/list_cart_items
