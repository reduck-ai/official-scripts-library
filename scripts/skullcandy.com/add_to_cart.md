# Add Skullcandy US product to cart

Automatically add Skullcandy US product to cart on skullcandy.com. Put one unit of a product of Skullcandy's US store (www.skullcandy.com) in the cart of the browser, without signing in: from its URL or its handle, for a variant (color) by its variant_id from get-product, or the page's default. Returns the variant the store added, the cart line of that variant after the add (variant id, SKU, name, color, quantity, unit price, line total, line id) and the cart's item count and subtotal in USD. The product page adds one unit per call (it has no quantity field): call it again, or change the quantity in the cart, for more. A product or variant the store does not offer to order fails with a user error. The cart lives in that browser only.

- Site: skullcandy.com
- Address: `reduck/skullcandy.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/skullcandy.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/skullcandy.com/add_to_cart
```

## Input

- `url` (string, optional): Product page on www.skullcandy.com; a ?variant= in it picks the variant.
- `handle` (string, optional): Product handle, e.g. icon-anc.
- `variant_id` (string, optional): Variant (color) to add, by its id from get-product variants. Default: the variant in the URL, or the page's default.

## Output

- `line` (object | null, required): The cart line of the variant after the add.
- `name` (string | null, required)
- `subtotal` (number | null, required): In USD.
- `requested` (string, required): The url or handle passed in.
- `cart_count` (integer | null, required): Items in the cart.
- `variant_id` (string | null, required): The variant the page sent to the cart.
- `currency` (string | null, optional)

## FAQ

### What does "Add Skullcandy US product to cart" do?

Put one unit of a product of Skullcandy's US store (www.skullcandy.com) in the cart of the browser, without signing in: from its URL or its handle, for a variant (color) by its variant_id from get-product, or the page's default. Returns the variant the store added, the cart line of that variant after the add (variant id, SKU, name, color, quantity, unit price, line total, line id) and the cart's item count and subtotal in USD. The product page adds one unit per call (it has no quantity field): call it again, or change the quantity in the cart, for more. A product or variant the store does not offer to order fails with a user error. The cart lives in that browser only.

### How do I automatically add Skullcandy US product to cart on skullcandy.com?

Ask an AI agent connected to Reduck to run reduck/skullcandy.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/skullcandy.com/add_to_cart

### Is there a skullcandy.com API to add Skullcandy US product to cart?

You do not need one. "Add Skullcandy US product to cart" drives the real skullcandy.com pages in a browser, so it works whether or not skullcandy.com offers an API for this.

### What information do I need to provide?

Optional: url, handle, variant_id.

### What does it return?

It returns line, name, currency, subtotal, requested, cart_count, variant_id.

### Do I need to be logged in to skullcandy.com?

No. It only uses pages of skullcandy.com that are reachable without signing in.

### Does it change anything on skullcandy.com, or only read data?

It makes changes on skullcandy.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/skullcandy.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/skullcandy.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/skullcandy.com/add_to_cart
