# Remove Aaron's product from cart

Automatically remove Aaron's product from cart on aarons.com. Remove a product from the Aaron's (rent-to-own) cart of the browser, with no sign-in, by its SKU, and return what is left in the cart. Aaron's cart holds one lease at a time and its cart page offers only a remove-all action, so the script removes the product only when it is the cart's one item; a cart that somehow lists other items too fails without removing anything. A product that is not in the cart is reported as not present rather than failing. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"), because the site blocks other browsers; a new managed browser starts with an empty cart, so run it in the browser that added the item.

- Site: aarons.com
- Address: `reduck/aarons.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aarons.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aarons.com/remove_from_cart
```

## Input

- `sku` (string, required): Aaron's item id of the cart item to remove, e.g. 7301NTJ, as List Aaron's cart items returns it.

## Output

- `sku` (string, required)
- `remaining` (array, required): The items left in the cart after the call.
- `was_present` (boolean, required): True when the product was in the cart and is now removed; false when it was not in the cart (nothing changed).

## FAQ

### What does "Remove Aaron's product from cart" do?

Remove a product from the Aaron's (rent-to-own) cart of the browser, with no sign-in, by its SKU, and return what is left in the cart. Aaron's cart holds one lease at a time and its cart page offers only a remove-all action, so the script removes the product only when it is the cart's one item; a cart that somehow lists other items too fails without removing anything. A product that is not in the cart is reported as not present rather than failing. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"), because the site blocks other browsers; a new managed browser starts with an empty cart, so run it in the browser that added the item.

### How do I automatically remove Aaron's product from cart on aarons.com?

Ask an AI agent connected to Reduck to run reduck/aarons.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aarons.com/remove_from_cart

### Is there a aarons.com API to remove Aaron's product from cart?

You do not need one. "Remove Aaron's product from cart" drives the real aarons.com pages in a browser, so it works whether or not aarons.com offers an API for this.

### What information do I need to provide?

Required: sku.

### What does it return?

It returns sku, remaining, was_present.

### Do I need to be logged in to aarons.com?

No. It only uses pages of aarons.com that are reachable without signing in.

### Does it change anything on aarons.com, or only read data?

It makes changes on aarons.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aarons.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aarons.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aarons.com/remove_from_cart
