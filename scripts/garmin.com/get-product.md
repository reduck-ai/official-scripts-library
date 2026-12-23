# Get Garmin product

Automatically get Garmin product on garmin.com. Get one product of the Garmin US store, with price in US dollars, images, shipping note and all its variations.

- Site: garmin.com
- Address: `reduck/garmin.com/get-product`
- Updated: 2026-12-19 (v4)
- Author: Reduck AI (reduck)

## About

Give it a part number, product id or product link. Use it to check a price or pick another variation, such as another size or color. It also says whether each variation can be added to the cart. An unknown part number or id fails with a clear error. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/garmin.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/garmin.com/get-product
```

## Input

- `product` (string, required): A Garmin part number (e.g. 010-04337-00, the part_number of Search Garmin products), a product id (e.g. 1953453) or a garmin.com product link.

## Output

- `url` (string | null, required)
- `name` (string | null, required)
- `variants` (array, required)
- `part_number` (string, required)
- `badge` (string | null, optional)
- `price` (number | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `currency` (string, optional)
- `delivery` (string | null, optional)
- `shipping` (string | null, optional)
- `condition` (string | null, optional)
- `variation` (string | null, optional)
- `list_price` (number | null, optional)
- `product_id` (string | null, optional)
- `breadcrumbs` (array, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional)
- `can_add_to_cart` (boolean, optional)

## FAQ

### What does "Get Garmin product" do?

Get one product of the Garmin US store (garmin.com/en-US) by its part number, product id or product link: name, the selected part number and its variation, link, current price and struck-through price in US dollars, whether it can be added to the cart, the shipping note, the images, the category path, and every variation of the product (part number, variation name, price, whether it can be added) so another can be picked. An unknown part number or product id fails with an error that says so.

### How do I automatically get Garmin product on garmin.com?

Ask an AI agent connected to Reduck to run reduck/garmin.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/garmin.com/get-product

### Is there a garmin.com API to get Garmin product?

You do not need one. "Get Garmin product" drives the real garmin.com pages in a browser, so it works whether or not garmin.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, name, badge, price, images, rating, currency, delivery, shipping, variants, condition, variation, list_price, product_id, breadcrumbs, part_number, availability, review_count, shipping_price, can_add_to_cart.

### Do I need to be logged in to garmin.com?

No. It only uses pages of garmin.com that are reachable without signing in.

### Does it change anything on garmin.com, or only read data?

It only reads. It looks things up on garmin.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/garmin.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/garmin.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/garmin.com/get-product
