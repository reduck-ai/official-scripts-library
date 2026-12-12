# Remove a line from the Motorola US cart

Automatically remove a line from the Motorola US cart on motorola.com. Remove one line, with all its units, from the Motorola US store (motorola.com/us) cart of this browser, as a guest with no account, by its line id from List the Motorola US cart or Add a product to the Motorola US cart. Returns the line removed and the lines left in the cart, with the item count, subtotal, savings and total in US dollars. A line id that is not in the cart, or an empty cart, fails with an error that lists the line ids the cart holds. The cart lives in the browser: run it on the same browser as the add.

- Site: motorola.com
- Address: `reduck/motorola.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/motorola.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/motorola.com/remove_from_cart
```

## Input

- `line_id` (string, required): line_id of the line to remove, from List the Motorola US cart or Add a product to the Motorola US cart.

## Output

- `lines` (array, required)
- `removed` (object, required)
- `count` (integer | null, optional)
- `total` (number | null, optional): In US dollars, before tax and shipping.
- `savings` (number | null, optional): In US dollars.
- `currency` (string | null, optional)
- `subtotal` (number | null, optional): In US dollars, at regular prices.

## FAQ

### What does "Remove a line from the Motorola US cart" do?

Remove one line, with all its units, from the Motorola US store (motorola.com/us) cart of this browser, as a guest with no account, by its line id from List the Motorola US cart or Add a product to the Motorola US cart. Returns the line removed and the lines left in the cart, with the item count, subtotal, savings and total in US dollars. A line id that is not in the cart, or an empty cart, fails with an error that lists the line ids the cart holds. The cart lives in the browser: run it on the same browser as the add.

### How do I automatically remove a line from the Motorola US cart on motorola.com?

Ask an AI agent connected to Reduck to run reduck/motorola.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/motorola.com/remove_from_cart

### Is there a motorola.com API to remove a line from the Motorola US cart?

You do not need one. "Remove a line from the Motorola US cart" drives the real motorola.com pages in a browser, so it works whether or not motorola.com offers an API for this.

### What information do I need to provide?

Required: line_id.

### What does it return?

It returns count, lines, total, removed, savings, currency, subtotal.

### Do I need to be logged in to motorola.com?

No. It only uses pages of motorola.com that are reachable without signing in.

### Does it change anything on motorola.com, or only read data?

It makes changes on motorola.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/motorola.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/motorola.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/motorola.com/remove_from_cart
