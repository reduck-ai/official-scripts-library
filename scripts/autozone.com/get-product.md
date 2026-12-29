# Get an AutoZone product

Automatically get an AutoZone product on autozone.com. Get the details of an AutoZone part: price, stock for delivery and store pickup, and specifications.

- Site: autozone.com
- Address: `reduck/autozone.com/get-product`
- Updated: 2026-12-28 (v6)
- Author: Reduck AI (reduck)

## About

Give the product id or link. You get the name, price, rating, images, brand, part number, specifications and features. Use it to check if a part is in stock before you order it. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/autozone.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/autozone.com/get-product
```

## Input

- `product` (string, required): AutoZone product id (the number at the end of a product link, e.g. 663640, as returned by search-products) or a product link https://www.autozone.com/p/<name>/<id>.
- `zipCode` (string, optional): A US ZIP code: the store the site's store finder lists first for it becomes the store for pickup, price and delivery. Without it, the store the site picks for the browser.

## Output

- `id` (string, required)
- `url` (string | null, required)
- `name` (string | null, required)
- `price` (number | null, required): The price the page draws: the deal price when the product is on a deal. The core charge is not in it.
- `coupon` (string | null, required): Ways to pay less than price, in the site's words, separated by " | ": every deal behind the page's deal button ("Buy a 5qt jug of … and get an STP Oil Filter up to $7.99 for FREE") and the header's promo code with its condition. Null when there is none.
- `images` (array, required)
- `currency` (string, required)
- `availability` (string | null, required): The pickup or delivery line of the option the page selects, as the page writes it ("In-Store Pickup Ready tomorrow FREE").
- `specifications` (array, required)
- `brand` (string | null, optional)
- `rating` (number | null, optional)
- `reward` (string | null, optional): The reward members earn when they buy it, in the site's words.
- `category` (string | null, optional)
- `delivery` (string | null, optional): The line of the first delivery option that can be had, as the page writes it ("Get it Dec. 26 FREE over $35").
- `features` (array, optional)
- `ships_to` (string | null, optional): The store the page names for pickup and delivery ("745 Secaucus Rd").
- `warranty` (string | null, optional)
- `condition` (string | null, optional)
- `sub_brand` (string | null, optional)
- `list_price` (number | null, optional): The regular price the page strikes through, or the former price the site gives; else null.
- `breadcrumbs` (array, optional)
- `core_charge` (number | null, optional): Added to price at checkout and refunded when the old part is returned; null when the product has none.
- `deals_count` (integer, optional): How many deals the page's deal button holds.
- `description` (string | null, optional)
- `fulfillment` (object, optional)
- `part_number` (string | null, optional)
- `review_count` (integer | null, optional)
- `discount_label` (string | null, optional): The site's own label for the product's deal, when it gives one ("Save $10").
- `shipping_price` (number | null, optional): The price in the delivery line, 0 when it says free; null when it is free only over a basket amount or the page shows no price.
- `vehicle_fitment` (string | null, optional): VEHICLE_SPECIFIC or UNIVERSAL, as the site labels it.

## FAQ

### What does "Get an AutoZone product" do?

Read one AutoZone product by its id or product link: name, price in US dollars, price before a deal, coupon, refundable core charge, member reward, pickup and delivery options with the store they are for (ships_to), rating, images, brand, part number, specifications and features. coupon lists every deal that lowers the price with another purchase, and the site's promo code with its condition; none of them is taken off price. zipCode sets the first store the site's store finder lists for a US ZIP code; without it, the site picks the store. shipping_price is null when free delivery depends on a basket amount. condition is always null, as the site shows none. An unknown id fails with an error that says so.

### How do I automatically get an AutoZone product on autozone.com?

Ask an AI agent connected to Reduck to run reduck/autozone.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autozone.com/get-product

### Is there a autozone.com API to get an AutoZone product?

You do not need one. "Get an AutoZone product" drives the real autozone.com pages in a browser, so it works whether or not autozone.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode.

### What does it return?

It returns id, url, name, brand, price, coupon, images, rating, reward, category, currency, delivery, features, ships_to, warranty, condition, sub_brand, list_price, breadcrumbs, core_charge, deals_count, description, fulfillment, part_number, availability, review_count, discount_label, shipping_price, specifications, vehicle_fitment.

### Do I need to be logged in to autozone.com?

No. It only uses pages of autozone.com that are reachable without signing in.

### Does it change anything on autozone.com, or only read data?

It only reads. It looks things up on autozone.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/autozone.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autozone.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/autozone.com/get-product
