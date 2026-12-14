# VIOCOM Shop: add to cart

Automatically add to cart on shop.viocom.gmbh. Puts one product of the VIOCOM IT shop (shop.viocom.gmbh) in the guest cart of the browser, with a quantity, and returns the cart line and the cart total (net prices, as the cart holds them). Run it on a managed browser with a proxy in Germany (browser: "cloud", country: "DE").

- Site: shop.viocom.gmbh
- Address: `reduck/shop.viocom.gmbh/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/shop.viocom.gmbh/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/shop.viocom.gmbh/add_to_cart
```

## Input

- `url` (string, required): The product page URL (https://shop.viocom.gmbh/products/<handle>), or its handle alone.
- `quantity` (integer, optional): How many to add.

## Output

- `line` (object, optional): The cart line of the product after the add.
- `currency` (string, optional): Currency code of the cart.
- `cart_count` (integer | null, optional): Number of items in the cart after the add.
- `subtotal_net` (number | null, optional): Cart total without VAT after the add.

## FAQ

### What does "VIOCOM Shop: add to cart" do?

Puts one product of the VIOCOM IT shop (shop.viocom.gmbh) in the guest cart of the browser, with a quantity, and returns the cart line and the cart total (net prices, as the cart holds them). Run it on a managed browser with a proxy in Germany (browser: "cloud", country: "DE").

### How do I automatically add to cart on shop.viocom.gmbh?

Ask an AI agent connected to Reduck to run reduck/shop.viocom.gmbh/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shop.viocom.gmbh/add_to_cart

### Is there a shop.viocom.gmbh API to add to cart?

You do not need one. "VIOCOM Shop: add to cart" drives the real shop.viocom.gmbh pages in a browser, so it works whether or not shop.viocom.gmbh offers an API for this.

### What information do I need to provide?

Required: url. Optional: quantity.

### What does it return?

It returns line, currency, cart_count, subtotal_net.

### Do I need to be logged in to shop.viocom.gmbh?

No. It only uses pages of shop.viocom.gmbh that are reachable without signing in.

### Does it change anything on shop.viocom.gmbh, or only read data?

It makes changes on shop.viocom.gmbh, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/shop.viocom.gmbh/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shop.viocom.gmbh/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/shop.viocom.gmbh/add_to_cart
