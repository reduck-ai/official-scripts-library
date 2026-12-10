# Add a CDW product to cart

Automatically add a CDW product to cart on cdw.com. Add 1 to 99 units of a CDW (cdw.com, US) product to this browser's cart, from its link or CDW product code (as search-products and get-product return them), at the advertised price, as the product page's Add to Cart button does. Works signed out: the cart lives with the browser, and a product already in it gets the units added to its line. Returns the product's cart line after the add (line id, quantity, units this run added, unit price, price before discount, line price in US dollars) and the cart's unit count and total. Nothing is ordered. A code with no product is refused; a product the page offers no Add to Cart button for fails with an error.

- Site: cdw.com
- Address: `reduck/cdw.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cdw.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cdw.com/add_to_cart
```

## Input

- `product` (string, required): The product link (https://www.cdw.com/product/<name>/<code>) or the CDW product code (CDW#), as search-products, list_deals and get-product return them.
- `quantity` (integer, optional): Units to add, 1 to 99.

## Output

- `added` (integer, required): Units this run added.
- `quantity` (integer, required): Units of this product in the cart after the add.
- `product_code` (string, required)
- `name` (string | null, optional)
- `line_id` (string | null, optional)
- `currency` (string, optional)
- `mfg_part` (string | null, optional)
- `image_url` (string | null, optional)
- `cart_count` (integer | null, optional): Total units in the cart after the add.
- `cart_total` (number | null, optional): In US dollars, before tax and shipping.
- `line_price` (number | null, optional): Unit price times the quantity in the cart, in US dollars.
- `list_price` (number | null, optional): The struck-through unit price, in US dollars, when the site gives one above the unit price.
- `unit_price` (number | null, optional): In US dollars.
- `price_label` (string | null, optional): The price the line uses, as written, for example Advertised Price.

## FAQ

### What does "Add a CDW product to cart" do?

Add 1 to 99 units of a CDW (cdw.com, US) product to this browser's cart, from its link or CDW product code (as search-products and get-product return them), at the advertised price, as the product page's Add to Cart button does. Works signed out: the cart lives with the browser, and a product already in it gets the units added to its line. Returns the product's cart line after the add (line id, quantity, units this run added, unit price, price before discount, line price in US dollars) and the cart's unit count and total. Nothing is ordered. A code with no product is refused; a product the page offers no Add to Cart button for fails with an error.

### How do I automatically add a CDW product to cart on cdw.com?

Ask an AI agent connected to Reduck to run reduck/cdw.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cdw.com/add_to_cart

### Is there a cdw.com API to add a CDW product to cart?

You do not need one. "Add a CDW product to cart" drives the real cdw.com pages in a browser, so it works whether or not cdw.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: quantity.

### What does it return?

It returns name, added, line_id, currency, mfg_part, quantity, image_url, cart_count, cart_total, line_price, list_price, unit_price, price_label, product_code.

### Do I need to be logged in to cdw.com?

No. It only uses pages of cdw.com that are reachable without signing in.

### Does it change anything on cdw.com, or only read data?

It makes changes on cdw.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cdw.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cdw.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cdw.com/add_to_cart
