# Add to Victoria's Secret bag

Automatically add to Victoria's Secret bag on victoriassecret.com. Add a size of a Victoria's Secret product to your US shopping bag and get the bag back.

- Site: victoriassecret.com
- Address: `reduck/victoriassecret.com/add_to_cart`
- Updated: 2026-12-03 (v1)
- Author: Reduck AI (reduck)

## About

Give it the variant id from Get Victoria's Secret product and a quantity from 1 to 5. Items already in the bag stay. If the store refuses the item, for example when it is sold out, you get the store's message. Nothing is paid or ordered. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/victoriassecret.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/victoriassecret.com/add_to_cart
```

## Input

- `variant_id` (string, required): The variant id of one size of a colour, from Get Victoria's Secret product.
- `quantity` (integer, optional): How many to add, 1 to 5.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `line_id` (string, required)
- `variant_id` (string, required)
- `quantity_in_bag` (integer, required)
- `total` (number | null, optional)
- `currency` (string, optional)
- `subtotal` (number | null, optional)

## FAQ

### What does "Add to Victoria's Secret bag" do?

Add a size of a Victoria's Secret US product to the shopping bag by its variant id (from Get Victoria's Secret product), with an optional quantity from 1 to 5, and return the bag afterwards: each line with its line id, variant id, name, colour, size, quantity, prices in US dollars and a review_hash, plus the item count and totals. Works as a guest: lines already in the bag stay. Nothing is paid or ordered. A variant the store refuses (unknown, sold out) fails with the store's own message.

### How do I automatically add to Victoria's Secret bag on victoriassecret.com?

Ask an AI agent connected to Reduck to run reduck/victoriassecret.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/victoriassecret.com/add_to_cart

### Is there a victoriassecret.com API to add to Victoria's Secret bag?

You do not need one. "Add to Victoria's Secret bag" drives the real victoriassecret.com pages in a browser, so it works whether or not victoriassecret.com offers an API for this.

### What information do I need to provide?

Required: variant_id. Optional: quantity.

### What does it return?

It returns count, lines, total, line_id, currency, subtotal, variant_id, quantity_in_bag.

### Do I need to be logged in to victoriassecret.com?

No. It only uses pages of victoriassecret.com that are reachable without signing in.

### Does it change anything on victoriassecret.com, or only read data?

It makes changes on victoriassecret.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/victoriassecret.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/victoriassecret.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/victoriassecret.com/add_to_cart
