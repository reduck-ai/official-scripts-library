# Add Amazon product to cart

Automatically add Amazon product to cart on amazon.com. Add a product to your Amazon.com cart, with a quantity.

- Site: amazon.com
- Address: `reduck/amazon.com/add_to_cart`
- Updated: 2026-11-30 (v11)
- Author: Reduck AI (reduck)

## About

Use it to fill your cart from an agent before you check out. It adds the product to your cart as you, and gives back its cart line and the cart's item count and subtotal. Products that offer only Buy Now or Pre-order fail: use Buy Amazon product now for those. It needs a browser signed in to Amazon.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amazon.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amazon.com/add_to_cart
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

### What does "Add Amazon product to cart" do?

Add a product to your Amazon.com shopping cart by ASIN, with an optional quantity. Returns the product's cart line after the add (quantity, price) and the cart's item count and subtotal. Products whose page offers only Buy Now or Pre-order now have no add-to-cart button and fail; use Buy Amazon product now for those.

### How do I automatically add Amazon product to cart on amazon.com?

Ask an AI agent connected to Reduck to run reduck/amazon.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.com/add_to_cart

### Is there a amazon.com API to add Amazon product to cart?

You do not need one. "Add Amazon product to cart" drives the real amazon.com pages in a browser, so it works whether or not amazon.com offers an API for this.

### What information do I need to provide?

Required: asin. Optional: quantity.

### What does it return?

It returns asin, line, subtotal, cart_count.

### Do I need to be logged in to amazon.com?

Yes. It acts as you on amazon.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for amazon.com.

### Does it change anything on amazon.com, or only read data?

It makes changes on amazon.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazon.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazon.com/add_to_cart
