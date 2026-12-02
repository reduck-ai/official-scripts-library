# Add to Allbirds cart

Automatically add to Allbirds cart on allbirds.com. Add an Allbirds product to the cart in the size you choose, and get the cart back.

- Site: allbirds.com
- Address: `reduck/allbirds.com/add_to_cart`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Give it the product and the size, or no size when the product has only one. You get the cart after the change. A size that is sold out, or that is not a size of that product, fails and adds nothing. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/allbirds.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/allbirds.com/add_to_cart
```

## Input

- `product` (string, required): The product handle or its allbirds.com link.
- `quantity` (integer, optional)
- `variant_id` (integer, optional): The variant (size) from Get Allbirds product. Needed when the product has more than one.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `added_variant_id` (integer, required)
- `currency` (string, optional)
- `subtotal` (number, optional)

## FAQ

### What does "Add to Allbirds cart" do?

Add a product of the Allbirds store (allbirds.com) to this browser's cart, in the size (variant) given or its only variant, and return the cart. A size that is sold out or not of that product fails with an error and adds nothing.

### How do I automatically add to Allbirds cart on allbirds.com?

Ask an AI agent connected to Reduck to run reduck/allbirds.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/allbirds.com/add_to_cart

### Is there a allbirds.com API to add to Allbirds cart?

You do not need one. "Add to Allbirds cart" drives the real allbirds.com pages in a browser, so it works whether or not allbirds.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: quantity, variant_id.

### What does it return?

It returns count, lines, currency, subtotal, added_variant_id.

### Do I need to be logged in to allbirds.com?

No. It only uses pages of allbirds.com that are reachable without signing in.

### Does it change anything on allbirds.com, or only read data?

It makes changes on allbirds.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/allbirds.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/allbirds.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/allbirds.com/add_to_cart
