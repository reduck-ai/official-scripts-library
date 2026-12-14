# List Running Room cart items

Automatically list Running Room cart items on runningroom.com. List the items in this browser's Running Room Canada cart, with quantities and prices.

- Site: runningroom.com
- Address: `reduck/runningroom.com/list_cart_items`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Use it to review the cart before you change it. For each line you get the name, options, quantity, unit and line price in Canadian dollars, link and image, plus the item count and subtotal. Each line also has a check code to pass to Remove from Running Room cart. It reads the guest cart of the browser, so no account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/runningroom.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/runningroom.com/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `currency` (string, required)
- `subtotal` (number, required)

## FAQ

### What does "List Running Room cart items" do?

List the items in the Running Room Canada (ca.shop.runningroom.com) shopping cart of this browser: for each line its item id, SKU, name, options (colour, size), quantity, unit price and line price in Canadian dollars, link, image and a review_hash (pass it to Remove from Running Room cart), plus the item count and subtotal. It is the browser's guest cart: no sign-in. An empty cart gives an empty list.

### How do I automatically list Running Room cart items on runningroom.com?

Ask an AI agent connected to Reduck to run reduck/runningroom.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/runningroom.com/list_cart_items

### Is there a runningroom.com API to list Running Room cart items?

You do not need one. "List Running Room cart items" drives the real runningroom.com pages in a browser, so it works whether or not runningroom.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, lines, currency, subtotal.

### Do I need to be logged in to runningroom.com?

No. It only uses pages of runningroom.com that are reachable without signing in.

### Does it change anything on runningroom.com, or only read data?

It only reads. It looks things up on runningroom.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/runningroom.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/runningroom.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/runningroom.com/list_cart_items
