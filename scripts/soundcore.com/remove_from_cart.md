# Remove an item from the soundcore US cart

Automatically remove an item from the soundcore US cart on soundcore.com. Remove one variant from the cart of the browser on the soundcore US store (soundcore.com), with no sign-in, whatever its quantity, through the trash button of the cart drawer, and return what is left in the cart. A variant that is not in the cart is reported as not present rather than failing. Run it on a managed browser with a US proxy (browser "cloud", country "US"), in the same browser as add_to_cart: soundcore.com sends browsers from other countries to another store.

- Site: soundcore.com
- Address: `reduck/soundcore.com/remove_from_cart`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/soundcore.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/soundcore.com/remove_from_cart
```

## Input

- `variant_id` (string, required): The Shopify variant id of the cart line to remove, as add_to_cart and list_cart_items return it (for example 49579192844478).

## Output

- `remaining` (array, required)
- `variant_id` (string, required)
- `was_present` (boolean, required): False when the cart had no line of this variant: nothing was changed.
- `removed_quantity` (integer | null, optional): The quantity of the removed line. Null when the variant was not in the cart.

## FAQ

### What does "Remove an item from the soundcore US cart" do?

Remove one variant from the cart of the browser on the soundcore US store (soundcore.com), with no sign-in, whatever its quantity, through the trash button of the cart drawer, and return what is left in the cart. A variant that is not in the cart is reported as not present rather than failing. Run it on a managed browser with a US proxy (browser "cloud", country "US"), in the same browser as add_to_cart: soundcore.com sends browsers from other countries to another store.

### How do I automatically remove an item from the soundcore US cart on soundcore.com?

Ask an AI agent connected to Reduck to run reduck/soundcore.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/soundcore.com/remove_from_cart

### Is there a soundcore.com API to remove an item from the soundcore US cart?

You do not need one. "Remove an item from the soundcore US cart" drives the real soundcore.com pages in a browser, so it works whether or not soundcore.com offers an API for this.

### What information do I need to provide?

Required: variant_id.

### What does it return?

It returns remaining, variant_id, was_present, removed_quantity.

### Do I need to be logged in to soundcore.com?

No. It only uses pages of soundcore.com that are reachable without signing in.

### Does it change anything on soundcore.com, or only read data?

It makes changes on soundcore.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/soundcore.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/soundcore.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/soundcore.com/remove_from_cart
