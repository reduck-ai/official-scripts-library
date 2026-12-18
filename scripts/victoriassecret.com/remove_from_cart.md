# Remove from Victoria's Secret bag

Automatically remove from Victoria's Secret bag on victoriassecret.com. Remove one line from your Victoria's Secret US shopping bag and see what is left.

- Site: victoriassecret.com
- Address: `reduck/victoriassecret.com/remove_from_cart`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Use it to clean up the bag before checkout. It removes the whole line, whatever its quantity, and returns the bag afterwards. If the line changed since you listed the bag, or is not in the bag, it removes nothing and fails with an error. It acts on the bag of this browser. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/victoriassecret.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/victoriassecret.com/remove_from_cart
```

## Input

- `line_id` (string, required): The line_id of the line, from List Victoria's Secret bag items.
- `review_hash` (string, required): The review_hash of that line, from List Victoria's Secret bag items.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `removed` (boolean, required)
- `total` (number | null, optional)
- `currency` (string, optional)
- `subtotal` (number | null, optional)

## FAQ

### What does "Remove from Victoria's Secret bag" do?

Remove one line from the Victoria's Secret US shopping bag of this browser, whatever its quantity, by its line id and the review_hash that List Victoria's Secret bag items gives for it, and return what is left. The review_hash makes sure the line is still the one that was reviewed (same variant, quantity and price): when it changed, or the line is not in the bag, nothing is removed and the run fails with an error.

### How do I automatically remove from Victoria's Secret bag on victoriassecret.com?

Ask an AI agent connected to Reduck to run reduck/victoriassecret.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/victoriassecret.com/remove_from_cart

### Is there a victoriassecret.com API to remove from Victoria's Secret bag?

You do not need one. "Remove from Victoria's Secret bag" drives the real victoriassecret.com pages in a browser, so it works whether or not victoriassecret.com offers an API for this.

### What information do I need to provide?

Required: line_id, review_hash.

### What does it return?

It returns count, lines, total, removed, currency, subtotal.

### Do I need to be logged in to victoriassecret.com?

No. It only uses pages of victoriassecret.com that are reachable without signing in.

### Does it change anything on victoriassecret.com, or only read data?

It makes changes on victoriassecret.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/victoriassecret.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/victoriassecret.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/victoriassecret.com/remove_from_cart
