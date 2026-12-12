# Remove a product from the Microsoft Store US cart

Automatically remove a product from the Microsoft Store US cart on microsoft.com. Remove every cart line of one product from the Microsoft Store US cart of this browser, without sign-in, by its product id or link, whatever its quantity or variant, and return the cart that remains (lines with product id, SKU id, title, quantity and prices, subtotal and savings). A product that is not in the cart leaves the cart unchanged and returns removed false.

- Site: microsoft.com
- Address: `reduck/microsoft.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/microsoft.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/microsoft.com/remove_from_cart
```

## Input

- `product` (string, required): Product id (e.g. 8v7m3k0bsh52, as list_cart_items returns it) or the link of a Microsoft Store US product page.

## Output

- `cart` (object, required)
- `removed` (boolean, required): False when the product was not in the cart.
- `product_id` (string, required)
- `removed_quantity` (integer, required)

## FAQ

### What does "Remove a product from the Microsoft Store US cart" do?

Remove every cart line of one product from the Microsoft Store US cart of this browser, without sign-in, by its product id or link, whatever its quantity or variant, and return the cart that remains (lines with product id, SKU id, title, quantity and prices, subtotal and savings). A product that is not in the cart leaves the cart unchanged and returns removed false.

### How do I automatically remove a product from the Microsoft Store US cart on microsoft.com?

Ask an AI agent connected to Reduck to run reduck/microsoft.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/microsoft.com/remove_from_cart

### Is there a microsoft.com API to remove a product from the Microsoft Store US cart?

You do not need one. "Remove a product from the Microsoft Store US cart" drives the real microsoft.com pages in a browser, so it works whether or not microsoft.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns cart, removed, product_id, removed_quantity.

### Do I need to be logged in to microsoft.com?

No. It only uses pages of microsoft.com that are reachable without signing in.

### Does it change anything on microsoft.com, or only read data?

It makes changes on microsoft.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/microsoft.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/microsoft.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/microsoft.com/remove_from_cart
