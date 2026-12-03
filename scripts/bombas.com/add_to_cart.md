# Add to Bombas cart

Automatically add to Bombas cart on bombas.com. Add a Bombas product to the cart in the color and size you choose, and get the cart back.

- Site: bombas.com
- Address: `reduck/bombas.com/add_to_cart`
- Updated: 2026-12-02 (v1)
- Author: Reduck AI (reduck)

## About

Give it the color and size from Get Bombas product. You get the cart after the change, in its currency. A variant that is sold out, or that is not of that product, fails and adds nothing. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bombas.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bombas.com/add_to_cart
```

## Input

- `product` (string, required): The product handle or its bombas.com link.
- `variant_id` (integer, required): The variant's variant_id from Get Bombas product.
- `quantity` (integer, optional)

## Output

- `count` (integer, required)
- `lines` (array, required)
- `added_variant_id` (integer, required)
- `currency` (string, optional)
- `subtotal` (number, optional)

## FAQ

### What does "Add to Bombas cart" do?

Add a product of the Bombas store (bombas.com) to this browser's cart in the variant (color and size) given by its variant_id, and return the cart in its currency. A variant that is sold out or not of that product fails with an error and adds nothing.

### How do I automatically add to Bombas cart on bombas.com?

Ask an AI agent connected to Reduck to run reduck/bombas.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bombas.com/add_to_cart

### Is there a bombas.com API to add to Bombas cart?

You do not need one. "Add to Bombas cart" drives the real bombas.com pages in a browser, so it works whether or not bombas.com offers an API for this.

### What information do I need to provide?

Required: product, variant_id. Optional: quantity.

### What does it return?

It returns count, lines, currency, subtotal, added_variant_id.

### Do I need to be logged in to bombas.com?

No. It only uses pages of bombas.com that are reachable without signing in.

### Does it change anything on bombas.com, or only read data?

It makes changes on bombas.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bombas.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bombas.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bombas.com/add_to_cart
