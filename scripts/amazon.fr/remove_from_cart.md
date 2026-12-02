# Remove Amazon.fr product from cart

Automatically remove Amazon.fr product from cart on amazon.fr. Remove a product from your Amazon.fr cart, whatever its quantity, and get what is left in the cart.

- Site: amazon.fr
- Address: `reduck/amazon.fr/remove_from_cart`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Use it to clean up the cart before you order. Give the product's ASIN. A product that is not in the cart is reported as not present, not as a failure. It changes your cart as you. It needs a browser signed in to Amazon.fr.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amazon.fr/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amazon.fr/remove_from_cart
```

## Input

- `asin` (string, required): ASIN of the cart line to delete.

## Output

- `asin` (string, required)
- `remaining` (array, required)
- `was_present` (boolean, required)
- `removed_quantity` (integer | null, optional)

## FAQ

### What does "Remove Amazon.fr product from cart" do?

Remove a product from your Amazon.fr shopping cart by ASIN, whatever its quantity, and return what is left in the cart. A product that is not in the cart is reported as not present rather than failing.

### How do I automatically remove Amazon.fr product from cart on amazon.fr?

Ask an AI agent connected to Reduck to run reduck/amazon.fr/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.fr/remove_from_cart

### Is there a amazon.fr API to remove Amazon.fr product from cart?

You do not need one. "Remove Amazon.fr product from cart" drives the real amazon.fr pages in a browser, so it works whether or not amazon.fr offers an API for this.

### What information do I need to provide?

Required: asin.

### What does it return?

It returns asin, remaining, was_present, removed_quantity.

### Do I need to be logged in to amazon.fr?

Yes. It acts as you on amazon.fr: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for amazon.fr.

### Does it change anything on amazon.fr, or only read data?

It makes changes on amazon.fr, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazon.fr/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.fr/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazon.fr/remove_from_cart
