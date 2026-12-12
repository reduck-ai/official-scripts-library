# Add a product to the Microsoft Store US cart

Automatically add a product to the Microsoft Store US cart on microsoft.com. Add a product of the Microsoft Store US to the cart of this browser, without sign-in, by its product id or link, with an optional variant (sku_id from get-product, e.g. a colour) and a quantity, then return the cart: each line with product id, SKU id, title, quantity, price, price before discount and line price, plus the subtotal and savings in USD. A variant that cannot be added (out of stock) or a quantity above the store's limit per product is refused. Configurable Surface devices, sold through the device configurator, are not supported.

- Site: microsoft.com
- Address: `reduck/microsoft.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/microsoft.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/microsoft.com/add_to_cart
```

## Input

- `product` (string, required): Product id (e.g. 8xn59crbsqgz) or the link of a Microsoft Store US product page.
- `sku_id` (string, optional): The variant to add, by its sku_id from get-product (e.g. QJQ7 for a colour). Omit for the variant the page selects.
- `quantity` (integer, optional): How many to add.

## Output

- `cart` (object, required)
- `added` (boolean, required)
- `sku_id` (string, required)
- `quantity` (integer, required): The quantity of this product variant in the cart after the add.
- `product_id` (string, required)

## FAQ

### What does "Add a product to the Microsoft Store US cart" do?

Add a product of the Microsoft Store US to the cart of this browser, without sign-in, by its product id or link, with an optional variant (sku_id from get-product, e.g. a colour) and a quantity, then return the cart: each line with product id, SKU id, title, quantity, price, price before discount and line price, plus the subtotal and savings in USD. A variant that cannot be added (out of stock) or a quantity above the store's limit per product is refused. Configurable Surface devices, sold through the device configurator, are not supported.

### How do I automatically add a product to the Microsoft Store US cart on microsoft.com?

Ask an AI agent connected to Reduck to run reduck/microsoft.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/microsoft.com/add_to_cart

### Is there a microsoft.com API to add a product to the Microsoft Store US cart?

You do not need one. "Add a product to the Microsoft Store US cart" drives the real microsoft.com pages in a browser, so it works whether or not microsoft.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: sku_id, quantity.

### What does it return?

It returns cart, added, sku_id, quantity, product_id.

### Do I need to be logged in to microsoft.com?

No. It only uses pages of microsoft.com that are reachable without signing in.

### Does it change anything on microsoft.com, or only read data?

It makes changes on microsoft.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/microsoft.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/microsoft.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/microsoft.com/add_to_cart
