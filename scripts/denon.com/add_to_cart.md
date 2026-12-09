# Add Denon product to cart

Automatically add Denon product to cart on denon.com. Put one product of the Denon US store (denon.com/en-us) in the cart of the browser, from its URL or its product id (for example 300609), with an optional color and quantity. The cart needs no sign-in. Returns the product's cart line after the add (its quantity and price), the store's message, the number of items in the cart and its subtotal. A product that is out of stock, archived or offered only through retailers has no add-to-cart button and fails with an error that says so.

- Site: denon.com
- Address: `reduck/denon.com/add_to_cart`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/denon.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/denon.com/add_to_cart
```

## Input

- `id` (string, optional): The Denon product id, as search-products and get-product return it, for example 300609. Give url or id.
- `url` (string, optional): The product page, as search-products and get-product return it (https://www.denon.com/en-us/product/...). Give url or id.
- `color` (string, optional): The color to add, as get-product lists it in colors (for example Black or White). Omit to keep the color the page shows.
- `quantity` (integer, optional): How many to add. Must be offered in the quantity list of the product page.

## Output

- `sku` (string, required): The variant added, for example 300609-01-00-101.
- `line` (object | null, required): The product's line in the cart after the add.
- `url` (string, optional)
- `color` (string | null, optional): The color selected on the page when the item was added.
- `message` (string | null, optional): The store's answer, for example "Product added to cart".
- `subtotal` (string | null, optional): The cart subtotal as the store writes it, for example $1,399.00.
- `cart_count` (integer | null, optional)

## FAQ

### What does "Add Denon product to cart" do?

Put one product of the Denon US store (denon.com/en-us) in the cart of the browser, from its URL or its product id (for example 300609), with an optional color and quantity. The cart needs no sign-in. Returns the product's cart line after the add (its quantity and price), the store's message, the number of items in the cart and its subtotal. A product that is out of stock, archived or offered only through retailers has no add-to-cart button and fails with an error that says so.

### How do I automatically add Denon product to cart on denon.com?

Ask an AI agent connected to Reduck to run reduck/denon.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/denon.com/add_to_cart

### Is there a denon.com API to add Denon product to cart?

You do not need one. "Add Denon product to cart" drives the real denon.com pages in a browser, so it works whether or not denon.com offers an API for this.

### What information do I need to provide?

Optional: id, url, color, quantity.

### What does it return?

It returns sku, url, line, color, message, subtotal, cart_count.

### Do I need to be logged in to denon.com?

No. It only uses pages of denon.com that are reachable without signing in.

### Does it change anything on denon.com, or only read data?

It makes changes on denon.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/denon.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/denon.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/denon.com/add_to_cart
