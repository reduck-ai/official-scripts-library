# Add ViewSonic US product to cart

Automatically add ViewSonic US product to cart on viewsonic.com. Add a product of the ViewSonic US store (viewsonic.com/us) to the browser's cart, from its URL or its product id (the product_id that search-products and get-product return), with a quantity. Works without signing in. Returns the product's cart line after the add (item id, quantity, price), the cart's item count and subtotal. A product the store sells only through its sales team (Contact Sales) or that is out of stock fails with a user error, as does a quantity the store refuses.

- Site: viewsonic.com
- Address: `reduck/viewsonic.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/viewsonic.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/viewsonic.com/add_to_cart
```

## Input

- `url` (string, optional): The product page on viewsonic.com/us. Pass url or product_id.
- `quantity` (integer, optional): How many to add.
- `product_id` (string, optional): The store's product id, as search-products and get-product return it. Pass url or product_id.

## Output

- `line` (object | null, required): The product's line in the cart after the add; null if the cart does not show it.
- `product_id` (string, required)
- `currency` (string | null, optional)
- `subtotal` (number | null, optional)
- `cart_count` (integer | null, optional)

## FAQ

### What does "Add ViewSonic US product to cart" do?

Add a product of the ViewSonic US store (viewsonic.com/us) to the browser's cart, from its URL or its product id (the product_id that search-products and get-product return), with a quantity. Works without signing in. Returns the product's cart line after the add (item id, quantity, price), the cart's item count and subtotal. A product the store sells only through its sales team (Contact Sales) or that is out of stock fails with a user error, as does a quantity the store refuses.

### How do I automatically add ViewSonic US product to cart on viewsonic.com?

Ask an AI agent connected to Reduck to run reduck/viewsonic.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/viewsonic.com/add_to_cart

### Is there a viewsonic.com API to add ViewSonic US product to cart?

You do not need one. "Add ViewSonic US product to cart" drives the real viewsonic.com pages in a browser, so it works whether or not viewsonic.com offers an API for this.

### What information do I need to provide?

Optional: url, quantity, product_id.

### What does it return?

It returns line, currency, subtotal, cart_count, product_id.

### Do I need to be logged in to viewsonic.com?

No. It only uses pages of viewsonic.com that are reachable without signing in.

### Does it change anything on viewsonic.com, or only read data?

It makes changes on viewsonic.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/viewsonic.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/viewsonic.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/viewsonic.com/add_to_cart
