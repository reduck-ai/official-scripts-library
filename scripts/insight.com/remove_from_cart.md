# Remove a product from the Insight cart

Automatically remove a product from the Insight cart on insight.com. Remove a product from this browser's Insight (insight.com, US) cart, whatever its quantity, with the cart page's own Delete link, and return the cart after: each line with its line id, Insight part number, name, maker, manufacturer part number, quantity, unit price and line price in US dollars, plus the total units and the subtotal. Takes the Insight part number or product link (as list_cart_items and add_to_cart return it). Works signed out, as a guest. A product that is not in the cart returns removed false and changes nothing.

- Site: insight.com
- Address: `reduck/insight.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/insight.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/insight.com/remove_from_cart
```

## Input

- `product` (string, required): The Insight part number of the cart line (product_code from list_cart_items), or the product link. The whole line goes, whatever its quantity.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `removed` (boolean, required): False when the product was not in the cart; nothing was changed then.
- `product_code` (string, required)
- `currency` (string, optional)
- `subtotal` (number | null, optional): In US dollars, before tax and shipping; null when the cart page shows none.

## FAQ

### What does "Remove a product from the Insight cart" do?

Remove a product from this browser's Insight (insight.com, US) cart, whatever its quantity, with the cart page's own Delete link, and return the cart after: each line with its line id, Insight part number, name, maker, manufacturer part number, quantity, unit price and line price in US dollars, plus the total units and the subtotal. Takes the Insight part number or product link (as list_cart_items and add_to_cart return it). Works signed out, as a guest. A product that is not in the cart returns removed false and changes nothing.

### How do I automatically remove a product from the Insight cart on insight.com?

Ask an AI agent connected to Reduck to run reduck/insight.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/insight.com/remove_from_cart

### Is there a insight.com API to remove a product from the Insight cart?

You do not need one. "Remove a product from the Insight cart" drives the real insight.com pages in a browser, so it works whether or not insight.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns count, lines, removed, currency, subtotal, product_code.

### Do I need to be logged in to insight.com?

No. It only uses pages of insight.com that are reachable without signing in.

### Does it change anything on insight.com, or only read data?

It makes changes on insight.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/insight.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/insight.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/insight.com/remove_from_cart
