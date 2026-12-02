# List AJIO bag items

Automatically list AJIO bag items on ajio.com. List what is in this browser's AJIO shopping bag, with prices in Indian rupees and the subtotal.

- Site: ajio.com
- Address: `reduck/ajio.com/list_cart_items`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Use it to check the bag before you check out, or before you remove a line. For each line you get the product, colour, size, quantity and prices, plus the value that the Remove from AJIO bag script needs. An empty bag gives an empty list. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ajio.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ajio.com/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `currency` (string, required)
- `subtotal` (number, required)

## FAQ

### What does "List AJIO bag items" do?

List what is in this browser's AJIO (ajio.com, India) shopping bag: for each line its size SKU, product code, name, brand, colour, size, quantity, unit price, line price and price before discount in Indian rupees, link, image and the review_hash that Remove from AJIO bag needs, plus the item count and the subtotal. An empty bag gives an empty list.

### How do I automatically list AJIO bag items on ajio.com?

Ask an AI agent connected to Reduck to run reduck/ajio.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ajio.com/list_cart_items

### Is there a ajio.com API to list AJIO bag items?

You do not need one. "List AJIO bag items" drives the real ajio.com pages in a browser, so it works whether or not ajio.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, lines, currency, subtotal.

### Do I need to be logged in to ajio.com?

No. It only uses pages of ajio.com that are reachable without signing in.

### Does it change anything on ajio.com, or only read data?

It only reads. It looks things up on ajio.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ajio.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ajio.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ajio.com/list_cart_items
