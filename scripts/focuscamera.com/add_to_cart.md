# Add to Focus Camera cart

Automatically add to Focus Camera cart on focuscamera.com. Add a product of Focus Camera (focuscamera.com) to this browser's cart, from its link or handle (as search-products, list_deals and get-product return them), in a quantity from 1 to 10, as the product page's add-to-cart button does. No sign-in is needed: the cart lives with the browser, and lines already in it stay. Returns the product's quantity in the cart after the add and the whole cart: item count, subtotal in US dollars and each line with its variant, title, item number, quantity, unit and line price. Adding a product already in the cart adds to its quantity. A product whose page has no add-to-cart button (sold out), a variant that is not of the product, or a quantity the shop refuses fails with an error and adds nothing. Nothing is paid or ordered.

- Site: focuscamera.com
- Address: `reduck/focuscamera.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/focuscamera.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/focuscamera.com/add_to_cart
```

## Input

- `product` (string, required): The product's link (https://focuscamera.com/products/<handle>) or its handle.
- `quantity` (integer, optional): How many units to add.
- `variant_id` (string, optional): The variant to add, as get-product returns it in variants. Omit it to add the variant the page selects (Focus Camera products have one variant).

## Output

- `count` (integer, required): The number of units in the whole cart.
- `lines` (array, required)
- `added_quantity` (integer, required)
- `added_variant_id` (string, required): The variant that was added.
- `quantity_in_cart` (integer, required): The units of that variant in the cart after the add.
- `currency` (string | null, optional)
- `subtotal` (number | null, optional): The cart's subtotal, in the currency below.

## FAQ

### What does "Add to Focus Camera cart" do?

Add a product of Focus Camera (focuscamera.com) to this browser's cart, from its link or handle (as search-products, list_deals and get-product return them), in a quantity from 1 to 10, as the product page's add-to-cart button does. No sign-in is needed: the cart lives with the browser, and lines already in it stay. Returns the product's quantity in the cart after the add and the whole cart: item count, subtotal in US dollars and each line with its variant, title, item number, quantity, unit and line price. Adding a product already in the cart adds to its quantity. A product whose page has no add-to-cart button (sold out), a variant that is not of the product, or a quantity the shop refuses fails with an error and adds nothing. Nothing is paid or ordered.

### How do I automatically add to Focus Camera cart on focuscamera.com?

Ask an AI agent connected to Reduck to run reduck/focuscamera.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/focuscamera.com/add_to_cart

### Is there a focuscamera.com API to add to Focus Camera cart?

You do not need one. "Add to Focus Camera cart" drives the real focuscamera.com pages in a browser, so it works whether or not focuscamera.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: quantity, variant_id.

### What does it return?

It returns count, lines, currency, subtotal, added_quantity, added_variant_id, quantity_in_cart.

### Do I need to be logged in to focuscamera.com?

No. It only uses pages of focuscamera.com that are reachable without signing in.

### Does it change anything on focuscamera.com, or only read data?

It makes changes on focuscamera.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/focuscamera.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/focuscamera.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/focuscamera.com/add_to_cart
