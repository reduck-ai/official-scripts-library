# Add to Garmin cart

Automatically add to Garmin cart on garmin.com. Add a Garmin US product to the cart and get the cart back with its lines and subtotal in US dollars.

- Site: garmin.com
- Address: `reduck/garmin.com/add_to_cart`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Use it to prepare a cart on the Garmin US store from a part number or product link, with a quantity from 1 to 5. It adds the product to the cart of the browser, and lines already in it stay. Nothing is paid or ordered. A part number Garmin does not sell online gives an error. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/garmin.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/garmin.com/add_to_cart
```

## Input

- `product` (string, required): A Garmin part number (e.g. 010-12345-00, from Search or Get Garmin product), a product id or a garmin.com product link.
- `quantity` (integer, optional): How many to add, 1 to 5.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `line_id` (string, required)
- `subtotal` (number, required)
- `part_number` (string, required)
- `quantity_in_cart` (integer, required)
- `cart_id` (string | null, optional)
- `currency` (string, optional)

## FAQ

### What does "Add to Garmin cart" do?

Add a Garmin US product to the shopping cart (buy.garmin.com) by its part number or product link, with an optional quantity from 1 to 5, and return the cart afterwards: each line with its line id, part number, name, variation, quantity, prices in US dollars and a review_hash, plus the item count and subtotal. A product id or a link without a part number adds the page's selected variation. Works as a guest: lines already in the cart stay. Nothing is paid or ordered. A part number Garmin does not sell online, or an unknown one, fails with an error.

### How do I automatically add to Garmin cart on garmin.com?

Ask an AI agent connected to Reduck to run reduck/garmin.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/garmin.com/add_to_cart

### Is there a garmin.com API to add to Garmin cart?

You do not need one. "Add to Garmin cart" drives the real garmin.com pages in a browser, so it works whether or not garmin.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: quantity.

### What does it return?

It returns count, lines, cart_id, line_id, currency, subtotal, part_number, quantity_in_cart.

### Do I need to be logged in to garmin.com?

No. It only uses pages of garmin.com that are reachable without signing in.

### Does it change anything on garmin.com, or only read data?

It makes changes on garmin.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/garmin.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/garmin.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/garmin.com/add_to_cart
