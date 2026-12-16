# Add Sonos US product to cart

Automatically add Sonos US product to cart on sonos.com. Put one product of Sonos's US store (sonos.com/en-us) in the cart of the browser, which needs no sign-in, from its URL or id (as search-products and get-product give them; the id names the color). Sonos's product page has no quantity picker, so one unit is added per call. Returns the cart line of the product after the add (its line id, name, quantity, price after discounts, price before them and each discount as Sonos labels it) and the cart's item count and subtotal in USD. A product whose add-to-cart button is disabled fails with a UserError; an unknown id too. Sonos then offers an Extend protection plan, which the script leaves untouched.

- Site: sonos.com
- Address: `reduck/sonos.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sonos.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sonos.com/add_to_cart
```

## Input

- `product` (string, required): The product's URL (https://www.sonos.com/en-us/shop/era-100-black) or its id (era-100-black), as search-products and get-product return them. The id names the color (get-product lists them in variants).

## Output

- `line` (object | null, required): The product's line in the cart after the add; null when the cart Sonos answered does not hold it.
- `currency` (string | null, required)
- `subtotal` (number | null, required): Cart subtotal in USD after the add.
- `cart_count` (integer, required): Units in the cart after the add.
- `product_id` (string, required): Id of the product added.
- `button` (string | null, optional): Which cart button the page offered, as Sonos names it: addToCart, or backorder when the color ships later.

## FAQ

### What does "Add Sonos US product to cart" do?

Put one product of Sonos's US store (sonos.com/en-us) in the cart of the browser, which needs no sign-in, from its URL or id (as search-products and get-product give them; the id names the color). Sonos's product page has no quantity picker, so one unit is added per call. Returns the cart line of the product after the add (its line id, name, quantity, price after discounts, price before them and each discount as Sonos labels it) and the cart's item count and subtotal in USD. A product whose add-to-cart button is disabled fails with a UserError; an unknown id too. Sonos then offers an Extend protection plan, which the script leaves untouched.

### How do I automatically add Sonos US product to cart on sonos.com?

Ask an AI agent connected to Reduck to run reduck/sonos.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sonos.com/add_to_cart

### Is there a sonos.com API to add Sonos US product to cart?

You do not need one. "Add Sonos US product to cart" drives the real sonos.com pages in a browser, so it works whether or not sonos.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns line, button, currency, subtotal, cart_count, product_id.

### Do I need to be logged in to sonos.com?

No. It only uses pages of sonos.com that are reachable without signing in.

### Does it change anything on sonos.com, or only read data?

It makes changes on sonos.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sonos.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sonos.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sonos.com/add_to_cart
