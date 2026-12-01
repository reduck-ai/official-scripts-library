# Remove from Amazfit cart

Automatically remove from Amazfit cart on amazfit.com. Remove one line from the Amazfit US (us.amazfit.com) shopping cart of this browser, whatever its quantity, by its line id and the review_hash that List Amazfit cart items gives for it, and return what is left. The review_hash makes sure the line is still the one that was reviewed (same variant, quantity and price): when it changed, or the line is not in the cart, nothing is removed and the run fails with an error.

- Site: amazfit.com
- Address: `reduck/amazfit.com/remove_from_cart`
- Updated: 2026-11-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amazfit.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amazfit.com/remove_from_cart
```

## Input

- `line_id` (string, required): The lineId of the line, from List Amazfit cart items.
- `review_hash` (string, required): The review_hash of that line, from List Amazfit cart items.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `removed` (boolean, required)
- `subtotal` (number, required)
- `currency` (string, optional)

## FAQ

### What does "Remove from Amazfit cart" do?

Remove one line from the Amazfit US (us.amazfit.com) shopping cart of this browser, whatever its quantity, by its line id and the review_hash that List Amazfit cart items gives for it, and return what is left. The review_hash makes sure the line is still the one that was reviewed (same variant, quantity and price): when it changed, or the line is not in the cart, nothing is removed and the run fails with an error.

### How do I automatically remove from Amazfit cart on amazfit.com?

Ask an AI agent connected to Reduck to run reduck/amazfit.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazfit.com/remove_from_cart

### Is there a amazfit.com API to remove from Amazfit cart?

You do not need one. "Remove from Amazfit cart" drives the real amazfit.com pages in a browser, so it works whether or not amazfit.com offers an API for this.

### What information do I need to provide?

Required: line_id, review_hash.

### What does it return?

It returns count, lines, removed, currency, subtotal.

### Do I need to be logged in to amazfit.com?

No. It only uses pages of amazfit.com that are reachable without signing in.

### Does it change anything on amazfit.com, or only read data?

It makes changes on amazfit.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazfit.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazfit.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazfit.com/remove_from_cart
