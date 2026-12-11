# Remove Jabra US product from cart

Automatically remove Jabra US product from cart on jabra.com. Remove a version of a product from the browser's guest cart at Jabra's US store (www.jabra.com), by its SKU as List Jabra US cart items returns it, whatever its quantity, and return what is left in the cart. No sign-in is needed. A SKU that is not in the cart is reported as not present rather than failing, and nothing changes. Jabra sends browsers outside the US to another country's store: run it on a managed browser with a US proxy (browser: "cloud", country: "US"), in the same browser as the adds.

- Site: jabra.com
- Address: `reduck/jabra.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/jabra.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/jabra.com/remove_from_cart
```

## Input

- `sku` (string, required): The SKU of the cart line to remove, as List Jabra US cart items returns it, e.g. 8300-119.

## Output

- `sku` (string, required)
- `remaining` (array, required)
- `was_present` (boolean, required)
- `currency` (string | null, optional)
- `subtotal` (number | null, optional)
- `cart_count` (integer, optional)
- `removed_quantity` (integer | null, optional): null when the SKU was not in the cart.

## FAQ

### What does "Remove Jabra US product from cart" do?

Remove a version of a product from the browser's guest cart at Jabra's US store (www.jabra.com), by its SKU as List Jabra US cart items returns it, whatever its quantity, and return what is left in the cart. No sign-in is needed. A SKU that is not in the cart is reported as not present rather than failing, and nothing changes. Jabra sends browsers outside the US to another country's store: run it on a managed browser with a US proxy (browser: "cloud", country: "US"), in the same browser as the adds.

### How do I automatically remove Jabra US product from cart on jabra.com?

Ask an AI agent connected to Reduck to run reduck/jabra.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jabra.com/remove_from_cart

### Is there a jabra.com API to remove Jabra US product from cart?

You do not need one. "Remove Jabra US product from cart" drives the real jabra.com pages in a browser, so it works whether or not jabra.com offers an API for this.

### What information do I need to provide?

Required: sku.

### What does it return?

It returns sku, currency, subtotal, remaining, cart_count, was_present, removed_quantity.

### Do I need to be logged in to jabra.com?

No. It only uses pages of jabra.com that are reachable without signing in.

### Does it change anything on jabra.com, or only read data?

It makes changes on jabra.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/jabra.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jabra.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/jabra.com/remove_from_cart
