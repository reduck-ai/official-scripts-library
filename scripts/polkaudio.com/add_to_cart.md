# Add Polk Audio product to cart

Automatically add Polk Audio product to cart on polkaudio.com. Put one product of the Polk Audio US store (polkaudio.com/en-us) in the cart of the browser, from its URL or its id (for example 300443), with its options (for example {"color": "Black"}, value ids from get-product) and a quantity. Needs no sign-in. Returns the message of the site, the cart line of the product (SKU, quantity, price, options) and the cart's item count and subtotal. A product that is out of stock, an option the product does not have or a quantity the page does not offer is refused.

- Site: polkaudio.com
- Address: `reduck/polkaudio.com/add_to_cart`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/polkaudio.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/polkaudio.com/add_to_cart
```

## Input

- `url` (string, optional): The URL of a product page of polkaudio.com/en-us, as search-products and get-product return it. Give url or product_id.
- `options` (object, optional): The variant to add, as option id to value id from the options of get-product, for example {"color": "Black"}. Omit for the variant the page shows first.
- `quantity` (integer, optional): How many to add. Must be a value of the quantity list of the product page.
- `product_id` (string, optional): The id of the product, the number at the end of its URL, for example 300443.

## Output

- `sku` (string, required): The id of the variant added.
- `line` (object | null, required): The cart line of the variant after the add. Null when the cart has no line for it.
- `product_id` (string, required)
- `quantity_added` (integer, required)
- `message` (string | null, optional): The message of the site, for example Product added to cart.
- `cart_count` (integer | null, optional)
- `subtotal_text` (string | null, optional)

## FAQ

### What does "Add Polk Audio product to cart" do?

Put one product of the Polk Audio US store (polkaudio.com/en-us) in the cart of the browser, from its URL or its id (for example 300443), with its options (for example {"color": "Black"}, value ids from get-product) and a quantity. Needs no sign-in. Returns the message of the site, the cart line of the product (SKU, quantity, price, options) and the cart's item count and subtotal. A product that is out of stock, an option the product does not have or a quantity the page does not offer is refused.

### How do I automatically add Polk Audio product to cart on polkaudio.com?

Ask an AI agent connected to Reduck to run reduck/polkaudio.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/polkaudio.com/add_to_cart

### Is there a polkaudio.com API to add Polk Audio product to cart?

You do not need one. "Add Polk Audio product to cart" drives the real polkaudio.com pages in a browser, so it works whether or not polkaudio.com offers an API for this.

### What information do I need to provide?

Optional: url, options, quantity, product_id.

### What does it return?

It returns sku, line, message, cart_count, product_id, subtotal_text, quantity_added.

### Do I need to be logged in to polkaudio.com?

No. It only uses pages of polkaudio.com that are reachable without signing in.

### Does it change anything on polkaudio.com, or only read data?

It makes changes on polkaudio.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/polkaudio.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/polkaudio.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/polkaudio.com/add_to_cart
