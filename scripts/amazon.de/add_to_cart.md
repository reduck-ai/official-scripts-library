# Add Amazon.de product to cart

Automatically add Amazon.de product to cart on amazon.de. Add an Amazon.de product to your shopping cart, with the quantity you want.

- Site: amazon.de
- Address: `reduck/amazon.de/add_to_cart`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Give the product's id and an optional quantity. You get the product's cart line (quantity, price), the number of items in the cart and the subtotal. A product whose page offers only Buy Now or Pre-order has no add-to-cart button and fails; use the Buy Amazon product now script for it. It adds to the cart as you, so it needs a browser signed in to Amazon.de.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amazon.de/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amazon.de/add_to_cart
```

## Input

- `asin` (string, required): Product ASIN, e.g. B000Q5ZDLA.
- `quantity` (integer, optional): How many to add. Must be offered in the product page quantity picker.

## Output

- `asin` (string, required)
- `line` (object | null, required): The product's cart line after the add; null if it is not in the cart.
- `subtotal` (string | null, optional)
- `cart_count` (integer | null, optional)

## FAQ

### What does "Add Amazon.de product to cart" do?

Add a product to your Amazon.de shopping cart by ASIN, with an optional quantity. Returns the product's cart line after the add (quantity, price) and the cart's item count and subtotal. Products whose page offers only Buy Now or Pre-order now have no add-to-cart button and fail; use Buy Amazon product now for those.

### How do I automatically add Amazon.de product to cart on amazon.de?

Ask an AI agent connected to Reduck to run reduck/amazon.de/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.de/add_to_cart

### Is there a amazon.de API to add Amazon.de product to cart?

You do not need one. "Add Amazon.de product to cart" drives the real amazon.de pages in a browser, so it works whether or not amazon.de offers an API for this.

### What information do I need to provide?

Required: asin. Optional: quantity.

### What does it return?

It returns asin, line, subtotal, cart_count.

### Do I need to be logged in to amazon.de?

Yes. It acts as you on amazon.de: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for amazon.de.

### Does it change anything on amazon.de, or only read data?

It makes changes on amazon.de, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazon.de/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.de/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazon.de/add_to_cart
