# Add Pioneer product to cart

Automatically add Pioneer product to cart on pioneerelectronics.com. Add a product of the Pioneer Electronics USA store (usa.pioneer) to this browser's cart, from its id (the handle that search-products returns) or its URL, in a quantity of 1 to 10, with the product page's own add to cart button. Optionally pass the variant to add. Works as a guest: lines already in the cart stay, and adding a product already in the cart adds to its quantity. Returns the line of the product after the add and every line of the cart, with prices in USD, the item count and the subtotal. Nothing is paid or ordered. An unknown product or variant, or a sold-out product, fails with a user error and adds nothing.

- Site: pioneerelectronics.com
- Address: `reduck/pioneerelectronics.com/add_to_cart`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/pioneerelectronics.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/pioneerelectronics.com/add_to_cart
```

## Input

- `id` (string, optional): The product's handle, as pioneerelectronics.com/search-products returns it (for example ts-f1634r). Give id or url.
- `url` (string, optional): The URL of the product page on usa.pioneer. Give id or url.
- `quantity` (integer, optional): How many to add.
- `variant_id` (string, optional): The variant to add, from the variants of pioneerelectronics.com/get-product. Omit to add the variant the product page selects.

## Output

- `id` (string, required): The handle of the product added.
- `line` (any, required): The cart line of the variant after the add.
- `count` (integer, required): The number of items in the cart.
- `lines` (array, required): Every line of the cart after the add.
- `added_quantity` (integer, required)
- `added_variant_id` (string, required)
- `currency` (string | null, optional)
- `subtotal` (number | null, optional): The cart total before shipping and tax, in currency.

## FAQ

### What does "Add Pioneer product to cart" do?

Add a product of the Pioneer Electronics USA store (usa.pioneer) to this browser's cart, from its id (the handle that search-products returns) or its URL, in a quantity of 1 to 10, with the product page's own add to cart button. Optionally pass the variant to add. Works as a guest: lines already in the cart stay, and adding a product already in the cart adds to its quantity. Returns the line of the product after the add and every line of the cart, with prices in USD, the item count and the subtotal. Nothing is paid or ordered. An unknown product or variant, or a sold-out product, fails with a user error and adds nothing.

### How do I automatically add Pioneer product to cart on pioneerelectronics.com?

Ask an AI agent connected to Reduck to run reduck/pioneerelectronics.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/pioneerelectronics.com/add_to_cart

### Is there a pioneerelectronics.com API to add Pioneer product to cart?

You do not need one. "Add Pioneer product to cart" drives the real pioneerelectronics.com pages in a browser, so it works whether or not pioneerelectronics.com offers an API for this.

### What information do I need to provide?

Optional: id, url, quantity, variant_id.

### What does it return?

It returns id, line, count, lines, currency, subtotal, added_quantity, added_variant_id.

### Do I need to be logged in to pioneerelectronics.com?

No. It only uses pages of pioneerelectronics.com that are reachable without signing in.

### Does it change anything on pioneerelectronics.com, or only read data?

It makes changes on pioneerelectronics.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/pioneerelectronics.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/pioneerelectronics.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/pioneerelectronics.com/add_to_cart
