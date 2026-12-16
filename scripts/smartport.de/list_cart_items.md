# List the smartport.de cart

Automatically list the smartport.de cart on smartport.de. Lists the lines of the cart of the browser in the German smartport store (smartport.de opens it at smartport.com/en-de), with no sign-in needed: for each line the product, its offer (storage, colour, condition) and options, the offer id, link, quantity, price per item, price before a discount, line total and picture, plus the number of items, the subtotal and the total in EUR. An empty cart returns items empty.

- Site: smartport.de
- Address: `reduck/smartport.de/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/smartport.de/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/smartport.de/list_cart_items
```

## Input

It takes no input.

## Output

- `empty` (boolean, required): True when the cart holds nothing.
- `items` (array, required): The cart lines, in the cart's order.
- `total` (number | null, required)
- `currency` (string | null, required): EUR.
- `subtotal` (number | null, required)
- `item_count` (integer, required): Number of items, all lines together.

## FAQ

### What does "List the smartport.de cart" do?

Lists the lines of the cart of the browser in the German smartport store (smartport.de opens it at smartport.com/en-de), with no sign-in needed: for each line the product, its offer (storage, colour, condition) and options, the offer id, link, quantity, price per item, price before a discount, line total and picture, plus the number of items, the subtotal and the total in EUR. An empty cart returns items empty.

### How do I automatically list the smartport.de cart on smartport.de?

Ask an AI agent connected to Reduck to run reduck/smartport.de/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/smartport.de/list_cart_items

### Is there a smartport.de API to list the smartport.de cart?

You do not need one. "List the smartport.de cart" drives the real smartport.de pages in a browser, so it works whether or not smartport.de offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns empty, items, total, currency, subtotal, item_count.

### Do I need to be logged in to smartport.de?

No. It only uses pages of smartport.de that are reachable without signing in.

### Does it change anything on smartport.de, or only read data?

It only reads. It looks things up on smartport.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/smartport.de/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/smartport.de/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/smartport.de/list_cart_items
