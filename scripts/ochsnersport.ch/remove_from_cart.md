# Remove a product from the Ochsner Sport cart

Automatically remove a product from the Ochsner Sport cart on ochsnersport.ch. Remove one line from your Ochsner Sport cart and see the cart's count and total in Swiss francs afterwards.

- Site: ochsnersport.ch
- Address: `reduck/ochsnersport.ch/remove_from_cart`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Use it to clean up the cart before checkout. It removes the whole line, whatever its quantity. If the line changed since you listed the cart, or is not in the cart, it refuses and removes nothing. It works as a guest. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ochsnersport.ch/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ochsnersport.ch/remove_from_cart
```

## Input

- `line_id` (string, required): line_id of the line, from List the items in the Ochsner Sport cart.
- `review_hash` (string, required): review_hash of the same line, from List the items in the Ochsner Sport cart.

## Output

- `line_id` (string, required)
- `removed_quantity` (integer, required)
- `name` (string | null, optional)
- `size` (string | null, optional)
- `currency` (string, optional)
- `cart_count` (integer, optional)
- `cart_subtotal` (number, optional)

## FAQ

### What does "Remove a product from the Ochsner Sport cart" do?

Remove one line from the Ochsner Sport (ochsnersport.ch, Switzerland) cart of this browser, whatever its quantity, as the cart page does. Pass the line's line_id and review_hash from List the items in the Ochsner Sport cart: the removal is refused when the line changed since it was read (another quantity or price), and a line that is not in the cart is refused too, so nothing else is ever removed. Returns the line removed, its name and size, the units removed, and the cart's count and total in Swiss francs afterwards. Works as a guest, with no account.

### How do I automatically remove a product from the Ochsner Sport cart on ochsnersport.ch?

Ask an AI agent connected to Reduck to run reduck/ochsnersport.ch/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ochsnersport.ch/remove_from_cart

### Is there a ochsnersport.ch API to remove a product from the Ochsner Sport cart?

You do not need one. "Remove a product from the Ochsner Sport cart" drives the real ochsnersport.ch pages in a browser, so it works whether or not ochsnersport.ch offers an API for this.

### What information do I need to provide?

Required: line_id, review_hash.

### What does it return?

It returns name, size, line_id, currency, cart_count, cart_subtotal, removed_quantity.

### Do I need to be logged in to ochsnersport.ch?

No. It only uses pages of ochsnersport.ch that are reachable without signing in.

### Does it change anything on ochsnersport.ch, or only read data?

It makes changes on ochsnersport.ch, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ochsnersport.ch/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ochsnersport.ch/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ochsnersport.ch/remove_from_cart
