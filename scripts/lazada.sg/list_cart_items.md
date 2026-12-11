# List Lazada Singapore cart items

Automatically list Lazada Singapore cart items on lazada.sg. List the items in the Lazada Singapore cart of a browser that is not signed in, as its cart page shows them: for each line, the item and SKU ids, title, variant, picture, quantity and its limits, unit price and price before discount in SGD with the discount label, seller, whether it is selected for checkout, and when it was added. Also returns the order summary of the page (subtotal, amount saved, total). Lazada keeps the cart of a browser that is not signed in in the storage of that browser: on a device the cart stays between runs, on a managed browser it ends with the run.

- Site: lazada.sg
- Address: `reduck/lazada.sg/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/lazada.sg/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/lazada.sg/list_cart_items
```

## Input

It takes no input.

## Output

- `url` (string, required): The cart page read.
- `lines` (array, required): The lines of the cart, in the order of the cart page data.
- `total` (object | null, required): The total of the order summary. Null for an empty cart.
- `totals` (array, required): The rows of the order summary of the page (Subtotal (16 items), Saved), with the label of the page. Empty for an empty cart.
- `currency` (string, required): ISO 4217 code of the prices: SGD.
- `line_count` (integer, required): The number of lines (variants) in the cart.

## FAQ

### What does "List Lazada Singapore cart items" do?

List the items in the Lazada Singapore cart of a browser that is not signed in, as its cart page shows them: for each line, the item and SKU ids, title, variant, picture, quantity and its limits, unit price and price before discount in SGD with the discount label, seller, whether it is selected for checkout, and when it was added. Also returns the order summary of the page (subtotal, amount saved, total). Lazada keeps the cart of a browser that is not signed in in the storage of that browser: on a device the cart stays between runs, on a managed browser it ends with the run.

### How do I automatically list Lazada Singapore cart items on lazada.sg?

Ask an AI agent connected to Reduck to run reduck/lazada.sg/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lazada.sg/list_cart_items

### Is there a lazada.sg API to list Lazada Singapore cart items?

You do not need one. "List Lazada Singapore cart items" drives the real lazada.sg pages in a browser, so it works whether or not lazada.sg offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns url, lines, total, totals, currency, line_count.

### Do I need to be logged in to lazada.sg?

No. It only uses pages of lazada.sg that are reachable without signing in.

### Does it change anything on lazada.sg, or only read data?

It only reads. It looks things up on lazada.sg and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/lazada.sg/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lazada.sg/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/lazada.sg/list_cart_items
