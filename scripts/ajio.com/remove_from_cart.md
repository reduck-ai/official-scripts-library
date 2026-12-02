# Remove from AJIO bag

Automatically remove from AJIO bag on ajio.com. Remove one line from this browser's AJIO shopping bag and see what is left.

- Site: ajio.com
- Address: `reduck/ajio.com/remove_from_cart`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Use it after you list the bag with the List AJIO bag items script. It removes the full line, whatever its quantity. If the line changed since you listed it (quantity or price), or it is not in the bag, nothing is removed and the run fails. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ajio.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ajio.com/remove_from_cart
```

## Input

- `sku` (string, required): The line's sku from List AJIO bag items.
- `review_hash` (string, required): The line's review_hash from List AJIO bag items.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `removed_sku` (string, required)
- `currency` (string, optional)
- `subtotal` (number, optional)

## FAQ

### What does "Remove from AJIO bag" do?

Remove one line from this browser's AJIO (ajio.com, India) shopping bag, whatever its quantity, by its size SKU and the review_hash that List AJIO bag items gives for it, as the bag page's Delete button does, and return what is left. The review_hash makes sure the line is still the one that was reviewed (same SKU, quantity and price): when it changed, or the line is not in the bag, nothing is removed and the run fails with an error.

### How do I automatically remove from AJIO bag on ajio.com?

Ask an AI agent connected to Reduck to run reduck/ajio.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ajio.com/remove_from_cart

### Is there a ajio.com API to remove from AJIO bag?

You do not need one. "Remove from AJIO bag" drives the real ajio.com pages in a browser, so it works whether or not ajio.com offers an API for this.

### What information do I need to provide?

Required: sku, review_hash.

### What does it return?

It returns count, lines, currency, subtotal, removed_sku.

### Do I need to be logged in to ajio.com?

No. It only uses pages of ajio.com that are reachable without signing in.

### Does it change anything on ajio.com, or only read data?

It makes changes on ajio.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ajio.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ajio.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ajio.com/remove_from_cart
