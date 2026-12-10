# List the BenQ US cart

Automatically list the BenQ US cart on benq.com. List the items in the browser's BenQ US store cart (buy.benq.com/us-buy, the cart add_to_cart fills, no sign-in): each item's cart item id, SKU, name, product URL, picture, price, quantity and subtotal, with the cart total. An empty cart returns no item.

- Site: benq.com
- Address: `reduck/benq.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/benq.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/benq.com/list_cart_items
```

## Input

It takes no input.

## Output

- `items` (array, required)
- `cart_url` (string, required)
- `item_count` (integer, required): The sum of the quantities.
- `total` (number | null, optional)
- `total_text` (string | null, optional)

## FAQ

### What does "List the BenQ US cart" do?

List the items in the browser's BenQ US store cart (buy.benq.com/us-buy, the cart add_to_cart fills, no sign-in): each item's cart item id, SKU, name, product URL, picture, price, quantity and subtotal, with the cart total. An empty cart returns no item.

### How do I automatically list the BenQ US cart on benq.com?

Ask an AI agent connected to Reduck to run reduck/benq.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/benq.com/list_cart_items

### Is there a benq.com API to list the BenQ US cart?

You do not need one. "List the BenQ US cart" drives the real benq.com pages in a browser, so it works whether or not benq.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns items, total, cart_url, item_count, total_text.

### Do I need to be logged in to benq.com?

No. It only uses pages of benq.com that are reachable without signing in.

### Does it change anything on benq.com, or only read data?

It only reads. It looks things up on benq.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/benq.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/benq.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/benq.com/list_cart_items
