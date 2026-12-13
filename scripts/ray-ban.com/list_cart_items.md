# List Ray-Ban bag items

Automatically list Ray-Ban bag items on ray-ban.com. List the items in the Ray-Ban US shopping bag of this browser, with prices and the total.

- Site: ray-ban.com
- Address: `reduck/ray-ban.com/list_cart_items`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Use it to check the bag before checkout. For each line you get the model name, model code, quantity, unit price, line price and link, plus the item count and the total in US dollars. Each line also has a value to pass to the script that removes it from the bag. It is the guest bag of the browser, so no account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ray-ban.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ray-ban.com/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `total` (number | null, required)
- `currency` (string, required)

## FAQ

### What does "List Ray-Ban bag items" do?

List the items in the Ray-Ban US (ray-ban.com/usa) shopping bag of this browser, as the bag page shows it: for each line its line id, product number, model name, model code, quantity, unit price, line price and struck-through line price in US dollars, link and a review_hash (pass it to Remove from Ray-Ban bag), plus the item count and total. It is the browser's guest bag: no sign-in. An empty bag gives an empty list.

### How do I automatically list Ray-Ban bag items on ray-ban.com?

Ask an AI agent connected to Reduck to run reduck/ray-ban.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ray-ban.com/list_cart_items

### Is there a ray-ban.com API to list Ray-Ban bag items?

You do not need one. "List Ray-Ban bag items" drives the real ray-ban.com pages in a browser, so it works whether or not ray-ban.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, lines, total, currency.

### Do I need to be logged in to ray-ban.com?

No. It only uses pages of ray-ban.com that are reachable without signing in.

### Does it change anything on ray-ban.com, or only read data?

It only reads. It looks things up on ray-ban.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ray-ban.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ray-ban.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ray-ban.com/list_cart_items
