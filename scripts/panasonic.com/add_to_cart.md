# Add to Panasonic cart

Automatically add to Panasonic cart on panasonic.com. Add a product of the Panasonic US store (shop.panasonic.com) to this browser's cart, from its URL or handle (from search-products, list_deals or get-product), with a variant id for a product with options (the variants of get-product) and a quantity from 1 to 10, as the product page's Add to cart button does. Returns the cart line of that variant after the add (variant id, model number, name, options, quantity, unit and line price in US dollars), the line key, and the cart's item count and subtotal. Works as a guest, with no account: lines already in the cart stay, and adding a variant already in the cart adds to its quantity. A product sold only through other retailers, a sold-out variant, an unknown variant and an add the store refuses fail with an error that says so. Nothing is paid or ordered.

- Site: panasonic.com
- Address: `reduck/panasonic.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/panasonic.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/panasonic.com/add_to_cart
```

## Input

- `url` (string, optional): The product page, for example https://shop.panasonic.com/products/s-series-50mm-f1-8-l-mount-lens. A ?variant= in it names the variant. Give url or handle.
- `handle` (string, optional): The product's handle, the last part of its URL. Give url or handle.
- `quantity` (integer, optional): Units to add.
- `variant_id` (string, optional): The variant to add (variants[].id of get-product). Without it, the variant the URL names, else the one the page selects first.

## Output

- `added` (integer, required)
- `handle` (string, required)
- `variant_id` (string, required)
- `quantity_in_cart` (integer, required)
- `sku` (string | null, optional)
- `url` (string, optional)
- `title` (string | null, optional)
- `options` (array, optional)
- `currency` (string, optional)
- `line_key` (string, optional): The cart line, as the cart names it: the item_id of list_cart_items and remove_from_cart.
- `image_url` (string | null, optional)
- `cart_count` (integer, optional)
- `line_price` (number | null, optional): In USD, after the line's discounts.
- `product_id` (string | null, optional)
- `unit_price` (number | null, optional): In USD, after the line's discounts.
- `review_hash` (string, optional): Pass it with line_key to remove_from_cart.
- `cart_subtotal` (number | null, optional): In USD.
- `variant_title` (string | null, optional)

## FAQ

### What does "Add to Panasonic cart" do?

Add a product of the Panasonic US store (shop.panasonic.com) to this browser's cart, from its URL or handle (from search-products, list_deals or get-product), with a variant id for a product with options (the variants of get-product) and a quantity from 1 to 10, as the product page's Add to cart button does. Returns the cart line of that variant after the add (variant id, model number, name, options, quantity, unit and line price in US dollars), the line key, and the cart's item count and subtotal. Works as a guest, with no account: lines already in the cart stay, and adding a variant already in the cart adds to its quantity. A product sold only through other retailers, a sold-out variant, an unknown variant and an add the store refuses fail with an error that says so. Nothing is paid or ordered.

### How do I automatically add to Panasonic cart on panasonic.com?

Ask an AI agent connected to Reduck to run reduck/panasonic.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/panasonic.com/add_to_cart

### Is there a panasonic.com API to add to Panasonic cart?

You do not need one. "Add to Panasonic cart" drives the real panasonic.com pages in a browser, so it works whether or not panasonic.com offers an API for this.

### What information do I need to provide?

Optional: url, handle, quantity, variant_id.

### What does it return?

It returns sku, url, added, title, handle, options, currency, line_key, image_url, cart_count, line_price, product_id, unit_price, variant_id, review_hash, cart_subtotal, variant_title, quantity_in_cart.

### Do I need to be logged in to panasonic.com?

No. It only uses pages of panasonic.com that are reachable without signing in.

### Does it change anything on panasonic.com, or only read data?

It makes changes on panasonic.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/panasonic.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/panasonic.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/panasonic.com/add_to_cart
