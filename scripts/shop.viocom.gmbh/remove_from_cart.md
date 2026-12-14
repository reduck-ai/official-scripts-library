# VIOCOM Shop: remove from cart

Automatically remove from cart on shop.viocom.gmbh. Removes one line (all its quantity) from the guest cart of the browser in the VIOCOM IT shop (shop.viocom.gmbh), by the variant id that add_to_cart and list_cart_items return, and returns the removed line and the cart after the removal. Run it on a managed browser with a proxy in Germany (browser: "cloud", country: "DE"), in the browser that holds the cart.

- Site: shop.viocom.gmbh
- Address: `reduck/shop.viocom.gmbh/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/shop.viocom.gmbh/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/shop.viocom.gmbh/remove_from_cart
```

## Input

- `variant_id` (string, required): The Shopify variant id of the cart line to remove (variant_id of add_to_cart or list_cart_items).

## Output

- `empty` (boolean, required): True when the cart holds nothing after the removal.
- `items` (array, required): The lines left in the cart, in the cart's order.
- `removed` (object, required): The cart line as it was before the removal.
- `currency` (string, required): EUR.
- `item_count` (integer, required): Number of items left, all lines together.
- `subtotal` (number | null, optional): Cart total with VAT after the removal, null for an empty cart.
- `subtotal_net` (number | null, optional): Cart total without VAT after the removal, null for an empty cart.

## FAQ

### What does "VIOCOM Shop: remove from cart" do?

Removes one line (all its quantity) from the guest cart of the browser in the VIOCOM IT shop (shop.viocom.gmbh), by the variant id that add_to_cart and list_cart_items return, and returns the removed line and the cart after the removal. Run it on a managed browser with a proxy in Germany (browser: "cloud", country: "DE"), in the browser that holds the cart.

### How do I automatically remove from cart on shop.viocom.gmbh?

Ask an AI agent connected to Reduck to run reduck/shop.viocom.gmbh/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shop.viocom.gmbh/remove_from_cart

### Is there a shop.viocom.gmbh API to remove from cart?

You do not need one. "VIOCOM Shop: remove from cart" drives the real shop.viocom.gmbh pages in a browser, so it works whether or not shop.viocom.gmbh offers an API for this.

### What information do I need to provide?

Required: variant_id.

### What does it return?

It returns empty, items, removed, currency, subtotal, item_count, subtotal_net.

### Do I need to be logged in to shop.viocom.gmbh?

No. It only uses pages of shop.viocom.gmbh that are reachable without signing in.

### Does it change anything on shop.viocom.gmbh, or only read data?

It makes changes on shop.viocom.gmbh, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/shop.viocom.gmbh/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shop.viocom.gmbh/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/shop.viocom.gmbh/remove_from_cart
