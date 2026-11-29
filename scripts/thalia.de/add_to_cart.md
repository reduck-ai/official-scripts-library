# Add a product to the Thalia cart

Automatically add a product to the Thalia cart on thalia.de. Add a product of the Thalia Germany store (thalia.de) to the shopping cart of this browser, by product id or product link, with a quantity from 1 to 10. Returns the product id, offer id (always null), name, the number of units added, and the cart afterwards: each line with its line id, product id, offer id, name, seller, quantity, unit price and line price in euros, plus the number of units and the value of the products. Works as a guest, with no account: lines already in the cart stay and are listed too. Nothing is paid or ordered. An unknown product id, a link that is not a Thalia product page, and a product the page does not offer to add to the cart fail with an error that says so, and add nothing.

- Site: thalia.de
- Address: `reduck/thalia.de/add_to_cart`
- Updated: 2026-11-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/thalia.de/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/thalia.de/add_to_cart
```

## Input

- `product` (string, required): Thalia product id (for example A1001406987, the productId of Search Thalia products) or a thalia.de product page link.
- `quantity` (integer, optional): Number of units to add, from 1 to 10.

## Output

- `name` (string | null, required)
- `added` (integer, required): Number of units added.
- `count` (integer, required): Number of units in the cart.
- `lines` (array, required)
- `total` (number | null, required): Value of the products in the cart in euros, before shipping.
- `offerId` (string | null, required): Always null: Thalia sells every product itself.
- `productId` (string, required)

## FAQ

### What does "Add a product to the Thalia cart" do?

Add a product of the Thalia Germany store (thalia.de) to the shopping cart of this browser, by product id or product link, with a quantity from 1 to 10. Returns the product id, offer id (always null), name, the number of units added, and the cart afterwards: each line with its line id, product id, offer id, name, seller, quantity, unit price and line price in euros, plus the number of units and the value of the products. Works as a guest, with no account: lines already in the cart stay and are listed too. Nothing is paid or ordered. An unknown product id, a link that is not a Thalia product page, and a product the page does not offer to add to the cart fail with an error that says so, and add nothing.

### How do I automatically add a product to the Thalia cart on thalia.de?

Ask an AI agent connected to Reduck to run reduck/thalia.de/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/thalia.de/add_to_cart

### Is there a thalia.de API to add a product to the Thalia cart?

You do not need one. "Add a product to the Thalia cart" drives the real thalia.de pages in a browser, so it works whether or not thalia.de offers an API for this.

### What information do I need to provide?

Required: product. Optional: quantity.

### What does it return?

It returns name, added, count, lines, total, offerId, productId.

### Do I need to be logged in to thalia.de?

No. It only uses pages of thalia.de that are reachable without signing in.

### Does it change anything on thalia.de, or only read data?

It makes changes on thalia.de, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/thalia.de/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/thalia.de/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/thalia.de/add_to_cart
