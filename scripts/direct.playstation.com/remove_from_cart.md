# Remove a product from the PlayStation Direct cart

Automatically remove a product from the PlayStation Direct cart on direct.playstation.com. Removes a product from the PlayStation Direct (direct.playstation.com, US store) guest cart of this browser by its product code, whatever its quantity, as the Remove button of the cart does, and returns what is left in the cart: each line with its line id, product code, name, link, quantity, unit, list and line price in USD, plus the unit count and subtotal. A product that is not in the cart is reported with removed false and the cart unchanged, not as a failure. Run it on a device, like add_to_cart: the site refuses cart writes from a managed browser.

- Site: direct.playstation.com
- Address: `reduck/direct.playstation.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/direct.playstation.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/direct.playstation.com/remove_from_cart
```

## Input

- `productId` (string, required): The product code of the cart line, as list_cart_items or add_to_cart return it, for example 1000038005.

## Output

- `count` (integer, required): Units left in the cart, all lines together.
- `lines` (array, required): The lines left in the cart.
- `removed` (boolean, required): False when the cart held no line of the product.
- `total` (number | null, optional): The total of the cart's products after reductions, before shipping and tax. Null when the browser has no cart.
- `currency` (string | null, optional): ISO 4217 code (USD).

## FAQ

### What does "Remove a product from the PlayStation Direct cart" do?

Removes a product from the PlayStation Direct (direct.playstation.com, US store) guest cart of this browser by its product code, whatever its quantity, as the Remove button of the cart does, and returns what is left in the cart: each line with its line id, product code, name, link, quantity, unit, list and line price in USD, plus the unit count and subtotal. A product that is not in the cart is reported with removed false and the cart unchanged, not as a failure. Run it on a device, like add_to_cart: the site refuses cart writes from a managed browser.

### How do I automatically remove a product from the PlayStation Direct cart on direct.playstation.com?

Ask an AI agent connected to Reduck to run reduck/direct.playstation.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/direct.playstation.com/remove_from_cart

### Is there a direct.playstation.com API to remove a product from the PlayStation Direct cart?

You do not need one. "Remove a product from the PlayStation Direct cart" drives the real direct.playstation.com pages in a browser, so it works whether or not direct.playstation.com offers an API for this.

### What information do I need to provide?

Required: productId.

### What does it return?

It returns count, lines, total, removed, currency.

### Do I need to be logged in to direct.playstation.com?

No. It only uses pages of direct.playstation.com that are reachable without signing in.

### Does it change anything on direct.playstation.com, or only read data?

It makes changes on direct.playstation.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/direct.playstation.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/direct.playstation.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/direct.playstation.com/remove_from_cart
