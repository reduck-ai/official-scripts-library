# Add TCL US store product to cart

Automatically add TCL US store product to cart on tcl.com. Put one product of the TCL US online store (us.tcl.com) in the cart of this browser (no sign-in), from its URL or handle, optionally one size or option by its variant id from get-product, with a quantity. It uses the product page's own Add to cart form. Returns the cart line of that variant after the add (quantity, unit and line price in USD, SKU, title) and the cart's item count and subtotal. A size that is sold out, or a quantity the store refuses, fails with the store's message.

- Site: tcl.com
- Address: `reduck/tcl.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/tcl.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/tcl.com/add_to_cart
```

## Input

- `url` (string, optional): The product's page on us.tcl.com, as get-product, list_deals and search-products return it. Give url or handle.
- `handle` (string, optional): The last part of the product URL.
- `quantity` (integer, optional): How many to add.
- `variant_id` (string, optional): A size or option of the product by its id from get-product's variants. Default: the one the store shows first.

## Output

- `url` (string, required): The product page the item was added from.
- `line` (object | null, required): The cart line of this variant after the add; null if the cart does not show it.
- `currency` (string, required): ISO code, e.g. USD.
- `cart_count` (integer, required): Total quantity of all lines.
- `variant_id` (string, required): The variant that was added.
- `added_quantity` (integer, required): The quantity this call sent with the add, which the store accepted.
- `subtotal` (number | null, optional): Cart total, in the cart currency.

## FAQ

### What does "Add TCL US store product to cart" do?

Put one product of the TCL US online store (us.tcl.com) in the cart of this browser (no sign-in), from its URL or handle, optionally one size or option by its variant id from get-product, with a quantity. It uses the product page's own Add to cart form. Returns the cart line of that variant after the add (quantity, unit and line price in USD, SKU, title) and the cart's item count and subtotal. A size that is sold out, or a quantity the store refuses, fails with the store's message.

### How do I automatically add TCL US store product to cart on tcl.com?

Ask an AI agent connected to Reduck to run reduck/tcl.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tcl.com/add_to_cart

### Is there a tcl.com API to add TCL US store product to cart?

You do not need one. "Add TCL US store product to cart" drives the real tcl.com pages in a browser, so it works whether or not tcl.com offers an API for this.

### What information do I need to provide?

Optional: url, handle, quantity, variant_id.

### What does it return?

It returns url, line, currency, subtotal, cart_count, variant_id, added_quantity.

### Do I need to be logged in to tcl.com?

No. It only uses pages of tcl.com that are reachable without signing in.

### Does it change anything on tcl.com, or only read data?

It makes changes on tcl.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/tcl.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tcl.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/tcl.com/add_to_cart
