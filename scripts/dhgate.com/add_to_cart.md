# Add a DHgate product to the cart

Automatically add a DHgate product to the cart on dhgate.com. Put one DHgate product in the cart of the browser, signed out (a guest cart) or signed in: give its item code or URL, the variant (sku_id from get-product's variations; DHgate's selected variant when omitted) and the quantity (at least the product's minimum order). Returns the cart line id DHgate created, the item code, variant and quantity added, and how many lines the cart holds now. A quantity below the minimum order, or a variant the product does not have, is refused with an error that says so. It never orders or pays.

- Site: dhgate.com
- Address: `reduck/dhgate.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dhgate.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dhgate.com/add_to_cart
```

## Input

- `url` (string, optional): The product's page, https://www.dhgate.com/product/<name>/<item code>.html. Give this or item_code.
- `sku_id` (string, optional): The variant to add, a sku_id from get-product's variations. Omit for the variant DHgate selects.
- `quantity` (integer, optional): How many pieces to add; at least the product's minimum order. Omit for the minimum order.
- `item_code` (string, optional): DHgate's item code of the product (from search-products or get-product). Give this or url.

## Output

- `sku_id` (string, required)
- `quantity` (integer, required)
- `item_code` (string, required)
- `cart_item_id` (string, required): DHgate's id of the cart line created or updated.
- `options` (object, optional)
- `cart_size` (integer | null, optional): How many lines the cart holds after the add.
- `signed_in` (boolean, optional): False when the item went to the browser's guest cart.

## FAQ

### What does "Add a DHgate product to the cart" do?

Put one DHgate product in the cart of the browser, signed out (a guest cart) or signed in: give its item code or URL, the variant (sku_id from get-product's variations; DHgate's selected variant when omitted) and the quantity (at least the product's minimum order). Returns the cart line id DHgate created, the item code, variant and quantity added, and how many lines the cart holds now. A quantity below the minimum order, or a variant the product does not have, is refused with an error that says so. It never orders or pays.

### How do I automatically add a DHgate product to the cart on dhgate.com?

Ask an AI agent connected to Reduck to run reduck/dhgate.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dhgate.com/add_to_cart

### Is there a dhgate.com API to add a DHgate product to the cart?

You do not need one. "Add a DHgate product to the cart" drives the real dhgate.com pages in a browser, so it works whether or not dhgate.com offers an API for this.

### What information do I need to provide?

Optional: url, sku_id, quantity, item_code.

### What does it return?

It returns sku_id, options, quantity, cart_size, item_code, signed_in, cart_item_id.

### Do I need to be logged in to dhgate.com?

No. It only uses pages of dhgate.com that are reachable without signing in.

### Does it change anything on dhgate.com, or only read data?

It makes changes on dhgate.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dhgate.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dhgate.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dhgate.com/add_to_cart
