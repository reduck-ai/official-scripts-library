# Remove a product from the Zalando cart

Automatically remove a product from the Zalando cart on zalando.fr. Remove one size of a product from the Zalando France (zalando.fr) cart of this browser, whatever its quantity, by its size id (offerId) from List Zalando cart items. Give the line id too when the same size is in the cart from two sellers. Returns whether it was removed and what is left in the cart: each line with its product id, size id, seller, quantity, unit price and line price in euros, the number of items and the total. A size that is not in the cart gives removed false, and nothing is changed.

- Site: zalando.fr
- Address: `reduck/zalando.fr/remove_from_cart`
- Updated: 2026-11-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/zalando.fr/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/zalando.fr/remove_from_cart
```

## Input

- `offerId` (string, required): The size id of the line to remove (such as VE121C21O-O11000S000), from List Zalando cart items.
- `lineId` (string, optional): The line id from List Zalando cart items, to remove only that line.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `total` (number | null, required)
- `offerId` (string, required)
- `removed` (boolean, required)
- `currency` (string, required)

## FAQ

### What does "Remove a product from the Zalando cart" do?

Remove one size of a product from the Zalando France (zalando.fr) cart of this browser, whatever its quantity, by its size id (offerId) from List Zalando cart items. Give the line id too when the same size is in the cart from two sellers. Returns whether it was removed and what is left in the cart: each line with its product id, size id, seller, quantity, unit price and line price in euros, the number of items and the total. A size that is not in the cart gives removed false, and nothing is changed.

### How do I automatically remove a product from the Zalando cart on zalando.fr?

Ask an AI agent connected to Reduck to run reduck/zalando.fr/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/zalando.fr/remove_from_cart

### Is there a zalando.fr API to remove a product from the Zalando cart?

You do not need one. "Remove a product from the Zalando cart" drives the real zalando.fr pages in a browser, so it works whether or not zalando.fr offers an API for this.

### What information do I need to provide?

Required: offerId. Optional: lineId.

### What does it return?

It returns count, lines, total, offerId, removed, currency.

### Do I need to be logged in to zalando.fr?

No. It only uses pages of zalando.fr that are reachable without signing in.

### Does it change anything on zalando.fr, or only read data?

It makes changes on zalando.fr, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/zalando.fr/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/zalando.fr/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/zalando.fr/remove_from_cart
