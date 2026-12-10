# Add Abt product to cart

Automatically add Abt product to cart on abt.com. Add one Abt (abt.com) product to the browser's cart, which needs no sign-in, by its product id, with a quantity the product page offers. Another size or color is its own product id (see options and variants of Get Abt product). Returns the cart item id the site gives, the product's cart line after the add (title, brand, model, unit price, quantity) and the cart's item count and subtotal in US dollars. A product the page offers no add-to-cart button for (not sold online, call for availability) and a quantity the page does not offer are refused. It never checks out or pays.

- Site: abt.com
- Address: `reduck/abt.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/abt.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/abt.com/add_to_cart
```

## Input

- `product_id` (string, required): Abt product id, as in /p/<id>.html (from search-products, list_deals or get-product).
- `quantity` (integer, optional): How many to add. Must be offered by the quantity picker of the product page.

## Output

- `line` (object | null, required): The product's cart line after the add; null if the cart does not list it.
- `product_id` (string, required)
- `quantity_added` (integer, required)
- `currency` (string | null, optional)
- `subtotal` (number | null, optional)
- `cart_count` (integer | null, optional): Items in the cart, as the site counts them.
- `cart_item_id` (string | null, optional): The id the site gives the cart item.

## FAQ

### What does "Add Abt product to cart" do?

Add one Abt (abt.com) product to the browser's cart, which needs no sign-in, by its product id, with a quantity the product page offers. Another size or color is its own product id (see options and variants of Get Abt product). Returns the cart item id the site gives, the product's cart line after the add (title, brand, model, unit price, quantity) and the cart's item count and subtotal in US dollars. A product the page offers no add-to-cart button for (not sold online, call for availability) and a quantity the page does not offer are refused. It never checks out or pays.

### How do I automatically add Abt product to cart on abt.com?

Ask an AI agent connected to Reduck to run reduck/abt.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/abt.com/add_to_cart

### Is there a abt.com API to add Abt product to cart?

You do not need one. "Add Abt product to cart" drives the real abt.com pages in a browser, so it works whether or not abt.com offers an API for this.

### What information do I need to provide?

Required: product_id. Optional: quantity.

### What does it return?

It returns line, currency, subtotal, cart_count, product_id, cart_item_id, quantity_added.

### Do I need to be logged in to abt.com?

No. It only uses pages of abt.com that are reachable without signing in.

### Does it change anything on abt.com, or only read data?

It makes changes on abt.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/abt.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/abt.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/abt.com/add_to_cart
