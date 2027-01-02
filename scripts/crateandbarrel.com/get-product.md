# Get Crate & Barrel product

Automatically get Crate & Barrel product on crateandbarrel.com. Get a Crate & Barrel product: price, stock, delivery message, rating, images and its color and size variants.

- Site: crateandbarrel.com
- Address: `reduck/crateandbarrel.com/get-product`
- Updated: 2026-12-28 (v5)
- Author: Reduck AI (reduck)

## About

Use it to check the price or stock of a product on the US store. Give it the product id or link. Each variant comes with its own id. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/crateandbarrel.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/crateandbarrel.com/get-product
```

## Input

- `product` (string, required): Product id (the number after /s in a product link, for example 216478) or the product link.
- `zipCode` (string, optional): A US ZIP code to deliver to, for example 10001. Omit for the ZIP the site picks from the browser's address.

## Output

- `id` (string, required): Product id (SKU): the number after /s in the product link.
- `url` (string | null, required)
- `name` (string, required)
- `price` (number | null, required): Current price in USD, without the coupon. Null when the item is no longer available: its page shows no price.
- `coupon` (string | null, required): What to do to pay less than price, in the site's words, for example "25% off Promo Code: CUISINARTCOOKWARE". Null when the item has none.
- `images` (array, required)
- `rating` (number | null, required): Average rating out of 5. Null when no one rated it.
- `currency` (string | null, required): USD. Null when price is null.
- `delivery` (string | null, required): The line under Ship It, with "Ships free" when the site writes it, for example "Arrives Tue, Jan 5. Ships free". Only "Ships free", or null, when the site does not give the date to this browser.
- `ships_to` (string | null, required): The ZIP code the site names for delivery, for example "10001".
- `variants` (array, required): The products of its family that the site's search lists with it, each its own product id. Often only this product: the other sizes and colors of a family are not all listed.
- `condition` (null, required): Always null: Crate & Barrel sells new products and shows no condition.
- `availability` (string | null, required): Whether and when it can be had, in the page's words, for example "Arrives Tue, Jan 5", "In stock. Ready to schedule delivery." or "No longer available.". Null when the site does not give it to this browser.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 when the site ships the product free. Null otherwise: the delivery price depends on the order.
- `brand` (string | null, optional)
- `colors` (array, optional)
- `is_new` (boolean | null, optional)
- `pickup` (string | null, optional): The store pickup line, for example "Pickup available Mon, Jan 11".
- `details` (string | null, optional): The product's details: materials, size, care, origin.
- `category` (string | null, optional)
- `messages` (array, optional): The lines the site puts on the item now, for example "Bestseller" or "Lowest Price of the Year!", the coupon and gifts with purchase included.
- `family_id` (string | null, optional): The id of its family of sizes and colors.
- `list_price` (number | null, optional): Regular price in USD. Higher than price when the product is reduced.
- `description` (string | null, optional)
- `price_label` (string | null, optional): The site's word for a reduced price, for example "Sale" or "Clearance". Null at the regular price.
- `stock_status` (array, optional): The stock codes the site's search gives, for example InStock, Backorder, OutOfStock. Not a line the page writes.
- `free_shipping` (boolean | null, optional)
- `is_final_sale` (boolean | null, optional): True when the item cannot be changed, canceled, exchanged or returned.
- `is_backordered` (boolean | null, optional)
- `list_price_label` (string | null, optional): The site's word before the regular price of a reduced product: "reg.", "sugg." or "open stock".

## FAQ

### What does "Get Crate & Barrel product" do?

Read one Crate & Barrel product (crateandbarrel.com, US) from its id or link: name, price, regular price, price label (Sale, Clearance), promo code, the lines the site puts on it (Bestseller, Lowest Price of the Year!), pictures, rating, review count, delivery and pickup lines with their dates for a ZIP code, free shipping, final sale, brand, category, colors, description, details and family id. The dates are null when the site does not give them to the browser; the rest is still returned. It gives no size options.

### How do I automatically get Crate & Barrel product on crateandbarrel.com?

Ask an AI agent connected to Reduck to run reduck/crateandbarrel.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/crateandbarrel.com/get-product

### Is there a crateandbarrel.com API to get Crate & Barrel product?

You do not need one. "Get Crate & Barrel product" drives the real crateandbarrel.com pages in a browser, so it works whether or not crateandbarrel.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode.

### What does it return?

It returns id, url, name, brand, price, colors, coupon, images, is_new, pickup, rating, details, category, currency, delivery, messages, ships_to, variants, condition, family_id, list_price, description, price_label, availability, review_count, stock_status, free_shipping, is_final_sale, is_backordered, shipping_price, list_price_label.

### Do I need to be logged in to crateandbarrel.com?

No. It only uses pages of crateandbarrel.com that are reachable without signing in.

### Does it change anything on crateandbarrel.com, or only read data?

It only reads. It looks things up on crateandbarrel.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/crateandbarrel.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/crateandbarrel.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/crateandbarrel.com/get-product
