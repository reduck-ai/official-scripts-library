# Add an Insight product to cart

Automatically add an Insight product to cart on insight.com. Add 1 to 999 units of an Insight (insight.com, US) product to this browser's cart, from its link or Insight part number (as search-products and get-product return them), with the product page's own Add to cart button, and return the cart after the add: each line with its line id, Insight part number, name, maker, manufacturer part number, quantity, unit price and line price in US dollars, plus the total units and the subtotal. Works signed out, as a guest: the cart lives with the browser, and a product already in it gets the units added. Nothing is ordered. A part number Insight does not have is refused.

- Site: insight.com
- Address: `reduck/insight.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/insight.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/insight.com/add_to_cart
```

## Input

- `product` (string, required): The product link (https://www.insight.com/en_US/shop/product/<Insight #>/...) or the Insight part number, as search-products and get-product return them.
- `quantity` (integer, optional): Units to add, 1 to 999.

## Output

- `added` (integer, required)
- `count` (integer, required)
- `lines` (array, required)
- `quantity` (integer, required): Units of this product in the cart after the add.
- `product_code` (string, required)
- `currency` (string, optional)
- `subtotal` (number | null, optional): In US dollars, before tax and shipping.

## FAQ

### What does "Add an Insight product to cart" do?

Add 1 to 999 units of an Insight (insight.com, US) product to this browser's cart, from its link or Insight part number (as search-products and get-product return them), with the product page's own Add to cart button, and return the cart after the add: each line with its line id, Insight part number, name, maker, manufacturer part number, quantity, unit price and line price in US dollars, plus the total units and the subtotal. Works signed out, as a guest: the cart lives with the browser, and a product already in it gets the units added. Nothing is ordered. A part number Insight does not have is refused.

### How do I automatically add an Insight product to cart on insight.com?

Ask an AI agent connected to Reduck to run reduck/insight.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/insight.com/add_to_cart

### Is there a insight.com API to add an Insight product to cart?

You do not need one. "Add an Insight product to cart" drives the real insight.com pages in a browser, so it works whether or not insight.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: quantity.

### What does it return?

It returns added, count, lines, currency, quantity, subtotal, product_code.

### Do I need to be logged in to insight.com?

No. It only uses pages of insight.com that are reachable without signing in.

### Does it change anything on insight.com, or only read data?

It makes changes on insight.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/insight.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/insight.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/insight.com/add_to_cart
