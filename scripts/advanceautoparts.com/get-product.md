# Get Advance Auto Parts product

Automatically get Advance Auto Parts product on advanceautoparts.com. Get one Advance Auto Parts (advanceautoparts.com) product by its product id or product link, for a delivery ZIP code in the US: name with brand, part number, category path, description, warranty, specifications, pictures, rating, review count, recommendation percent, price and the price before a sale in US dollars, the promo code and offers that apply to it, and the pickup and delivery options with their cost. zipCode sets the place to deliver to and the nearest store for pickup; ships_to is the ZIP code the page names, and is null when no store serves the place. A product page can show pickup as not available, to a first visitor, for a product that the store has: Search Advance Auto Parts products gives the pickup line of the store. An unknown product id, or a ZIP code that does not exist, is refused with an error.

- Site: advanceautoparts.com
- Address: `reduck/advanceautoparts.com/get-product`
- Updated: 2026-12-30 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/advanceautoparts.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/advanceautoparts.com/get-product
```

## Input

- `product` (string, required): Advance Auto Parts product id (for example 12068292, the product_id of Search Advance Auto Parts products) or a product link that ends in <id>-P.
- `zipCode` (string, optional): US ZIP code to deliver to. It also picks the nearest store for pickup.

## Output

- `url` (string, required)
- `name` (string, required): The brand and the product's name, as the page writes them.
- `price` (number | null, required): The price to pay without the coupon, in US dollars.
- `coupon` (string | null, required): What to do to pay less than price, in the page's words: the site's promo code with its conditions, then the offers on the product ("Buy 2 Save 20%"). The code is left out when the site says the product is not eligible for coupons. Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Average rating out of 5; null when no one rated it.
- `currency` (string | null, required): USD, or null when there is no price.
- `delivery` (string | null, required): The delivery line, with its cost and condition: Same Day Home Delivery when it serves the place, else Home Delivery. When neither can be had, the first one, with the reason.
- `ships_to` (string | null, required): The ZIP code the page names for Same Day Home Delivery; every field is for this place. Null when the page names none.
- `condition` (string | null, required): Null: the site sells new parts and states no condition.
- `list_price` (number | null, required): The price before the discount, which the shop strikes through. Null when there is no discount.
- `product_id` (string, required): The id that Get Advance Auto Parts product takes.
- `availability` (string | null, required): The first pickup or delivery line the shopper can get, in the page's words, for example "Same Day Home Delivery $8.99 Order By 7pm". When none can be had, the first one, with the reason.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): What the option of delivery adds to price, in US dollars. Null when delivery is free over a basket minimum only, or cannot be had.
- `brand` (string | null, optional)
- `hazmat` (boolean | null, optional)
- `weight` (number | null, optional)
- `on_sale` (boolean | null, optional)
- `category` (string | null, optional)
- `messages` (array, optional): The site's notices about the product: offers with a condition, limits on coupons.
- `warranty` (string | null, optional)
- `price_type` (string | null, optional): The kind of price, as the site's data names it, for example CLEARANCE_NATIONAL.
- `core_charge` (number | null, optional)
- `description` (string | null, optional): As the site writes it, with its HTML.
- `part_number` (string | null, optional)
- `sale_percent` (number | null, optional): The percent off the page shows, for example 90.
- `ship_to_home` (boolean | null, optional)
- `store_pickup` (boolean | null, optional)
- `category_path` (array, optional)
- `regular_price` (number | null, optional): The shop's price without a sale; equal to price when there is none.
- `specifications` (array, optional)
- `fulfillment_options` (array, optional)
- `home_delivery_quantity` (integer | null, optional)
- `recommendation_percent` (number | null, optional)
- `manufacturer_list_price` (number | null, optional): The manufacturer's list price, from the site's data; the page does not show it.

## FAQ

### What does "Get Advance Auto Parts product" do?

Get one Advance Auto Parts (advanceautoparts.com) product by its product id or product link, for a delivery ZIP code in the US: name with brand, part number, category path, description, warranty, specifications, pictures, rating, review count, recommendation percent, price and the price before a sale in US dollars, the promo code and offers that apply to it, and the pickup and delivery options with their cost. zipCode sets the place to deliver to and the nearest store for pickup; ships_to is the ZIP code the page names, and is null when no store serves the place. A product page can show pickup as not available, to a first visitor, for a product that the store has: Search Advance Auto Parts products gives the pickup line of the store. An unknown product id, or a ZIP code that does not exist, is refused with an error.

### How do I automatically get Advance Auto Parts product on advanceautoparts.com?

Ask an AI agent connected to Reduck to run reduck/advanceautoparts.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/advanceautoparts.com/get-product

### Is there a advanceautoparts.com API to get Advance Auto Parts product?

You do not need one. "Get Advance Auto Parts product" drives the real advanceautoparts.com pages in a browser, so it works whether or not advanceautoparts.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode.

### What does it return?

It returns url, name, brand, price, coupon, hazmat, images, rating, weight, on_sale, category, currency, delivery, messages, ships_to, warranty, condition, list_price, price_type, product_id, core_charge, description, part_number, availability, review_count, sale_percent, ship_to_home, store_pickup, category_path, regular_price, shipping_price, specifications, fulfillment_options, home_delivery_quantity, recommendation_percent, manufacturer_list_price.

### Do I need to be logged in to advanceautoparts.com?

No. It only uses pages of advanceautoparts.com that are reachable without signing in.

### Does it change anything on advanceautoparts.com, or only read data?

It only reads. It looks things up on advanceautoparts.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/advanceautoparts.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/advanceautoparts.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/advanceautoparts.com/get-product
