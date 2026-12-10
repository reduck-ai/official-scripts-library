# Remove a product from the CSMobiles cart

Automatically remove a product from the CSMobiles cart on csmobiles.com. Removes one product line (all its quantity) from the cart of the browser on csmobiles.com (a Spanish electronics shop, prices in EUR), signed out, by the product id that add_to_cart and list_cart_items return, and returns the removed line and the cart after the removal (lines, item count, subtotal, shipping, total).

- Site: csmobiles.com
- Address: `reduck/csmobiles.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/csmobiles.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/csmobiles.com/remove_from_cart
```

## Input

- `product_id` (string, required): The id of the product to remove, as list_cart_items or add_to_cart return it (for example 237291).
- `product_attribute_id` (string, optional): The combination id of the line (product_attribute_id of list_cart_items), only when the cart holds several combinations of the product.

## Output

- `empty` (boolean, required): True when the cart holds nothing after the removal.
- `items` (array, required): The lines left in the cart, in the cart's order.
- `total` (number | null, required): The total of the cart, VAT and shipping included.
- `removed` (object, required): The cart line as it was before the removal.
- `currency` (string | null, required): Currency code of the cart (EUR).
- `shipping` (number | null, required): The shipping cost the cart shows.
- `subtotal` (number | null, required): The total of the products left.
- `item_count` (integer, required): The number of items left, every quantity counted.

## FAQ

### What does "Remove a product from the CSMobiles cart" do?

Removes one product line (all its quantity) from the cart of the browser on csmobiles.com (a Spanish electronics shop, prices in EUR), signed out, by the product id that add_to_cart and list_cart_items return, and returns the removed line and the cart after the removal (lines, item count, subtotal, shipping, total).

### How do I automatically remove a product from the CSMobiles cart on csmobiles.com?

Ask an AI agent connected to Reduck to run reduck/csmobiles.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/csmobiles.com/remove_from_cart

### Is there a csmobiles.com API to remove a product from the CSMobiles cart?

You do not need one. "Remove a product from the CSMobiles cart" drives the real csmobiles.com pages in a browser, so it works whether or not csmobiles.com offers an API for this.

### What information do I need to provide?

Required: product_id. Optional: product_attribute_id.

### What does it return?

It returns empty, items, total, removed, currency, shipping, subtotal, item_count.

### Do I need to be logged in to csmobiles.com?

No. It only uses pages of csmobiles.com that are reachable without signing in.

### Does it change anything on csmobiles.com, or only read data?

It makes changes on csmobiles.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/csmobiles.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/csmobiles.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/csmobiles.com/remove_from_cart
