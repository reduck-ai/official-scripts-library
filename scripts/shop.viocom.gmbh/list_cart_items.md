# VIOCOM Shop: list the cart

Automatically list the cart on shop.viocom.gmbh. Lists the lines of the guest cart of the browser in the VIOCOM IT shop (shop.viocom.gmbh): for each line the product, variant id, line key, article number, link, quantity, unit and line prices (net and gross), stock and delivery, plus the item count and the cart totals in EUR. An empty cart returns items empty. Run it on a managed browser with a proxy in Germany (browser: "cloud", country: "DE"), in the browser that holds the cart.

- Site: shop.viocom.gmbh
- Address: `reduck/shop.viocom.gmbh/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/shop.viocom.gmbh/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/shop.viocom.gmbh/list_cart_items
```

## Input

It takes no input.

## Output

- `empty` (boolean, required): True when the cart holds nothing.
- `items` (array, required): The cart lines, in the cart's order.
- `currency` (string, required): EUR.
- `item_count` (integer, required): Number of items, all lines together.
- `vat` (number | null, optional): The VAT of the cart, null for an empty cart.
- `total` (number | null, optional): Total with VAT and shipping, null for an empty cart.
- `subtotal` (number | null, optional): Cart total with VAT, null for an empty cart.
- `subtotal_net` (number | null, optional): Cart total without VAT, null for an empty cart.

## FAQ

### What does "VIOCOM Shop: list the cart" do?

Lists the lines of the guest cart of the browser in the VIOCOM IT shop (shop.viocom.gmbh): for each line the product, variant id, line key, article number, link, quantity, unit and line prices (net and gross), stock and delivery, plus the item count and the cart totals in EUR. An empty cart returns items empty. Run it on a managed browser with a proxy in Germany (browser: "cloud", country: "DE"), in the browser that holds the cart.

### How do I automatically list the cart on shop.viocom.gmbh?

Ask an AI agent connected to Reduck to run reduck/shop.viocom.gmbh/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shop.viocom.gmbh/list_cart_items

### Is there a shop.viocom.gmbh API to list the cart?

You do not need one. "VIOCOM Shop: list the cart" drives the real shop.viocom.gmbh pages in a browser, so it works whether or not shop.viocom.gmbh offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns vat, empty, items, total, currency, subtotal, item_count, subtotal_net.

### Do I need to be logged in to shop.viocom.gmbh?

No. It only uses pages of shop.viocom.gmbh that are reachable without signing in.

### Does it change anything on shop.viocom.gmbh, or only read data?

It only reads. It looks things up on shop.viocom.gmbh and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/shop.viocom.gmbh/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shop.viocom.gmbh/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/shop.viocom.gmbh/list_cart_items
