# Add a Courir France product to the cart

Automatically add a Courir France product to the cart on courir.com. Put one product of Courir France (courir.com) in the guest cart of the browser, from its link or its product id, in a size and a quantity. Returns the cart line of the product after the add (name, colour, size, quantity, most units allowed, price in euros and the price before the discount), the number of units in the cart, the subtotal and the total. A size that is out of stock or does not exist, a product with several sizes and no size given, or more units than Courir allows are refused. The cart is the one of the browser, not of an account. Courir answers HTTP 403 to managed browsers: run it on a device.

- Site: courir.com
- Address: `reduck/courir.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/courir.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/courir.com/add_to_cart
```

## Input

- `url` (string, optional): A Courir France product page, https://www.courir.com/fr/p/<name>-<id>.html, as search-products or get-product return it. Give url or product_id.
- `size` (string, optional): The size as get-product returns it in sizes (for example "42", "42,5", "M", "TU"). Needed when the product has more than one size.
- `quantity` (integer, optional): How many units to add. Courir allows a few units of one variant per cart (4 for most): more is refused.
- `product_id` (string, optional): The product id of Courir (for example 1227773), as search-products or get-product return it. Give url or product_id.

## Output

- `line` (object, required): The line of the variant in the cart after the add.
- `cart_count` (integer, required): The units the cart holds, all lines together.
- `product_id` (string, required): The product (model and colour) that was added.
- `variant_id` (string, required): The id of the product in the chosen size.
- `size` (string | null, optional)
- `total` (number | null, optional): The total of the cart, in currency.
- `currency` (string | null, optional)
- `subtotal` (number | null, optional): The amount of the items, in currency.

## FAQ

### What does "Add a Courir France product to the cart" do?

Put one product of Courir France (courir.com) in the guest cart of the browser, from its link or its product id, in a size and a quantity. Returns the cart line of the product after the add (name, colour, size, quantity, most units allowed, price in euros and the price before the discount), the number of units in the cart, the subtotal and the total. A size that is out of stock or does not exist, a product with several sizes and no size given, or more units than Courir allows are refused. The cart is the one of the browser, not of an account. Courir answers HTTP 403 to managed browsers: run it on a device.

### How do I automatically add a Courir France product to the cart on courir.com?

Ask an AI agent connected to Reduck to run reduck/courir.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/courir.com/add_to_cart

### Is there a courir.com API to add a Courir France product to the cart?

You do not need one. "Add a Courir France product to the cart" drives the real courir.com pages in a browser, so it works whether or not courir.com offers an API for this.

### What information do I need to provide?

Optional: url, size, quantity, product_id.

### What does it return?

It returns line, size, total, currency, subtotal, cart_count, product_id, variant_id.

### Do I need to be logged in to courir.com?

No. It only uses pages of courir.com that are reachable without signing in.

### Does it change anything on courir.com, or only read data?

It makes changes on courir.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/courir.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/courir.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/courir.com/add_to_cart
