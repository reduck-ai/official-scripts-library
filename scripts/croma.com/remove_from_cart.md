# Remove from Croma cart

Automatically remove from Croma cart on croma.com. Remove one line from the Croma cart and get what is left in it.

- Site: croma.com
- Address: `reduck/croma.com/remove_from_cart`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Use it to clean up a cart on Croma (India). Give it the product code and the check code that List Croma cart items gives for the line. If the line changed since you listed it, or is not in the cart, nothing is removed and the run fails. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/croma.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/croma.com/remove_from_cart
```

## Input

- `sku` (string, required): The line's product code (sku) from List Croma cart items.
- `review_hash` (string, required): The line's review_hash from List Croma cart items.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `removed_sku` (string, required)
- `total` (number | null, optional)
- `currency` (string, optional)
- `delivery` (number | null, optional)
- `subtotal` (number, optional)

## FAQ

### What does "Remove from Croma cart" do?

Remove one line from the Croma (croma.com, India) shopping cart of this browser, whatever its quantity, with the cart page's own remove button, by its product code and the review_hash that List Croma cart items gives for it, and return what is left. The review_hash makes sure the line is still the one that was reviewed (same product, quantity and price): when it changed, or the line is not in the cart, nothing is removed and the run fails with an error.

### How do I automatically remove from Croma cart on croma.com?

Ask an AI agent connected to Reduck to run reduck/croma.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/croma.com/remove_from_cart

### Is there a croma.com API to remove from Croma cart?

You do not need one. "Remove from Croma cart" drives the real croma.com pages in a browser, so it works whether or not croma.com offers an API for this.

### What information do I need to provide?

Required: sku, review_hash.

### What does it return?

It returns count, lines, total, currency, delivery, subtotal, removed_sku.

### Do I need to be logged in to croma.com?

No. It only uses pages of croma.com that are reachable without signing in.

### Does it change anything on croma.com, or only read data?

It makes changes on croma.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/croma.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/croma.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/croma.com/remove_from_cart
