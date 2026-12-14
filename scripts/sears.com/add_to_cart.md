# Add Sears product to cart

Automatically add Sears product to cart on sears.com. Add one Sears product to the cart of a browser that is not signed in, from its URL or product id (as search-products returns them), with a quantity and, for a product with variants, its options (for example Color and Size, as get-product lists them). Returns the offer added, the options chosen, the product's cart line after the add (quantity, price, seller) and the cart's item count and merchandise subtotal in USD. A product with variants needs a value for each option that has more than one; an option, a combination or a quantity that Sears cannot sell fails with an error that says so.

- Site: sears.com
- Address: `reduck/sears.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sears.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sears.com/add_to_cart
```

## Input

- `product` (string, required): The product's URL on sears.com, or its id (for example A114554744), as search-products returns them.
- `options` (object, optional): For a product with variants: the value of each option, by option name, as get-product returns them in options (for example {"Color": "White", "Size": "M"}). An option with one value can be left out.
- `quantity` (integer, optional): How many to add. Sears refuses a quantity it cannot ship.

## Output

- `line` (object, required): The product's line in the cart after the add, as list_cart_items returns it.
- `product` (string, required)
- `offer_id` (string, required): Sears's id of the offer added: the variant of the options chosen, or the product's offer.
- `quantity_added` (integer, required)
- `options` (object, optional)
- `currency` (string, optional)
- `subtotal` (number | null, optional): In USD.
- `cart_count` (number | null, optional)

## FAQ

### What does "Add Sears product to cart" do?

Add one Sears product to the cart of a browser that is not signed in, from its URL or product id (as search-products returns them), with a quantity and, for a product with variants, its options (for example Color and Size, as get-product lists them). Returns the offer added, the options chosen, the product's cart line after the add (quantity, price, seller) and the cart's item count and merchandise subtotal in USD. A product with variants needs a value for each option that has more than one; an option, a combination or a quantity that Sears cannot sell fails with an error that says so.

### How do I automatically add Sears product to cart on sears.com?

Ask an AI agent connected to Reduck to run reduck/sears.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sears.com/add_to_cart

### Is there a sears.com API to add Sears product to cart?

You do not need one. "Add Sears product to cart" drives the real sears.com pages in a browser, so it works whether or not sears.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: options, quantity.

### What does it return?

It returns line, options, product, currency, offer_id, subtotal, cart_count, quantity_added.

### Do I need to be logged in to sears.com?

No. It only uses pages of sears.com that are reachable without signing in.

### Does it change anything on sears.com, or only read data?

It makes changes on sears.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sears.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sears.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sears.com/add_to_cart
