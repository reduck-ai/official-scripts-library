# Add to Philips US cart

Automatically add to Philips US cart on usa.philips.com. Add a product of the Philips US store (usa.philips.com) to this browser's cart, from its URL or model number (from search-products, list_deals or get-product), with a quantity from 1 to 5, as the product page's Add to cart button does (one unit per press). Returns the product's cart line after the add (model number, name, units added and now in the cart, unit price in US dollars, line id) and the cart's unit count, subtotal and total. Works as a guest, with no account: lines already in the cart stay. A product the store does not sell online now (out of stock with Notify me, or sold only through retailers) and a model number the store does not have fail with an error that says so. Nothing is paid or ordered.

- Site: usa.philips.com
- Address: `reduck/usa.philips.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/usa.philips.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/usa.philips.com/add_to_cart
```

## Input

- `sku` (string, optional): The model number, for example HX6054/77. Give url or sku.
- `url` (string, optional): The product page. Give url or sku.
- `quantity` (integer, optional): Units to add, one press of the button each.

## Output

- `sku` (string, required)
- `added` (integer, required)
- `quantity_in_cart` (integer, required)
- `url` (string, optional)
- `title` (string | null, optional)
- `line_id` (string | null, optional): The cart line, as the cart names it.
- `currency` (string, optional)
- `image_url` (string | null, optional)
- `cart_count` (integer | null, optional)
- `cart_total` (number | null, optional): In USD, before checkout.
- `unit_price` (number | null, optional): In USD.
- `cart_subtotal` (number | null, optional): In USD.

## FAQ

### What does "Add to Philips US cart" do?

Add a product of the Philips US store (usa.philips.com) to this browser's cart, from its URL or model number (from search-products, list_deals or get-product), with a quantity from 1 to 5, as the product page's Add to cart button does (one unit per press). Returns the product's cart line after the add (model number, name, units added and now in the cart, unit price in US dollars, line id) and the cart's unit count, subtotal and total. Works as a guest, with no account: lines already in the cart stay. A product the store does not sell online now (out of stock with Notify me, or sold only through retailers) and a model number the store does not have fail with an error that says so. Nothing is paid or ordered.

### How do I automatically add to Philips US cart on usa.philips.com?

Ask an AI agent connected to Reduck to run reduck/usa.philips.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/usa.philips.com/add_to_cart

### Is there a usa.philips.com API to add to Philips US cart?

You do not need one. "Add to Philips US cart" drives the real usa.philips.com pages in a browser, so it works whether or not usa.philips.com offers an API for this.

### What information do I need to provide?

Optional: sku, url, quantity.

### What does it return?

It returns sku, url, added, title, line_id, currency, image_url, cart_count, cart_total, unit_price, cart_subtotal, quantity_in_cart.

### Do I need to be logged in to usa.philips.com?

No. It only uses pages of usa.philips.com that are reachable without signing in.

### Does it change anything on usa.philips.com, or only read data?

It makes changes on usa.philips.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/usa.philips.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/usa.philips.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/usa.philips.com/add_to_cart
