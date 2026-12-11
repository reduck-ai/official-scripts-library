# Remove an item from the Lazada Singapore cart

Automatically remove an item from the Lazada Singapore cart on lazada.sg. Remove one line, by its SKU id, from the Lazada Singapore cart of a browser that is not signed in, through the delete button of the cart page and its confirm dialog. The whole line goes, whatever its quantity. Returns whether a line was removed, the removed line, and the cart that stays: its lines, as list_cart_items gives them, and the order summary of the cart page. When the cart has no line of this SKU, it changes nothing and returns removed false. Lazada keeps the cart of a browser that is not signed in in the storage of that browser: on a device the cart stays between runs, on a managed browser it ends with the run.

- Site: lazada.sg
- Address: `reduck/lazada.sg/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/lazada.sg/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/lazada.sg/remove_from_cart
```

## Input

- `sku_id` (string, required): The SKU id of the cart line to remove, as list_cart_items gives it. The whole line goes, whatever its quantity.

## Output

- `url` (string, required)
- `lines` (array, required): The lines that stay in the cart.
- `total` (object | null, required): The total of the order summary after the removal. Null for an empty cart.
- `sku_id` (string, required): The SKU id that was asked.
- `totals` (array, required): The rows of the order summary of the cart page after the removal. Empty for an empty cart.
- `removed` (boolean, required): True when the cart had a line of this SKU and the script removed it. False when the cart had no line of this SKU: the cart is not changed.
- `currency` (string, required): ISO 4217 code of the prices: SGD.
- `line_count` (integer, required): The number of lines that stay in the cart.
- `removed_line` (object | null, required): The line as it was before the removal. Null when the cart had no line of this SKU.

## FAQ

### What does "Remove an item from the Lazada Singapore cart" do?

Remove one line, by its SKU id, from the Lazada Singapore cart of a browser that is not signed in, through the delete button of the cart page and its confirm dialog. The whole line goes, whatever its quantity. Returns whether a line was removed, the removed line, and the cart that stays: its lines, as list_cart_items gives them, and the order summary of the cart page. When the cart has no line of this SKU, it changes nothing and returns removed false. Lazada keeps the cart of a browser that is not signed in in the storage of that browser: on a device the cart stays between runs, on a managed browser it ends with the run.

### How do I automatically remove an item from the Lazada Singapore cart on lazada.sg?

Ask an AI agent connected to Reduck to run reduck/lazada.sg/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lazada.sg/remove_from_cart

### Is there a lazada.sg API to remove an item from the Lazada Singapore cart?

You do not need one. "Remove an item from the Lazada Singapore cart" drives the real lazada.sg pages in a browser, so it works whether or not lazada.sg offers an API for this.

### What information do I need to provide?

Required: sku_id.

### What does it return?

It returns url, lines, total, sku_id, totals, removed, currency, line_count, removed_line.

### Do I need to be logged in to lazada.sg?

No. It only uses pages of lazada.sg that are reachable without signing in.

### Does it change anything on lazada.sg, or only read data?

It makes changes on lazada.sg, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/lazada.sg/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lazada.sg/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/lazada.sg/remove_from_cart
