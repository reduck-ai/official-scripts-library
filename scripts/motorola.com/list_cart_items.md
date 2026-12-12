# List the Motorola US cart

Automatically list the Motorola US cart on motorola.com. List the lines of the Motorola US store (motorola.com/us) cart of this browser, as a guest with no account: each line with its id, part number, name, colour, storage, memory, quantity, the most units Motorola sells per order, unit price, regular unit price, line price, discount, status, stock, product link and picture, plus the item count, subtotal, savings and total in US dollars. An empty cart returns an empty list. The cart lives in the browser: run it on the same browser as Add a product to the Motorola US cart.

- Site: motorola.com
- Address: `reduck/motorola.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/motorola.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/motorola.com/list_cart_items
```

## Input

It takes no input.

## Output

- `lines` (array, required)
- `count` (integer | null, optional)
- `total` (number | null, optional): In US dollars, before tax and shipping.
- `savings` (number | null, optional): Instant savings, in US dollars.
- `currency` (string | null, optional)
- `subtotal` (number | null, optional): In US dollars, at regular prices.

## FAQ

### What does "List the Motorola US cart" do?

List the lines of the Motorola US store (motorola.com/us) cart of this browser, as a guest with no account: each line with its id, part number, name, colour, storage, memory, quantity, the most units Motorola sells per order, unit price, regular unit price, line price, discount, status, stock, product link and picture, plus the item count, subtotal, savings and total in US dollars. An empty cart returns an empty list. The cart lives in the browser: run it on the same browser as Add a product to the Motorola US cart.

### How do I automatically list the Motorola US cart on motorola.com?

Ask an AI agent connected to Reduck to run reduck/motorola.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/motorola.com/list_cart_items

### Is there a motorola.com API to list the Motorola US cart?

You do not need one. "List the Motorola US cart" drives the real motorola.com pages in a browser, so it works whether or not motorola.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, lines, total, savings, currency, subtotal.

### Do I need to be logged in to motorola.com?

No. It only uses pages of motorola.com that are reachable without signing in.

### Does it change anything on motorola.com, or only read data?

It only reads. It looks things up on motorola.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/motorola.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/motorola.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/motorola.com/list_cart_items
