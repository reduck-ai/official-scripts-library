# Add Provantage product to cart

Automatically add Provantage product to cart on provantage.com. Put one Provantage product in the cart of the browser, which needs no sign-in, by its SKU and with a quantity. Provantage keeps one line per product, so the quantity is what the line holds after the call: a product already in the cart has its line set to that quantity. Returns the product's cart line as the cart page shows it (name, part number, stock, unit price, price breakdown, notices such as a limit per customer, quantity), the cart item count and the subtotal. The cart can cap the quantity at a limit per customer: the returned quantity is the one the cart kept. An unknown SKU, or a product with no Add to Cart, is refused.

- Site: provantage.com
- Address: `reduck/provantage.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/provantage.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/provantage.com/add_to_cart
```

## Input

- `sku` (string, required): Provantage item code, e.g. BRTL06J (the sku that search-products, list_deals and get-product return).
- `quantity` (integer, optional): The quantity of this product the cart line should hold after the call. Provantage keeps one line per product: when the product is already in the cart, its line is set to this quantity, not increased by it.

## Output

- `sku` (string, required): The SKU added.
- `line` (object | null, required): The product's line on the cart page after the add.
- `currency` (string, optional): ISO currency code of the amounts, USD.
- `subtotal` (number | null, optional): Cart subtotal.
- `cart_count` (integer | null, optional): Number of items in the cart, from the cart summary of the header.
- `cart_summary` (string | null, optional): The cart summary of the header as written, e.g. 2 Items = $202.14.
- `subtotal_text` (string | null, optional): Cart subtotal as written.

## FAQ

### What does "Add Provantage product to cart" do?

Put one Provantage product in the cart of the browser, which needs no sign-in, by its SKU and with a quantity. Provantage keeps one line per product, so the quantity is what the line holds after the call: a product already in the cart has its line set to that quantity. Returns the product's cart line as the cart page shows it (name, part number, stock, unit price, price breakdown, notices such as a limit per customer, quantity), the cart item count and the subtotal. The cart can cap the quantity at a limit per customer: the returned quantity is the one the cart kept. An unknown SKU, or a product with no Add to Cart, is refused.

### How do I automatically add Provantage product to cart on provantage.com?

Ask an AI agent connected to Reduck to run reduck/provantage.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/provantage.com/add_to_cart

### Is there a provantage.com API to add Provantage product to cart?

You do not need one. "Add Provantage product to cart" drives the real provantage.com pages in a browser, so it works whether or not provantage.com offers an API for this.

### What information do I need to provide?

Required: sku. Optional: quantity.

### What does it return?

It returns sku, line, currency, subtotal, cart_count, cart_summary, subtotal_text.

### Do I need to be logged in to provantage.com?

No. It only uses pages of provantage.com that are reachable without signing in.

### Does it change anything on provantage.com, or only read data?

It makes changes on provantage.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/provantage.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/provantage.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/provantage.com/add_to_cart
