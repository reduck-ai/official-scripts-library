# Remove a product from the RadioShack cart

Automatically remove a product from the RadioShack cart on radioshack.com. Remove one product from the RadioShack cart of the browser (no sign-in), whatever its quantity, by its product id as radioshack.com/add_to_cart and list_cart_items return it. Returns whether the product was in the cart, the quantity removed, and the lines, unit count and subtotal left. A product that is not in the cart is reported as not present, and nothing changes. Run it on a managed browser with a proxy in the US (browser: "cloud", country: "US"), in the same browser that added the item: the site blocks browsers outside the US, and a new browser has an empty cart.

- Site: radioshack.com
- Address: `reduck/radioshack.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/radioshack.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/radioshack.com/remove_from_cart
```

## Input

- `product_id` (string, required): RadioShack product id of the cart line to remove, as add_to_cart and list_cart_items return it.

## Output

- `remaining` (array, required): The lines left in the cart.
- `product_id` (string, required)
- `was_present` (boolean, required): False when the cart had no line for this product: nothing was removed.
- `count` (integer | null, optional): The number of units left in the cart.
- `currency` (string | null, optional)
- `subtotal` (number | null, optional)
- `removed_quantity` (integer | null, optional): The quantity of the removed line. Null when the product was not in the cart.

## FAQ

### What does "Remove a product from the RadioShack cart" do?

Remove one product from the RadioShack cart of the browser (no sign-in), whatever its quantity, by its product id as radioshack.com/add_to_cart and list_cart_items return it. Returns whether the product was in the cart, the quantity removed, and the lines, unit count and subtotal left. A product that is not in the cart is reported as not present, and nothing changes. Run it on a managed browser with a proxy in the US (browser: "cloud", country: "US"), in the same browser that added the item: the site blocks browsers outside the US, and a new browser has an empty cart.

### How do I automatically remove a product from the RadioShack cart on radioshack.com?

Ask an AI agent connected to Reduck to run reduck/radioshack.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/radioshack.com/remove_from_cart

### Is there a radioshack.com API to remove a product from the RadioShack cart?

You do not need one. "Remove a product from the RadioShack cart" drives the real radioshack.com pages in a browser, so it works whether or not radioshack.com offers an API for this.

### What information do I need to provide?

Required: product_id.

### What does it return?

It returns count, currency, subtotal, remaining, product_id, was_present, removed_quantity.

### Do I need to be logged in to radioshack.com?

No. It only uses pages of radioshack.com that are reachable without signing in.

### Does it change anything on radioshack.com, or only read data?

It makes changes on radioshack.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/radioshack.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/radioshack.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/radioshack.com/remove_from_cart
