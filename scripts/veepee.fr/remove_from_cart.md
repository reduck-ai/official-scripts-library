# Remove from Veepee cart

Automatically remove from Veepee cart on veepee.fr. Remove one line from your Veepee cart and get the cart back.

- Site: veepee.fr
- Address: `reduck/veepee.fr/remove_from_cart`
- Updated: 2026-11-30 (v1)
- Author: Reduck AI (reduck)

## About

Use it to clean your veepee.fr cart before checkout. It takes a line from List Veepee cart items and removes it as you. If the line changed since you listed it, it refuses and changes nothing. It needs a browser signed in to Veepee.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/veepee.fr/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/veepee.fr/remove_from_cart
```

## Input

- `line_id` (string, required): The line's lineId, as List Veepee cart items returns it.
- `review_hash` (string, required): The line's review_hash from List Veepee cart items: proves the line is still what the user reviewed.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `removed` (object, required)
- `total` (number | null, optional)
- `expires_at` (string | null, optional)

## FAQ

### What does "Remove from Veepee cart" do?

Remove one line from the signed-in member's veepee.fr cart. Takes the line id and its review_hash from List Veepee cart items, refuses when the line changed since, then returns the cart.

### How do I automatically remove from Veepee cart on veepee.fr?

Ask an AI agent connected to Reduck to run reduck/veepee.fr/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/veepee.fr/remove_from_cart

### Is there a veepee.fr API to remove from Veepee cart?

You do not need one. "Remove from Veepee cart" drives the real veepee.fr pages in a browser, so it works whether or not veepee.fr offers an API for this.

### What information do I need to provide?

Required: line_id, review_hash.

### What does it return?

It returns count, lines, total, removed, expires_at.

### Do I need to be logged in to veepee.fr?

Yes. It acts as you on veepee.fr: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for veepee.fr.

### Does it change anything on veepee.fr, or only read data?

It makes changes on veepee.fr, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/veepee.fr/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/veepee.fr/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/veepee.fr/remove_from_cart
