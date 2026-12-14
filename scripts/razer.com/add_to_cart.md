# Add Razer US store product to cart

Automatically add Razer US store product to cart on razer.com. Add one product of the Razer US store (razer.com) to the cart of the browser, signed in or not, from its page URL or its part number, with a quantity. Each variant (colour, model, size) has its own part number: pass the one get-product lists in variations. Returns what the store added, the cart line of that product after the add (quantity, unit price, price before discount, line total) and the cart's item count and totals in USD. A product out of stock, or a quantity the store refuses, fails with a message that says why.

- Site: razer.com
- Address: `reduck/razer.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/razer.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/razer.com/add_to_cart
```

## Input

- `id` (string, optional): Razer part number (SKU) of the variant to add, e.g. RZ01-05240100-R3U1 (the id of search-products, or a variation id of get-product). Give url or id.
- `url` (string, optional): A product page of www.razer.com. Give url or id.
- `quantity` (integer, optional): How many to add.

## Output

- `id` (string, required)
- `cart` (object, required)
- `line` (object | null, required): The line of this product in the cart after the add; null if the cart does not show it.
- `quantity_added` (integer, required): How many the store added by this call.
- `status` (string | null, optional): The store's status of the add, e.g. success.

## FAQ

### What does "Add Razer US store product to cart" do?

Add one product of the Razer US store (razer.com) to the cart of the browser, signed in or not, from its page URL or its part number, with a quantity. Each variant (colour, model, size) has its own part number: pass the one get-product lists in variations. Returns what the store added, the cart line of that product after the add (quantity, unit price, price before discount, line total) and the cart's item count and totals in USD. A product out of stock, or a quantity the store refuses, fails with a message that says why.

### How do I automatically add Razer US store product to cart on razer.com?

Ask an AI agent connected to Reduck to run reduck/razer.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/razer.com/add_to_cart

### Is there a razer.com API to add Razer US store product to cart?

You do not need one. "Add Razer US store product to cart" drives the real razer.com pages in a browser, so it works whether or not razer.com offers an API for this.

### What information do I need to provide?

Optional: id, url, quantity.

### What does it return?

It returns id, cart, line, status, quantity_added.

### Do I need to be logged in to razer.com?

No. It only uses pages of razer.com that are reachable without signing in.

### Does it change anything on razer.com, or only read data?

It makes changes on razer.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/razer.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/razer.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/razer.com/add_to_cart
