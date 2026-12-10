# Remove a product from the CDW cart

Automatically remove a product from the CDW cart on cdw.com. Remove a product from this browser's CDW (cdw.com, US) cart, whatever its quantity, with the cart page's own remove button, and return the cart after: each line with its CDW product code, name, quantity and prices in US dollars, plus the total units and subtotal. Takes the CDW product code or link (as list_cart_items and add_to_cart return it). Works signed out: the cart lives with the browser. A product that is not in the cart returns removed false and changes nothing. Nothing is ordered.

- Site: cdw.com
- Address: `reduck/cdw.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cdw.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cdw.com/remove_from_cart
```

## Input

- `product` (string, required): The CDW product code of the cart line (product_code from list_cart_items), or the product link. The whole line goes, whatever its quantity.

## Output

- `count` (integer, required): Total quantity across the lines after the removal.
- `lines` (array, required)
- `removed` (boolean, required): False when the product was not in the cart; nothing was changed then.
- `product_code` (string, required)
- `currency` (string, optional)
- `subtotal` (number | null, optional): In US dollars, before tax and shipping; null for an empty cart.

## FAQ

### What does "Remove a product from the CDW cart" do?

Remove a product from this browser's CDW (cdw.com, US) cart, whatever its quantity, with the cart page's own remove button, and return the cart after: each line with its CDW product code, name, quantity and prices in US dollars, plus the total units and subtotal. Takes the CDW product code or link (as list_cart_items and add_to_cart return it). Works signed out: the cart lives with the browser. A product that is not in the cart returns removed false and changes nothing. Nothing is ordered.

### How do I automatically remove a product from the CDW cart on cdw.com?

Ask an AI agent connected to Reduck to run reduck/cdw.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cdw.com/remove_from_cart

### Is there a cdw.com API to remove a product from the CDW cart?

You do not need one. "Remove a product from the CDW cart" drives the real cdw.com pages in a browser, so it works whether or not cdw.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns count, lines, removed, currency, subtotal, product_code.

### Do I need to be logged in to cdw.com?

No. It only uses pages of cdw.com that are reachable without signing in.

### Does it change anything on cdw.com, or only read data?

It makes changes on cdw.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cdw.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cdw.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cdw.com/remove_from_cart
