# List the Nothing US cart

Automatically list the Nothing US cart on nothing.tech. List the lines of the Nothing US store (us.nothing.tech) cart of this browser, as a guest with no account: each line with its id, variant id, SKU, product, colour or version, quantity, unit price, price before discount, line price, currency, units left in stock and picture, plus the total quantity, subtotal and total in US dollars. An empty cart returns an empty list. The cart lives in the browser: run it on the same browser as Add a product to the Nothing US cart.

- Site: nothing.tech
- Address: `reduck/nothing.tech/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/nothing.tech/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/nothing.tech/list_cart_items
```

## Input

It takes no input.

## Output

- `lines` (array, required)
- `total` (number | null, optional)
- `currency` (string | null, optional)
- `subtotal` (number | null, optional)
- `total_quantity` (integer | null, optional)

## FAQ

### What does "List the Nothing US cart" do?

List the lines of the Nothing US store (us.nothing.tech) cart of this browser, as a guest with no account: each line with its id, variant id, SKU, product, colour or version, quantity, unit price, price before discount, line price, currency, units left in stock and picture, plus the total quantity, subtotal and total in US dollars. An empty cart returns an empty list. The cart lives in the browser: run it on the same browser as Add a product to the Nothing US cart.

### How do I automatically list the Nothing US cart on nothing.tech?

Ask an AI agent connected to Reduck to run reduck/nothing.tech/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/nothing.tech/list_cart_items

### Is there a nothing.tech API to list the Nothing US cart?

You do not need one. "List the Nothing US cart" drives the real nothing.tech pages in a browser, so it works whether or not nothing.tech offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns lines, total, currency, subtotal, total_quantity.

### Do I need to be logged in to nothing.tech?

No. It only uses pages of nothing.tech that are reachable without signing in.

### Does it change anything on nothing.tech, or only read data?

It only reads. It looks things up on nothing.tech and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/nothing.tech/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/nothing.tech/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/nothing.tech/list_cart_items
