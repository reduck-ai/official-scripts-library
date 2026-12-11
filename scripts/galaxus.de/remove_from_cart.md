# Remove product from Galaxus Germany cart

Automatically remove product from Galaxus Germany cart on galaxus.de. Remove one product from the cart of a browser that is not signed in on Galaxus Germany (galaxus.de), by its product number or product link, whatever its quantity, and return what is left in the cart: each remaining line (product number, name, quantity, unit price, line total, kind of offer, delivery window) with the number of items, the cart total, the delivery surcharge and the rebate in euros. A product that is not in the cart is reported as not present (was_present false) rather than failing. No sign-in is necessary.

- Site: galaxus.de
- Address: `reduck/galaxus.de/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/galaxus.de/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/galaxus.de/remove_from_cart
```

## Input

- `url` (string, optional): Link to the product page of galaxus.de (a /product/ link). When given, product_id is not used.
- `product_id` (string, optional): Galaxus product number of the cart line to remove, e.g. 22602615 (the product_id of list_cart_items).

## Output

- `items` (array, required): The cart lines left after the removal, in the cart's order.
- `total` (number | null, required): Total of the cart with VAT after the removal.
- `currency` (string | null, required): Currency code of the prices (EUR).
- `item_count` (integer, required): Number of items left in the cart, all products together.
- `product_id` (string, required): Product number that was asked.
- `was_present` (boolean, required): True when the product was in the cart and the script removed it; false when the cart did not hold it.
- `removed_quantity` (integer | null, required): The quantity of the line that was removed; null when the product was not in the cart.
- `rebate` (number | null, optional): The rebate on the cart total (0 when there is none).
- `delivery_surcharge` (number | null, optional): The delivery surcharge the cart adds (0 when there is none).

## FAQ

### What does "Remove product from Galaxus Germany cart" do?

Remove one product from the cart of a browser that is not signed in on Galaxus Germany (galaxus.de), by its product number or product link, whatever its quantity, and return what is left in the cart: each remaining line (product number, name, quantity, unit price, line total, kind of offer, delivery window) with the number of items, the cart total, the delivery surcharge and the rebate in euros. A product that is not in the cart is reported as not present (was_present false) rather than failing. No sign-in is necessary.

### How do I automatically remove product from Galaxus Germany cart on galaxus.de?

Ask an AI agent connected to Reduck to run reduck/galaxus.de/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/galaxus.de/remove_from_cart

### Is there a galaxus.de API to remove product from Galaxus Germany cart?

You do not need one. "Remove product from Galaxus Germany cart" drives the real galaxus.de pages in a browser, so it works whether or not galaxus.de offers an API for this.

### What information do I need to provide?

Optional: url, product_id.

### What does it return?

It returns items, total, rebate, currency, item_count, product_id, was_present, removed_quantity, delivery_surcharge.

### Do I need to be logged in to galaxus.de?

No. It only uses pages of galaxus.de that are reachable without signing in.

### Does it change anything on galaxus.de, or only read data?

It makes changes on galaxus.de, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/galaxus.de/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/galaxus.de/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/galaxus.de/remove_from_cart
