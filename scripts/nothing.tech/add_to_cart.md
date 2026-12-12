# Add a product to the Nothing US cart

Automatically add a product to the Nothing US cart on nothing.tech. Put one product of the Nothing US store (us.nothing.tech) in the cart of this browser, as a guest with no account, from its product link (the variant it selects by ?variant= or by its option values, as get-product gives them) with a quantity. Returns the line of the variant added (line id, variant id, SKU, product, colour or version, quantity, unit price, price before discount, line price, units left in stock) and every line of the cart, with the total quantity, subtotal and total in US dollars. Lines already in the cart stay. Nothing is ordered or paid. A variant out of stock fails with an error that says so.

- Site: nothing.tech
- Address: `reduck/nothing.tech/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/nothing.tech/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/nothing.tech/add_to_cart
```

## Input

- `url` (string, required): A Nothing US product link that selects the variant to add, e.g. https://us.nothing.tech/products/ear-3a?variant=<id> (the url of a variant in get-product). Without a variant, the one the page selects first is added.
- `quantity` (integer, optional): Units to add.

## Output

- `line` (any, required)
- `lines` (array, required)
- `variant_id` (string, required)
- `total` (number | null, optional)
- `currency` (string | null, optional)
- `subtotal` (number | null, optional)
- `total_quantity` (integer | null, optional)

## FAQ

### What does "Add a product to the Nothing US cart" do?

Put one product of the Nothing US store (us.nothing.tech) in the cart of this browser, as a guest with no account, from its product link (the variant it selects by ?variant= or by its option values, as get-product gives them) with a quantity. Returns the line of the variant added (line id, variant id, SKU, product, colour or version, quantity, unit price, price before discount, line price, units left in stock) and every line of the cart, with the total quantity, subtotal and total in US dollars. Lines already in the cart stay. Nothing is ordered or paid. A variant out of stock fails with an error that says so.

### How do I automatically add a product to the Nothing US cart on nothing.tech?

Ask an AI agent connected to Reduck to run reduck/nothing.tech/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/nothing.tech/add_to_cart

### Is there a nothing.tech API to add a product to the Nothing US cart?

You do not need one. "Add a product to the Nothing US cart" drives the real nothing.tech pages in a browser, so it works whether or not nothing.tech offers an API for this.

### What information do I need to provide?

Required: url. Optional: quantity.

### What does it return?

It returns line, lines, total, currency, subtotal, variant_id, total_quantity.

### Do I need to be logged in to nothing.tech?

No. It only uses pages of nothing.tech that are reachable without signing in.

### Does it change anything on nothing.tech, or only read data?

It makes changes on nothing.tech, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/nothing.tech/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/nothing.tech/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/nothing.tech/add_to_cart
