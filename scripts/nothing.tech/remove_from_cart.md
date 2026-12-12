# Remove a line from the Nothing US cart

Automatically remove a line from the Nothing US cart on nothing.tech. Remove one line, with all its units, from the Nothing US store (us.nothing.tech) cart of this browser, as a guest with no account, by its line id from List the Nothing US cart or Add a product to the Nothing US cart. Returns the line removed and the lines left, with the total quantity, subtotal and total in US dollars. A line id that is not in the cart, or an empty cart, fails with an error that lists the line ids the cart holds. The cart lives in the browser: run it on the same browser as the add.

- Site: nothing.tech
- Address: `reduck/nothing.tech/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/nothing.tech/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/nothing.tech/remove_from_cart
```

## Input

- `line_id` (string, required): line_id of the line to remove (gid://shopify/CartLine/...), from List the Nothing US cart or Add a product to the Nothing US cart.

## Output

- `lines` (array, required)
- `removed` (object, required)
- `total` (number | null, optional)
- `currency` (string | null, optional)
- `subtotal` (number | null, optional)
- `total_quantity` (integer | null, optional)

## FAQ

### What does "Remove a line from the Nothing US cart" do?

Remove one line, with all its units, from the Nothing US store (us.nothing.tech) cart of this browser, as a guest with no account, by its line id from List the Nothing US cart or Add a product to the Nothing US cart. Returns the line removed and the lines left, with the total quantity, subtotal and total in US dollars. A line id that is not in the cart, or an empty cart, fails with an error that lists the line ids the cart holds. The cart lives in the browser: run it on the same browser as the add.

### How do I automatically remove a line from the Nothing US cart on nothing.tech?

Ask an AI agent connected to Reduck to run reduck/nothing.tech/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/nothing.tech/remove_from_cart

### Is there a nothing.tech API to remove a line from the Nothing US cart?

You do not need one. "Remove a line from the Nothing US cart" drives the real nothing.tech pages in a browser, so it works whether or not nothing.tech offers an API for this.

### What information do I need to provide?

Required: line_id.

### What does it return?

It returns lines, total, removed, currency, subtotal, total_quantity.

### Do I need to be logged in to nothing.tech?

No. It only uses pages of nothing.tech that are reachable without signing in.

### Does it change anything on nothing.tech, or only read data?

It makes changes on nothing.tech, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/nothing.tech/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/nothing.tech/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/nothing.tech/remove_from_cart
