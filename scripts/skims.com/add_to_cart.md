# Add to SKIMS cart

Automatically add to SKIMS cart on skims.com. Add a SKIMS product to the cart in the size you choose, and get the cart back.

- Site: skims.com
- Address: `reduck/skims.com/add_to_cart`
- Updated: 2026-12-02 (v1)
- Author: Reduck AI (reduck)

## About

It works on the SKIMS US store. Give it the size from Get SKIMS product. You get the cart after the change. A size that is sold out, or that is not of that product, fails and adds nothing. The store can refuse a size that Get SKIMS product still shows in stock. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/skims.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/skims.com/add_to_cart
```

## Input

- `product` (string, required): The product handle or its skims.com link.
- `variant_id` (integer, required): The variant's variant_id from Get SKIMS product.
- `quantity` (integer, optional)

## Output

- `count` (integer, required)
- `lines` (array, required)
- `added_variant_id` (integer, required)
- `currency` (string, optional)
- `subtotal` (number, optional)

## FAQ

### What does "Add to SKIMS cart" do?

Add a product of the SKIMS US store (skims.com) to this browser's cart in the variant given by its variant_id, and return the cart. A variant that is sold out (the store can refuse one that Get SKIMS product still lists as in stock) or not of that product fails with an error and adds nothing.

### How do I automatically add to SKIMS cart on skims.com?

Ask an AI agent connected to Reduck to run reduck/skims.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/skims.com/add_to_cart

### Is there a skims.com API to add to SKIMS cart?

You do not need one. "Add to SKIMS cart" drives the real skims.com pages in a browser, so it works whether or not skims.com offers an API for this.

### What information do I need to provide?

Required: product, variant_id. Optional: quantity.

### What does it return?

It returns count, lines, currency, subtotal, added_variant_id.

### Do I need to be logged in to skims.com?

No. It only uses pages of skims.com that are reachable without signing in.

### Does it change anything on skims.com, or only read data?

It makes changes on skims.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/skims.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/skims.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/skims.com/add_to_cart
