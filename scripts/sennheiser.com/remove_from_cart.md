# Remove Sennheiser US product from cart

Automatically remove Sennheiser US product from cart on sennheiser.com. Remove a product from the browser's guest cart at Sennheiser's US store (www.sennheiser.com, the pro audio store), by its article number as List Sennheiser US cart items returns it, whatever its quantity, and return what is left in the cart. No sign-in is needed. A product that is not in the cart is reported as not present rather than failing, and nothing changes.

- Site: sennheiser.com
- Address: `reduck/sennheiser.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sennheiser.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sennheiser.com/remove_from_cart
```

## Input

- `article_number` (string, required): The article number of the cart line to remove, e.g. 004513, as List Sennheiser US cart items returns it (the number at the end of the product page link).

## Output

- `remaining` (array, required)
- `was_present` (boolean, required)
- `article_number` (string, required)
- `subtotal` (number | null, optional)
- `cart_count` (integer, optional)
- `subtotal_text` (string | null, optional)
- `removed_quantity` (integer | null, optional): null when the product was not in the cart.

## FAQ

### What does "Remove Sennheiser US product from cart" do?

Remove a product from the browser's guest cart at Sennheiser's US store (www.sennheiser.com, the pro audio store), by its article number as List Sennheiser US cart items returns it, whatever its quantity, and return what is left in the cart. No sign-in is needed. A product that is not in the cart is reported as not present rather than failing, and nothing changes.

### How do I automatically remove Sennheiser US product from cart on sennheiser.com?

Ask an AI agent connected to Reduck to run reduck/sennheiser.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sennheiser.com/remove_from_cart

### Is there a sennheiser.com API to remove Sennheiser US product from cart?

You do not need one. "Remove Sennheiser US product from cart" drives the real sennheiser.com pages in a browser, so it works whether or not sennheiser.com offers an API for this.

### What information do I need to provide?

Required: article_number.

### What does it return?

It returns subtotal, remaining, cart_count, was_present, subtotal_text, article_number, removed_quantity.

### Do I need to be logged in to sennheiser.com?

No. It only uses pages of sennheiser.com that are reachable without signing in.

### Does it change anything on sennheiser.com, or only read data?

It makes changes on sennheiser.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sennheiser.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sennheiser.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sennheiser.com/remove_from_cart
